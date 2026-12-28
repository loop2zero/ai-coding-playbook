# 验证与同步

[返回目录](README.md)

## 验证边界

本手册整理了议题接续和协作方法。各章附有工具行为的官方说明，下表记录为本手册运行过的检查和仍待演练的环节。

| 证据 | 覆盖到哪里 |
| --- | --- |
| **官方文档核对** | Claude Code 的项目指令加载、`/context` 与 `/clear`、状态栏字段、Hook 输出和子代理 worktree；Codex CLI 的项目指令、换窗命令、审查参数、Hook 合约和子代理；Git worktree、GitHub CLI 与 Obsidian 的 Markdown 链接规则。各章在相应操作附近列出官方链接。 |
| **本机验证** | 用只读 GitHub 查询验证仓库和议题查询入口，核对认领、评论与关闭参数。本机的 Codex CLI 对 `--base` 与自定义位置参数的组合报解析错误，命令在进入模型审查前退出。 |
| **本次隔离验证** | 在临时本地远端和克隆仓中演练独立暂存区、分支提交、协调者整合、工作分支推送、从干净克隆恢复相同 SHA。用合成 JSON 测试自编 Python 提醒脚本的状态输出、两个事件的响应、阈值、过期、缺失、并发去重和跳过子代理。 |
| **待在目标环境验证** | #42 是贯穿手册的虚构议题。真实 GitHub Issue 的写入与关闭、两种客户端交互式清窗重接、Claude Code 真实 Hook 注入、跨供应商模型审查，以及 Orca 派工生命周期，仍需在准备采用的练习仓里走一遍。 |
| **工作约定** | 提醒阈值可按任务节奏调整。独立审查的覆盖范围取决于输入、审查方式和最终复验。 |

## GitHub 和 Obsidian 怎么同步

以 GitHub 仓库默认分支 `main` 上的 Markdown 为发布版本。手册维护者的 Obsidian 副本位于自己的 `Loom/AI 编程协作手册/`。读者可将五份 Markdown 放进自己选定的 Obsidian 库内目录，并保持各文件的相对位置，便于沿用文内链接。 [手册维护仓库](https://github.com/loop2zero/ai-coding-playbook) · [发布分支](https://github.com/loop2zero/ai-coding-playbook/tree/main) · [Obsidian 内部链接规则](https://obsidian.md/help/links)

1. 更新手册时，从干净的专用仓库 checkout 拉取 `main`，改所需的 Markdown，检查差异后提交并按仓库权限发布。
2. 同步笔记前先比较两端的改动。如果有人直接在 Obsidian 编辑，把这部分补进仓库再发布。出现双端编辑时，先人工合并并保留两边所需内容。
3. 从已发布的版本把这五份 Markdown 同步到笔记子目录。只更新清单里的文件，其他笔记和库配置继续由 Obsidian 管理。必要时用 `git show origin/main:<文件>` 与 `cmp` 检查逐字节一致。

下面是在仓根的只读核对命令。将 `notes` 改为自己的笔记目录绝对路径，再运行 `git fetch origin` 拉取最新发布。命令会比较 `origin/main` 和该目录中的同名文件。

```bash
(
  set -eo pipefail
  notes="/path/to/your/vault/AI 编程协作手册"
  for file in README.md workflow.md multi-agent.md context-reminder.md verification.md; do
    git show "origin/main:$file" | cmp - "$notes/$file"
  done
)
```
