# 01 Automations & Bots

定时自动化任务与外部办公工具（Slack / Gmail / Calendar / Drive / Docs / Sheets / GitHub）联动。

## 我的真实需求
- （开始本模块时填写：例如每日巡检 PR/Issues、定时汇总邮件/日程、Slack 触发机器人回复等）

## 涉及的核心命令
- `orca automations list | show | create | edit | run | runs | remove`
- `orca bot connectors | reply`
- `orca slack find | check | read | post | react`
- `orca google status | connect`
- `orca gmail search | read | draft | send | archive | label`
- `orca calendar list | get | create | update | suggest-time`
- `orca drive | docs | sheets`

## 最小验收标准（Smoke）
1. 查看当前已配置的 automations 与 connectors 状态（`orca automations list`、`orca bot connectors`）。
2. 设计并手动触发一次最小只读/可逆定时任务（`orca automations run`），确认运行记录可见（`orca automations runs`）。
3. 落地至少 1 个你自己的真实自动化工作流并记录配置要点。

## 实验笔记
- （待补充）
