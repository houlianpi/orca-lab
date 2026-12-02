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

### Level 1：带 `--precheck` 的 Project Automation（已完成）
- 脚本：`01-automations-bots/precheck.sh`（存在同目录 `.trigger` 返回 `0`，否则返回 `1`）。
- 创建（绑定现有 worktree，避免每次新建 worktree）：
  ```bash
  orca automations create \
    --name "orca-lab Level1 Precheck Demo" \
    --trigger "* * * * *" \
    --precheck "/Users/qunmi/Documents/Github/orca-lab/01-automations-bots/precheck.sh" \
    --precheck-timeout 15 \
    --prompt "只读验收任务：回复一行 'LEVEL1_MANUAL_RUN_OK' 以及当前 git branch 与 HEAD 短哈希，不要修改任何文件。" \
    --provider omp \
    --workspace "888d62ed-0b2a-483c-825e-8904954a662d::/Users/qunmi/Documents/Github/orca-lab" \
    --json
  ```
- 关键验证现象：
  1. **定时触发 + precheck 跳过**：调度器按分钟轮询执行 `precheck.sh`，退出码 `1` 时直接记为 `status: "skipped_precheck"`（不启动 Agent，不消耗 Token），`precheckResult` 完整记录 `exitCode`、`durationMs`、`stderr`。
  2. **手动调试绕过 precheck**：`orca automations run <id>`（等同桌面端 Run now）有意跳过 `precheck`，`precheckResult: null`，直接拉起 `omp` 会话并记录 `outputSnapshot`（`LEVEL1_MANUAL_RUN_OK main 165a6c2`）。
  3. **先停用再清理**：调试完用 `orca automations edit <id> --disabled` 停止后续定时，再用 `orca automations remove <id>` 清理任务及运行历史。
- 注意事项：
  - `--repo`（每次新建 worktree）与 `--workspace`（复用现有 worktree）互斥；`--reuse-session` 仅适用于 `--workspace` 模式且不能与 `--extra-agent-args` 同用。
  - 本地调度器轮询有几十秒的周期偏移（如整点后约 48 秒触发），不是精准 00 秒执行。

### Level 2：Bot 事件触发（`--on`）与连接器实操
- 查看当前 Bot 与事件能力：
  - `orca bot list --json`（当前已有 Bot：`Pull request review`，已连接 `GitHub`、`webhook`）
  - `orca automations trigger-options --bot "Pull request review" --json`（区分全局支持事件 vs 该 Bot 已连接数据源）
  - `orca google status --json`（当前尚未连接 Google 账号）
- 实操命令（在 `houlianpi/orca-lab` 创建 `github.issue_opened` 监听，验证后已清理）：
  ```bash
  orca automations create \
    --bot "Pull request review" \
    --name "orca-lab Level2 GitHub Event Demo" \
    --on "github.issue_opened in=houlianpi/orca-lab" \
    --results-to chat \
    --prompt "只读验收任务：收到 GitHub 事件后，回复一行 'LEVEL2_GITHUB_EVENT_OK' 以及触发事件的 Issue 编号与标题，不要在 GitHub 上发评论或修改任何内容。" \
    --json
  ```
- 关键发现与踩坑点：
  1. **为什么建 Issue 没有自动触发**（两个官方约束同时命中）：
     - **防自触发保护**：GitHub/Linear 上 Bot 以你的身份工作，你本人（owner）发起的建 Issue、评论、Review、打标签默认**不会触发** `--on`（例外：`github.pr_opened` 可加 `from=me`；CI/merge/close/conflict/deploy/security_alert/workflow_finished 任何人触发都会生效）。
     - **App 授权范围**：`github.*` 事件只在已安装 Orca GitHub App 的仓库下推 webhook；若 `houlianpi/orca-lab` 未在 GitHub App 安装范围内，同样收不到事件。
  2. **Bot Automation 运行形态差异**：
     - Project Automation 跑在 `sessionKind: "terminal"`（绑定 repo/worktree）；Bot Automation 跑在 `sessionKind: "chat"`（在 Bot 的 Home Folder 里新建或复用 Chat，可用 `orca bot chats --bot "<name>"` 查到每次运行的会话）。
     - `orca bot connectors` / `orca bot connectors --offer <slack|linear|github>` 必须在 **Bot 会话上下文** 内运行，外部终端直接调用会返回 `Run this from a bot's chat.`。
     - `--on` 仅限 `--bot` 任务，与 `--trigger` 互斥；一次性等待可用 `--once --by <ISO时间>`，PR 监听优先用 `orca automations watch-pr owner/repo#N --bot <name>`。
  3. **多 GitHub 账号注意**：本机 `gh` 默认活跃账号是 `qunmi_microsoft`（EMU 账号，无法向个人仓 `houlianpi/orca-lab` 创建 Issue），操作个人仓需切账号或临时用 `GH_TOKEN="$(gh auth token --user houlianpi)"`。
