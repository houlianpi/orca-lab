# Orca Automations & Bots 实战 FAQ 与架构要点

记录模块 01（`01-automations-bots`）实操过程中的核心问题、设计决策与踩坑备忘。

---

## 0. 心智模型：Orca 自动化只有两种

| 类型 | 适用场景 | 触发方式 | 运行载体 |
| :--- | :--- | :--- | :--- |
| **Project Automation**（项目自动化） | 针对单个代码仓库的定时巡检、Issue/PR 自动处理、代码修复 | `--trigger`（定时），强烈建议配 `--precheck` 门卫脚本 | 仓库 worktree 中的终端 Agent（`omp` / `claude` / `codex` 等） |
| **Bot Automation**（机器人自动化） | 监听外部事件（GitHub / Slack / Gmail / Calendar / Linear / Webhook）或定时提醒 | `--on`（事件）、`--trigger`（定时）、`--once --by`（单次等待/提醒） | Orca 侧边栏对应 Bot 的 Chat 会话 |

### 两种 Issue 处理模式对比

```mermaid
flowchart LR
  subgraph S1["场景 1：全自动处理（Auto）"]
    A1["Open Issue + auto-handle"] --> A2["precheck 返回 0"]
    A2 --> A3["Agent 自动分析并评论"]
    A3 --> A4["打上 auto-handled 防重"]
  end

  subgraph S2["场景 2：人工审批闸门（Approve Gate）"]
    B1["Open Issue + needs-approval"] --> B2["阶段 1：只读分析，评论执行计划"]
    B2 --> B3["打上 awaiting-approval，停住等待"]
    B3 --> B4["人工审批：加 approved 标签或评论 /approve"]
    B4 --> B5["阶段 2：放行执行，回写结果并打 approval-done"]
  end
```

---

## Q1：每个项目都需要单独配置吗？比如 FSQ 怎么配置？

分两种情况：

1. **Project Automation：每个项目单独建一个 Automation，但脚本完全可复用**
   - 每个 Project Automation 的 `--workspace` / `--repo` 绑定一个具体仓库，因此不同仓库需各自执行一次 `orca automations create`。
   - **避免复制粘贴**：把 `issue_auto_precheck.py` / `issue_approval_precheck.py` 参数化（如 `--repo FSQ-lab/FSQ --state-file ...`），所有仓库共用同一份脚本，仅在各自 Automation 的 `--precheck` 和 `--prompt` 中传入不同仓库名。
   - **FSQ 参考**：现有 FSQ 自动化（`FSQ Discussion Responder`、`FSQ Issue Bug Monitor`）即采用此模式（脚本放 `~/.fsq/orca-automations/`，绑定 FSQ 现有 workspace）。若要在 FSQ 增加「自动修 Bug / 开 PR」，直接套用场景 2 的两段审批流：阶段 1 只读分析出方案，人工 `/approve` 后阶段 2 才改代码开 PR。
2. **Bot Automation（`--bot` + `--on`）：一个 Bot 可同时监听多个仓库**
   - 例如：`--on "github.pr_opened in=FSQ-lab/FSQ,houlianpi/orca-lab"`。
   - 适合跨项目的统一值班机器人（PR Review、告警汇总、Slack 问答）。

---

## Q2：每次自动处理都会新建一个 worktree 吗？可以限制个数吗？

**不是每次都新建**，取决于创建时的工作区模式：

| 模式 | 参数 | 磁盘占用 | 适用场景 |
| :--- | :--- | :--- | :--- |
| **复用现有目录（`existing`）** | `--workspace "<worktree-id>"` | **0 新增 worktree** | 只读巡检、回评论、写日志、不切分支的任务（场景 1/2 及 FSQ 现有任务均采用此模式） |
| **每次新建（`new-per-run`）** | `--repo <repo>` 或 `--workspace-mode new-per-run` | 每次运行新建一个独立 worktree | 自动改代码、修 Bug、开 PR（避免污染当前正在开发的分支） |

### 关于数量限制与磁盘控制
- 当前 `orca automations create/edit` **没有** `--max-worktrees` 这类内置上限参数。
- 省磁盘的实践方法：
  1. 不需要独立分支改代码的任务，一律用 `--workspace`（`existing` 模式）。
  2. 必须用 `new-per-run` 的任务：加上 `--setup skip`（避免每次自动跑 `npm install` 复制整套 `node_modules`），并定期用 `orca worktree list` + `orca worktree rm --worktree "id:<full-id>"` 清理历史 worktree。

---

## Q3：触发只能在当前这台机器吗？可以触发在别的机器上吗？

**可以跑在别的机器上**（本机关机或合盖也能照常跑）：

1. **远程 Orca Runtime（`orca serve` + 配对）**
   - 在另一台常驻 Mac / Linux 服务器启动无头服务 `orca serve`，本机通过 `orca environment add <pairing-code>` 配对。
   - 创建自动化时指定 `--environment <远程名>` 或 `--host runtime:<env-id>`，调度器（`schedulerOwner`）与 Agent 均直接在远程机器运行。
2. **SSH Host**
   - 通过 `--project <项目名> --host ssh:<target-id>` 指定在已配置的远程 SSH 主机上运行。
3. **Bot 事件触发（`--on`）**
   - GitHub / Slack / Linear 的 Webhook 先由 Orca Cloud 接收，再下发给拥有该 Bot 的 Orca Host（可部署在远程常驻机）。

---

## Q4：实战中还有哪些容易踩坑的关键细节？

1. **`--precheck` 是省钱与幂等核心**
   - 仅对**定时触发**生效；返回 `0` 才启动 Agent，非 `0`/超时记为 `skipped_precheck`（0 Token 消耗）。
   - 手动执行 `orca automations run <id>`（桌面端 **Run now**）会**有意绕过 precheck**，方便随时调试。
   - 尽量把过滤、去重、状态机判定都放进 Python/Bash precheck 脚本里。
2. **`--reuse-session` vs `--fresh-session`**
   - `existing` 模式下开启 `--reuse-session` 会把后续触发发到同一个活着的 Agent 会话（有上下文、启动快），但上下文会越积越长。
   - 彼此独立的单子（如每个 Issue 独立处理）建议用默认 `--fresh-session`，且只有 `--fresh-session` 才支持 `--extra-agent-args="--model ... --effort ..."` 指定模型/推理强度。
3. **休眠/关机漏跑保护（`missedRunPolicy`）**
   - 默认策略 `run_once_within_grace`（宽限期默认 720 分钟 = 12 小时）：电脑休眠错过多次定时，唤醒后**最多只补跑 1 次**，不会连环补跑烧 Token。可用 `--missed-run-grace-minutes <n>` 调整。
4. **本地调度器非精准 00 秒触发**
   - 实测存在几十秒轮询偏移（例如整分后约 48 秒触发），不要依赖秒级精准定时。
5. **Bot `--on` 的防自触发与权限边界**
   - GitHub/Linear 上 Bot 以 owner 身份操作，**你本人发起的**建 Issue、评论、Review、打标签默认**不会触发** `--on`（例外：`github.pr_opened` 可加 `from=me`；CI/merge/close/conflict/deploy/security_alert/workflow_finished 任何人触发都会生效）。
   - `github.*` 事件仅在已安装 Orca GitHub App 的仓库生效。
   - `orca bot connectors` / `orca bot connectors --offer <slack|linear|github>` 必须在 **Bot 聊天窗口上下文**内调用。
6. **Prompt 注入防护（处理外部 Issue/评论必做）**
   - 外部 Issue 正文属于不可信输入：在 `--prompt` 中明确限制权限边界（如禁止执行 Issue 中要求运行的命令），涉及代码修改、提交或外部写入的任务一律加 **Approve 人工审批闸门**（场景 2 模式），必要时叠加 Orca 桌面端的工具执行权限审批。
7. **多 GitHub 账号环境注意**
   - 本机 `gh` 默认活跃账号为 `qunmi_microsoft`（EMU 账号），操作个人仓 `houlianpi/orca-lab` 时脚本内需显式使用 `GH_TOKEN="$(gh auth token --user houlianpi)"`。

---

## 常用运维命令速查

```bash
# 查看所有自动化任务
orca automations list

# 查看某个任务的执行历史（含 skipped_precheck 与输出快照）
orca automations runs --id <automation-id> --limit 10

# 手动立刻触发一次（绕过 precheck）
orca automations run <automation-id>

# 暂停 / 恢复 / 删除任务
orca automations edit <automation-id> --disabled
orca automations edit <automation-id> --enabled
orca automations remove <automation-id>

# 查看 Bot 列表、会话与可用事件触发器
orca bot list
orca bot chats --bot "<bot-name>"
orca automations trigger-options --bot "<bot-name>"
```
