# AI 编程协作手册

[GitHub 在线版](https://github.com/loop2zero/ai-coding-playbook)

把工作进度和验收结果放进 GitHub Issue，把改动和可复跑的证据放进 Git。这样换一个会话、模型或工作目录，接手的人仍能知道做到哪一步。

## 十分钟起步

1. 在开启 GitHub Issues 的练习仓里运行 `gh auth status`，确认账号有权限认领、评论和关闭议题，以及向仓库允许的分支推送。
2. 按[主流程](workflow.md)把追踪约定和 `hc`、`kg` 写进项目指令。Claude Code 用 `CLAUDE.md`，Codex 用 `AGENTS.md`。
3. 创建一个带 `ready-for-agent` 标签的议题。新会话输入 `kg` 认领，完成一个可验证的阶段后输入 `hc`。确认交接评论和工作分支都已落盘并可从远端读取。
4. Claude Code 输入 `/clear`，Codex CLI 输入 `/new`。在新会话输入 `kg`，按交接的下一步完成工作，逐条验收后关闭议题。

`hc` 和 `kg` 是用户自定义的提示词简称。建议先把流程手工走一遍，再接自动提醒。

## 手册目录

- [主流程与贯穿示例](workflow.md)包含最低配置、认领、交接、恢复、关闭和可复制的模板。
- [Worktree 分工与独立审查](multi-agent.md)沿用同一个议题，涵盖派工、交付和复核。
- [Claude Code 状态栏与 Hook](context-reminder.md)提供可选配置、验证步骤和排障，也说明 Codex CLI 的对应入口。
- [验证与同步](verification.md)记录检查范围、待演练环节，以及 GitHub 和 Obsidian 的更新方法。
