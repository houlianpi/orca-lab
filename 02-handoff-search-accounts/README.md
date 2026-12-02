# 02 轻量 Handoff、多 Agent 协作与会话检索

不需要重型大总管（Run/DAG）时的轻量协作方式：单向甩活、跨模型评审、跨会话全文检索、多账号管理与 Claude Agent Teams。

## 我的真实需求
- （开始本模块时填写：例如 Codex 写完交 Claude Review、快速检索一周前讨论过的架构结论、多账号切换等）

## 涉及的核心命令
- `orca worktree create --name <name> --agent <id> --prompt "..." --model <id> --effort <level>`
- `orca agent installed | launch | list | show | read`
- `orca search <query> --scope conversation`
- `orca account list | add | select`
- `orca claude-teams`

## 最小验收标准（Smoke）
1. 列出本机可用 agent 与账号（`orca agent installed`、`orca account list`）。
2. 在本仓库开一个独立 worktree 并单向 handoff 一个小任务给另一个 agent，用 `orca agent read` 读取结果。
3. 用 `orca search` 检索一次真实历史会话并验证命中结果。

## 实验笔记
- （待补充）
