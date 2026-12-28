# 从认领到关闭

[返回目录](README.md) · [并行工作与独立审查](multi-agent.md) · [自动提醒](context-reminder.md)

## 最低配置

需要 Git、已登录的 GitHub CLI `gh`、一个开了 Issues 的 GitHub 仓库，以及 Claude Code 或 Codex CLI。最低流程只用 `gh` 内置 JSON 查询，状态提醒和示例程序另用 Python 3。下文用 `your-org/config-check`、`origin`、`main` 举例，按实际仓库、远端和默认分支替换。先从仓根确认目标，尤其是 fork 或挂有多个远端时。

```sh
gh auth status --hostname github.com
gh repo view --json nameWithOwner,defaultBranchRef,hasIssuesEnabled
git remote -v
```

先复用已有标签。缺少时，由有权限的维护者运行下面的命令。分类排队用 `ready-for-agent`，遇到人类决策或缺资料时可用 `ready-for-human`。[创建标签](https://cli.github.com/manual/gh_label_create)

```sh
repo=your-org/config-check
gh label create ready-for-agent -R "$repo" --color 0e8a16 --description '验收已明确，可以认领'
gh label create ready-for-human -R "$repo" --color d93f0b --description '等待人执行、决策或提供信息'
```

把下段存入使用这套流程的仓库，例如 `docs/agents/issue-tracker.md`。项目已经有同类说明时，在原处增补并让指令引用它。重要决策可记在项目已有的 ADR 目录，长期术语放到团队共享的术语表，议题评论引用对应路径。

```markdown
# 议题协作约定

- 议题仓库是 your-org/config-check，集成目标是 origin/main。实际操作前核对仓库和远端。
- 议题正文保留背景、可测试的验收条件和范围边界。认领、阻塞、换窗、审查、合入和关闭写在议题里。
- 认领队列是开放、带 ready-for-agent、未分配且无需等待人类决策的议题。优先处理会话明确指定的议题，再接该协调者已认领的议题。已有多项在途时，按交接与负责人确认本窗接哪项。可认领队列按编号从小到大处理。
- 用当前 GitHub 账号认领，每个议题指定一个协调者。共用 GitHub 账号的多个窗口在评论里登记窗口和工作分支，由协调者串行认领。
- 交接评论首行用「## 换窗交接」。交接记录当前工作分支、提交、审查与阻塞、验证证据和下一条动作。
- 等人拍板、执行或补信息时，把待办与负责人登记在当前议题或关联的 ready-for-human 议题。
- 关闭前逐条记录验收结果、集成提交和遗留议题。
```

再把下面这段追加到项目指令。Claude Code 在仓根使用 `CLAUDE.md` 或 `.claude/CLAUDE.md`。Codex CLI 在仓根使用 `AGENTS.md`，注意同目录的 `AGENTS.override.md` 会优先。两者都用时，可把跟踪规则集中在上面的文件里，只在两份入口保留同一引用和简称定义。若改了指令文件，重开会话后让助手读出 `hc`、`kg` 的含义和追踪文件路径，再在有写权限的会话里演练。[Claude Code 指令加载](https://code.claude.com/docs/en/memory) · [Codex 的 AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

```markdown
## 议题接续

读 docs/agents/issue-tracker.md 获取仓库、队列、负责人和验收规则。只有用户整条消息恰好为下列短词时，才展开成对应操作。

- kg：选定一个议题，读正文和最新有效的换窗交接，现场 fetch 并核对工作分支、worktree 和提交。已有进展时从交接中的可执行下一步继续。选择待办时先认领并复核。没有可接议题时报告队列状态。
- hc：到最近的安全停点，保存已开始议题的成果，在议题留下可恢复的交接。确认按仓库授权已推送工作分支，并能定位它的提交。若推送失败、还有恢复所需的本地文件，或有未移交的运行中 worker，就给出阻塞。交接可用时告诉用户各客户端如何开新会话，以及 kg 第一件事。

收到 [context-handoff] 时，按 hc 准备交接。由用户决定何时开新会话。
```

`hc` 和 `kg` 随项目指令提供给模型。直接向聊天框输入；在系统终端里运行它们会由 shell 当作命令处理。

## 贯穿示例：为配置检查加 JSON 输出

以下使用虚构的练习仓和议题 #42，命令中的仓库与编号应换成实际值。练习仓假定有 Python 工具 `tools/check_config.py`，原接口读取配置文件并输出一行文本 `OK`。已有正常输入 fixture，默认分支回归测试共 4 条。议题正文可以这样写。

```markdown
# 为配置检查提供 JSON 输出

## 背景
CI 目前从工具的提示文本中判断结果，希望用结构化输出做判断。

## 验收
- 对 tests/fixtures/config-ok.json 指定 --format json 时，退出码为 0，stdout 只含一个可解析的 JSON 对象，内容为 {"status":"ok"}。
- 对同一 fixture 省略 --format 时，stdout 仍为一行 OK，退出码为 0。
- 新增用例覆盖上述两种调用，项目既有回归测试仍然通过。

## 范围
只扩展校验成功时的输出。保留错误处理、退出码和配置 schema。依赖及 CI 配置沿用当前版本。
```

新议题写完后加 `ready-for-agent`。审一遍验收与范围是否能同时成立，并确认至少一条验收能观察到新行为。

### 1. 输入 kg 并认领

先读项目追踪规则。下面的前两条命令列出自己的在途和可认领议题，最多各查询 100 条；繁忙仓库需要分页后再排序，避免把这一页的最小编号当成全队列最小。选定 #42 后先读正文及现有评论，确认尚未被认领再分派自己。遇到多窗口争抢时，由协调者裁定归属，尤其是共享同一个 GitHub 账号的场景。[查询议题](https://cli.github.com/manual/gh_issue_list) · [编辑议题](https://cli.github.com/manual/gh_issue_edit) · [API 分页](https://cli.github.com/manual/gh_api)

```sh
repo=your-org/config-check
issue=42
gh issue list -R "$repo" --state open --assignee @me --limit 100 --json number,title,labels
gh issue list -R "$repo" --state open --label ready-for-agent --limit 100 \
  --json number,title,assignees,labels \
  --jq '[.[] | select((.assignees | length) == 0 and all(.labels[]; .name != "ready-for-human"))] | sort_by(.number)'
gh issue view "$issue" -R "$repo" --comments
gh issue edit "$issue" -R "$repo" --add-assignee @me
gh issue view "$issue" -R "$repo" --json state,assignees,url
```

随后在干净的工作目录开 `issue-42-json-output` 分支。先跑一次基线测试，把实际结果和基线 SHA 写进认领评论。第一窗可先落下 `--format json` 实现和成功分支测试，把默认输出回归交给下一窗。

```sh
git fetch origin
git status --short --branch
git switch -c issue-42-json-output origin/main
python3 -m unittest discover -s tests -v
```

### 2. 输入 hc，保存到可恢复的位置

到下一个稳定节点，先确认 `git status --short --branch` 中没有只有本机才有的必要文件。只暂存议题相关文件，提交并推到已授权的工作分支。下面的 `rev-list` 左列是仅在远端的提交数，右列是仅在本地的提交数。工作分支与远端版本一致时应为 `0  0`。远端领先或有分叉时先查清来源。依赖本机环境的未完成操作，需要在交接中给出复现条件或回退点。

```sh
branch=issue-42-json-output
git status --short --branch
git worktree list
git push -u origin "HEAD:refs/heads/$branch"
git fetch origin
git rev-parse HEAD "origin/$branch" origin/main
git rev-list --left-right --count "origin/$branch...HEAD"
```

再贴交接评论。将模板另存为临时 Markdown 后按下方示例发送，确认返回 URL 能打开。将可恢复的变动推到远端、评论写入议题，且没有依赖旧窗口的运行操作时，才进入清窗。没有任何议题已经开工时，可直接开新会话。

```markdown
## 换窗交接 · #42 · <UTC 时间>

- 现状：JSON 成功分支和对应测试已提交。默认文本兼容测试待补。
- 代码位置：远端工作分支 origin/issue-42-json-output，HEAD <完整 SHA>，集成基线 origin/main <完整 SHA>，本机工作目录 <路径或工作区名称>。
- Git 复核：<UTC 时间> 工作目录干净，工作分支远端独有 0、本地独有 0。PR（如有）<链接>。
- 验证：<命令 → 结果，代码 SHA，关键 fixture 或运行环境>。尚未复跑 <项目>。
- 阻塞与运行中任务：<无，或依赖议题／负责人／如何恢复>。
- 下一步：在 tests/test_check_config.py 补省略 --format 的兼容测试，然后运行 python3 -m unittest discover -s tests -v。
```

```sh
gh issue comment "$issue" -R "$repo" --body-file /path/to/handoff.md
```

### 3. 清窗后再输入 kg

Claude Code 用 `/clear` 开新会话，有进程升级需要生效时退出后重新启动。Codex CLI 可用 `/new`，也可用 `/clear` 同时清屏。确认新会话仍在目标仓库或指定 worktree，然后输入 `kg`。[Claude Code 命令表](https://code.claude.com/docs/en/commands) · [Codex CLI 命令表](https://learn.chatgpt.com/docs/developer-commands?surface=cli)

`kg` 先读议题正文，再找负责协调者发布的最新有效交接。下方查询列出正文以约定标题开头的评论；对应人的身份、最新评论与实际分支需一起核对。若议题很长，可通过 `gh api` 分页读 issue comments。无交接评论时，从已分配议题、远端分支及审查记录重建状态，有歧义时先找协调者核实。[查看议题及评论](https://cli.github.com/manual/gh_issue_view) · [评论 API](https://docs.github.com/en/rest/issues/comments#list-issue-comments)

```sh
repo=your-org/config-check
issue=42
gh issue view "$issue" -R "$repo" --json state,body,assignees,comments \
  --jq '{state, body, assignees, handoffs: [.comments[] | select(.body | startswith("## 换窗交接"))] | sort_by(.createdAt)}'
git fetch origin
git worktree list
git status --short --branch
git rev-parse origin/issue-42-json-output origin/main
```

优先进入已经签出该工作分支的 worktree。只有远端分支的情况下，在干净目录使用 `git switch --track origin/issue-42-json-output`。对照交接里的工作 SHA、基线 SHA 和测试输入。代码与输入均一致时，旧输出可用作阶段证据；依赖、CI 或外部状态发生变化时，重跑受影响的验收。此例的新会话补上默认文本输出的回归测试，再跑完整测试。

### 4. 验收、集成、关闭

运行下面的示例命令，并记录每条调用的退出码和 stdout。JSON 调用还要确认输出可以解析且对象内容等于议题所列值。用工作分支通过审查后，按项目要求集成，再以已集成的提交复跑关键验收。

```sh
python3 tools/check_config.py --format json tests/fixtures/config-ok.json
python3 tools/check_config.py tests/fixtures/config-ok.json
python3 -m unittest discover -s tests -v
```

给议题留下最终提交或 PR 链接、验收结果、审查结论与遗留议题。若分支保护或 CI 还在等待，议题保持开放。待验收满足、改动集成、遗留项目已登记后关闭；用 closing keyword 已自动关闭的场景，只需复核状态。示例的关闭评论可用下列结构，换成现场取得的结果。[关闭议题](https://cli.github.com/manual/gh_issue_close)

```markdown
## #42 验收记录

- 集成提交：<origin/main 的完整 SHA 或提交链接>，于 <UTC 时间> 在 <环境> 复核。
- JSON 调用：<命令与退出码>，解析结果等于 {"status":"ok"}。
- 默认调用：<命令与退出码>，stdout 为一行 OK。
- 测试：<测试命令、通过数和运行记录>。
- 审查：<候选 SHA 对应的结论链接或评论>。后续议题：<编号或无>。
```

```sh
gh issue comment "$issue" -R "$repo" --body-file /path/to/acceptance.md
gh issue close "$issue" -R "$repo" --reason completed
gh issue view "$issue" -R "$repo" --json state,stateReason,url
```

### 卡住时怎么查

| 现象 | 先查哪里 |
| --- | --- |
| `kg` 为空或接错议题 | 核对当前 GitHub 账号、`-R`、议题号和标签，再查 assignee。共享账号时读负责人评论和工作分支。 |
| 模型把简称当成普通文字 | 从仓根开新会话，确认实际加载的项目指令和覆盖文件。临时把简称的展开文字直接发给模型。 |
| 找到交接但本机切不了分支 | 查 `git worktree list` 是否已签出该分支，用现有目录继续。切换前先保存当前目录的相关修改。 |
| 远端缺少交接里的 SHA | 查推送是否成功、仓库和分支是否正确；保留原工作目录，等提交可恢复再清窗。 |
| GitHub 拒绝认领、评论、关闭或推送 | 查 `gh auth status`、仓库角色和分支规则。把缺失权限及已有证据记给协调者。 |
