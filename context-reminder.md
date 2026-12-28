# 可选：上下文状态栏和换窗提醒

[返回目录](README.md) · [手工换窗流程](workflow.md) · [验证范围](verification.md)

Claude Code 可以用 `/context` 看占用，先手动输入 `hc` 完整演练一遍。示例默认在用量达到一半时发出提醒，可按任务大小调整。收到提醒后，等当前工作达到可恢复的阶段再换窗。

下面的替代实现使用 Python 3.8 或更新版本。状态栏把当前会话的用量和时间写到缓存，`UserPromptSubmit` 和 `PostToolUse` 读取缓存。前者覆盖用户再次发消息，后者覆盖代理连续调用工具的场景。示例每个会话只提醒一次，最后一次状态刷新超过五分钟时暂缓提醒。状态栏数据按客户端刷新节奏到达，因此提醒可能在后续一次工具调用或下条消息时才出现。 [Claude Code 状态栏](https://code.claude.com/docs/en/statusline) · [Claude Code Hook 输入与输出](https://code.claude.com/docs/en/hooks)

## 安装在一个练习仓里

把脚本存为 `.claude/context_handoff.py`。它只缓存用量百分比和时间，以经过校验的会话 ID 区分文件。默认目录是 `~/.cache/claude-handoff`。用 `HANDOFF_CACHE_DIR` 可指向另一个目录，阈值由 `HANDOFF_PERCENT` 控制。

```python
import json
import os
import re
import sys
import tempfile
import time
from pathlib import Path

cache = Path(os.environ.get("HANDOFF_CACHE_DIR", "~/.cache/claude-handoff")).expanduser()
events = {"UserPromptSubmit", "PostToolUse"}


def percentage(value):
    if type(value) in (int, float) and 0 <= value <= 100:
        return value
    return None


def main():
    mode = sys.argv[1]
    data = json.load(sys.stdin)
    if not isinstance(data, dict):
        return
    session = data.get("session_id")
    if not isinstance(session, str) or not re.fullmatch(r"[A-Za-z0-9_-]{1,128}", session):
        return
    sample_path = cache / f"{session}.json"

    if mode == "status":
        used = percentage((data.get("context_window") or {}).get("used_percentage"))
        print(f"ctx {used:g}%" if used is not None else "ctx ?")
        cache.mkdir(parents=True, exist_ok=True, mode=0o700)
        with tempfile.NamedTemporaryFile(mode="w", encoding="utf-8", dir=cache, delete=False) as sample:
            try:
                json.dump({"used": used, "updated": time.time()}, sample)
                sample.close()
                os.replace(sample.name, sample_path)
            finally:
                Path(sample.name).unlink(missing_ok=True)
        return

    event = data.get("hook_event_name")
    if mode != "remind" or event not in events or data.get("agent_id"):
        return
    sample = json.loads(sample_path.read_text(encoding="utf-8"))
    used = percentage(sample["used"])
    threshold = percentage(float(os.environ.get("HANDOFF_PERCENT", "50")))
    if used is None or threshold is None or used < threshold:
        return
    if not 0 <= time.time() - sample["updated"] <= 300:
        return

    try:
        (cache / f"{session}.sent").touch(exist_ok=False)
    except FileExistsError:
        return
    message = (
        f"[context-handoff] 上下文用量约 {used:g}%。"
        "按项目指令中的 hc 结束当前阶段并保存交接。由用户决定何时清窗。"
    )
    print(json.dumps({
        "hookSpecificOutput": {"hookEventName": event, "additionalContext": message}
    }, ensure_ascii=False))


if __name__ == "__main__":
    try:
        main()
    except (OSError, ValueError, TypeError, AttributeError, IndexError, KeyError):
        pass
```

在练习仓的 `.claude/settings.local.json` 中合并以下配置。将路径改为脚本所在的绝对路径，JSON 中的反斜杠用于保留路径两边的引号。保持已有事件的配置，追加所需 hook。已有自用状态栏时，先检查现有设置，是否以新脚本取代它由你决定。仅想显示百分比时，只安装 `statusLine`。若切到另一个 worktree，确认配置引用的是预期脚本路径。 [Claude Code 设置作用域](https://code.claude.com/docs/en/settings)

```json
{
  "statusLine": {
    "type": "command",
    "command": "python3 \"/ABS/PATH/.claude/context_handoff.py\" status"
  },
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"/ABS/PATH/.claude/context_handoff.py\" remind",
            "timeout": 5
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"/ABS/PATH/.claude/context_handoff.py\" remind",
            "timeout": 5
          }
        ]
      }
    ]
  }
}
```

## 自检顺序

先用两个合成事件走读脚本。以下从练习仓根运行，缓存位于新建的临时目录。同一个 remind 再跑一次，预期 stdout 为空。想测 `PostToolUse` 时，用另一个会话 ID 并在两条输入中同步修改。

```sh
handoff_cache=$(mktemp -d)
printf '%s\n' '{"session_id":"demo","context_window":{"used_percentage":52}}' |
  HANDOFF_CACHE_DIR="$handoff_cache" python3 .claude/context_handoff.py status
printf '%s\n' '{"session_id":"demo","hook_event_name":"UserPromptSubmit"}' |
  HANDOFF_CACHE_DIR="$handoff_cache" python3 .claude/context_handoff.py remind
```

状态栏应返回 `ctx 52%`，hook 应返回含 `additionalContext` 的单行 JSON。再用一条临时环境变量启动 Claude Code，例如 `HANDOFF_PERCENT=1 HANDOFF_CACHE_DIR="$(mktemp -d)" claude`。发一条普通消息并让模型运行一个读取类工具，再发一条消息。查看状态栏是否刷新、缓存是否写入、项目 Hook 是否被加载。提醒是注入给模型的上下文，模型可能以自己的话提到换窗。对照 `/hooks` 和 debug 日志确认事件到达后，用默认阈值重新启动日常会话。 [Claude Code 调试 Hook](https://code.claude.com/docs/en/hooks)

| 现象 | 处理 |
| --- | --- |
| 状态栏空白 | 检查项目设置是否加载、Python 是否在客户端的 PATH、绝对路径及 JSON 引号是否正确。可用上面的合成输入单独检查。 |
| 显示 `ctx ?` | 先获取一次模型响应，再查状态栏数据。客户端刚启动时百分比可能为 null。 |
| 状态栏正常但没有提醒 | 检查 `/hooks`、同一会话 ID 的缓存文件、五分钟时限和是否已经存在 `.sent`。用新会话或新临时缓存复测。 |
| 提醒发生在意料之外 | 检查启动进程有无继承低阈值环境变量。查看 UI 的 `/context`，按实际阶段决定何时输入 `hc`。 |
| 项目需要关掉自动提醒 | 移除该项目里这两条 hook 配置，或恢复以前的本地设置。保留原有事件中的其他 hook。 |

## Codex CLI 的对应做法

先用 `/status` 查看会话和上下文，用相同的项目指令手工完成 `hc` 和 `kg`。OpenAI 文档列有 `UserPromptSubmit`、`PostToolUse`、`SubagentStart` 和 `SubagentStop`，部分事件支持给模型添加上下文，hook 需要按客户端机制审查和信任。文档说明 `transcript_path` 可能为空，记录格式也可能变化。若要实现自动提醒，先确认所用客户端提供的计量接口和 hook 合约。 [Codex CLI 命令表](https://learn.chatgpt.com/docs/developer-commands?surface=cli) · [Codex Hooks](https://learn.chatgpt.com/docs/hooks)
