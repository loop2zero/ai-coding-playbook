# Worktree 分工与独立审查

[返回目录](README.md) · [议题 #42 的主流程](workflow.md) · [验证范围](verification.md)

## 先定交付关系，再开工作目录

延续 #42。单人实现足够时，只安排一次独立审查。需要并行时，协调者固定最新的基线 SHA，让实现席负责 `tools/check_config.py`，另一席在 `tests/test_check_config.py` 编写接口验收用例。接口以议题正文为准，写测试的 worker 可以报告基线上的预期失败。协调者整合后再用完整代码跑测试。文件有重叠，或者后一项必须等前一项输出时，改成依次交付。

用 Git 手工建立两个 worktree 的例子如下。路径要空闲，每个 worker 只在分给它的目录和分支工作。Git worktree 各有工作目录、HEAD 和暂存区，共用提交对象及大部分 refs。命令执行权限、数据库、端口和同机凭证仍按各自环境配置。协调者掌握合入与推送权；团队需要技术层面的写权限隔离时，配合工具权限或沙箱。 [Git worktree 文档](https://git-scm.com/docs/git-worktree)

```sh
git fetch origin
base=$(git rev-parse origin/main)
git worktree add -b issue-42-impl ../config-check-42-impl "$base"
git worktree add -b issue-42-tests ../config-check-42-tests "$base"
git worktree list
```

- **Claude Code** 可在 `.claude/agents/<name>.md` 定义子代理，并使用 frontmatter 的 `isolation: worktree`。开跑后请 worker 报告 `git rev-parse --show-toplevel`、分支和基线 SHA。使用 Claude 自动分配的 worktree 时，以它实际返回的路径为准。 [Claude Code 子代理配置](https://code.claude.com/docs/en/sub-agents)
- **Codex CLI** 有子代理，并在支持的界面提供 `/worktree`。要保证两个写任务各用独立 checkout，可先用上面的 Git 命令准备目录，再从各自目录开 Codex 会话，或使用能显式指定 worktree 的编排入口。 [Codex 子代理](https://learn.chatgpt.com/docs/agent-configuration/subagents) · [Codex CLI 命令表](https://learn.chatgpt.com/docs/developer-commands?surface=cli)
- **Orca** 可选。协调窗、实现窗和审查窗可以分别绑定任务和 worktree。用本机 Orca 的 `orca skills get orchestration` 和 `orca orchestration worker-start --help` 查当前语法；让 Orca 为受管 worker 创建目录时，由它分配 worktree。任务通过任务状态、提交和测试结果核实，涉及换窗时把未结束的 worker 及接管位置写入议题。 [Orca 项目](https://github.com/stablyai/orca)

## 可复制派工模板

只把执行权限、交付内容和已测基线写进任务书。告知议题地址，让实现者读取最新的验收条款。角色各开一个任务，文档中只维护一份验收。

```markdown
先读 your-org/config-check#42 的正文和最新协调评论。

- 任务：实现议题定义的 JSON 成功输出。
- 开工坐标：<worktree 路径>，分支 issue-42-impl，基线 <完整 SHA>。
- 编辑权限：tools/check_config.py。范围与验收以议题正文为准。
- 交付：在分配分支提交。回报 commit SHA、运行的命令、实际结果、尚未验证的项和阻塞。协调者负责对外推送和合入。
- 已测基线：<命令、实测结果、执行环境和时间>。测试 worker 负责 <分支与议题评论链接>。
```

派给测试席时，将任务改为编写验收测试，把编辑权限替换为测试文件路径，并请它注明在基线上观察到的预期失败。协调者收到结果后先查提交和文件范围，复核两个分支都从约定基线工作，再在 `issue-42-json-output` 上按顺序整合所需提交。若工作在不同机器，先约定能让协调者取到提交的远端分支及推送职责。

## 给独立审查一份固定的输入

审查员用新会话，最好与实现使用不同模型或供应商。给它议题、基线和候选提交，先保留实现者的总结，便于从差异与行为独立形成意见。审查员在只读范围内检查，并给出能复现的缺陷。候选提交变更后复核受影响的意见。

```markdown
先读 your-org/config-check#42。审查 <base SHA> 到 <candidate SHA> 的全部差异。

- 工作目录：<只读审查 worktree>。读取约定的两个提交、实际差异及验收需要的文件。
- 核对方向：逐条验证议题验收，检查默认调用兼容性与错误行为是否改变。
- 产物：针对候选 SHA 给出必须修的问题，注明文件和行号、违反的验收条件或可复现步骤。没有必须修的问题时，列出已核验内容和测不到的边界。
- 审查范围：可读代码、可跑允许的检查。回报结论给协调者，由它处理代码变更和合入。
```

例如 Claude Code 实现、Codex 审查。两条命令各自是一种入口。第一条从候选分支的 worktree 运行，选定对照基线；第二条使用本地审查稿 `review.md` 作为自定义提示，文件内写明两个 SHA 和要看的范围。用第二条时，请审查员先报告实际比较的提交，并检查它确实使用了指定差异。没有 Codex 时，也可开一个全新的 Claude Code 会话使用同一审查模板。

```sh
codex review --base origin/main
codex review - < /path/to/review.md
```

第一条需要 `origin/main` 与议题指定的基线一致。要固定历史基线，可建一个指向基线 SHA 的本地审查分支并传给 `--base`。Codex CLI 的命令文档将基线审查和自定义提示列为两个入口，本次参数检查也观察到两者互斥。审查是辅助证据，最终关闭仍由协调者在集成提交上跑验收。工作目录清理前先确认提交已保全且目录干净，再用 `git worktree remove <目录>`。 [Codex CLI 审查参数](https://learn.chatgpt.com/docs/developer-commands?surface=cli#codex-review) · [Git worktree 清理](https://git-scm.com/docs/git-worktree)
