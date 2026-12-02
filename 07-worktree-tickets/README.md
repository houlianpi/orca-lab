# 07 工单闭环 & Worktree 日常提效

把 GitHub Issue/PR、Linear、Jira 绑定到 Orca Worktree 生命周期，并掌握日常高频效率命令（批量看 diff、端口监控、自动清理过期 worktree）。

## 我的真实需求
- （开始本模块时填写：例如从 Issue 一键拉分支开发、完工自动回写工单、定期清理废弃 worktree 等）

## 涉及的核心命令
- `orca worktree create --issue / --pr / --linear-issue / --gitlab-mr`
- `orca reference list | add | remove | find`
- `orca linear` / `orca jira`
- `orca file open | diff | open-changed --mode diff`
- `orca ports` / `orca worktree ps`
- `orca workspace cleanup preview | run | report`

## 最小验收标准（Smoke）
1. 在本仓库用 `orca worktree create` 绑定一个测试 Issue 或 Reference，验证 `orca reference find` 能反查到工作区。
2. 跑通 `orca file open-changed --mode diff`、`orca ports`、`orca workspace cleanup preview`。

## 实验笔记
- （待补充）
