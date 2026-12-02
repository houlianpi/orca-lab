# orca-lab

分模块实战学习 Orca CLI 与桌面端核心能力的实验仓库。每个子目录对应一个独立主题，包含**学习目标、真实需求槽位、核心命令与最小验收标准**，按模块逐个推进。

## 学习清单（Roadmap）

| 序号 | 模块目录 | 核心能力 | 状态 |
| :--- | :--- | :--- | :---: |
| 01 | [`01-automations-bots`](./01-automations-bots/README.md) | 定时自动化（Automations）+ Slack / Gmail / Calendar / Drive / GitHub 联动 | ⬜ 待开始 |
| 02 | [`02-handoff-search-accounts`](./02-handoff-search-accounts/README.md) | 轻量 Handoff、多 Agent 异构协作、历史会话全文检索与多账号切换 | ⬜ 待开始 |
| 03 | [`03-remote-recipes`](./03-remote-recipes/README.md) | 远程 Orca Runtime 配对（`serve` / `environment`）与 Per-Workspace 环境 Recipe | ⬜ 待开始 |
| 04 | [`04-browser-annotations`](./04-browser-annotations/README.md) | 内置浏览器无障碍树自动化、多 Profile 隔离与页面批注闭环 | ⬜ 待开始 |
| 05 | [`05-mobile-emulator`](./05-mobile-emulator/README.md) | iOS Simulator / Android 真机与模拟器直控（点击、手势、无障碍树、logcat） | ⬜ 待开始 |
| 06 | [`06-computer-use`](./06-computer-use/README.md) | 后台 GUI 控制（不抢前台焦点操控原生应用与外部浏览器） | ⬜ 待开始 |
| 07 | [`07-worktree-tickets`](./07-worktree-tickets/README.md) | 工单闭环（GitHub / Linear / Jira）与 Worktree 日常提效（diff、ports、cleanup） | ⬜ 待开始 |
| 08 | [`08-plugins-artifacts`](./08-plugins-artifacts/README.md) | Orca 插件开发（自定义面板、Hooks、Node Worker）与 Artifacts / Skills 分享 | ⬜ 待开始 |

## 学习节奏（每个模块统一 4 步）

1. **定需求**：先在该模块的 `README.md` 填写真实要解决的个人/团队需求（避免为了学命令而学命令）。
2. **跑最小闭环（Smoke）**：用最短命令跑通一次真实环境路径，确认权限、连接器、设备或运行时可用。
3. **做小实验**：在对应模块目录里落地一个可复用的脚本、配置或小 Demo。
4. **记录与打勾**：沉淀踩坑点与常用命令，回到本表将状态更新为 `✅ 完成`。

## 前置检查

```bash
orca status --json
orca skills list
```
