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

### 1. 本机环境盘点
- 已安装 Agent（`orca agent installed`）：`omp`（默认）、`pi`、`copilot`、`codex`、`opencode2`。
- 托管多账号（`orca account list`）：当前 0 个（尚未在 Orca 内托管 Claude / Codex / OpenCode / Antigravity 多账号）。
- 会话全文索引（`orca search --index-status`）：已索引 **615 个会话文件 / 32,764 条对话消息**（OMP 224、Copilot 189、Codex 135、Pi 22），检索耗时 ~8ms。

---

### 2. 轻量 Handoff（单向甩活与多 Agent 协作）

#### 日常怎么触发（按推荐度）
1. **直接用自然语言跟当前 Agent 说**（90% 场景最顺手）：
   - *“把刚才那个 Bug 甩一个子 worktree 给另一个 omp/codex 去查，别打断我这边。”*
   - *“在当前目录再开一个 chat，只读 review 一下我刚改的文档。”*
   - *“看看刚才派出去的 agent 做完了没，把结论读回来。”*
2. **Orca 桌面端 UI**：仓库旁点 **New Worktree**（需要独立分支），或在当前 worktree 里点 **`+` 新开 Chat 标签页**（同目录并行，0 额外磁盘）。
3. **CLI 直接调用**：
   ```bash
   # 新开独立子 worktree 甩活（自动建立 parent/child lineage，推荐 --surface chat）
   orca worktree create \
     --name "handoff-faq-review" \
     --repo "name:orca-lab" \
     --agent omp \
     --surface chat \
     --prompt "只读 Review 01-automations-bots/FAQ.md 并给出 3 条改进建议"

   # 在当前目录并行拉起一个 Agent（不新建 worktree，省磁盘）
   orca agent launch --agent omp --surface chat --prompt "..."

   # 查看所有 Agent 会话 & 一键读回结果
   orca agent list
   orca agent read <orca-session-id>

   # 完成后清理临时 worktree
   orca worktree rm --worktree "id:<full-worktree-id>"
   ```

#### `--surface chat` vs `--surface terminal`
- **优先 `--surface chat`**：结构化对话、无 ANSI 乱码、`orca agent read` 可干净取回结果、桌面端随时可接管追问。
- **仅在需要原始 TUI 交互或目标 Agent 不支持结构化 chat 时用 `--surface terminal`**。

#### 什么场景该用 Handoff？
| 场景 | 建议 | 原因 |
| :--- | :--- | :--- |
| 写 A 功能中途发现无关的 B Bug / 小需求 | **用 Handoff（新 worktree）** | 不用 `git stash` 打断当前上下文，独立分支并行推进 |
| 跨模型互相 Review（写完换另一个模型审） | **用 Handoff（同目录 `agent launch` 或新 worktree）** | 零历史偏见，避免同一会话自我附和 |
| 需要保留可见独立窗口，方便随时亲自接管 | **用 Handoff（`--surface chat`）** | 留在 Orca 左侧栏，比内部 subagent 透明可控 |
| 主任务内部的临时小调研 / 并行读文件 | **不用 Handoff**（交给当前 Agent 内部 subagent） | 避免左侧栏产生大量一次性 worktree 垃圾 |
| 周期巡检 / GitHub 事件自动响应 | **不用 Handoff**（用模块 01 的 Automation） | Handoff 是一次性人工发起，周期/事件归 Automation |

---

### 3. 全机跨 Agent 历史会话全文检索（`orca search`）

- 特点：统一索引本机所有受支持 Agent（OMP / Copilot / Codex / Pi 等）的 `user` 与 `assistant` 对话文本（不索引冗长 tool output，噪音极低），命中后直接输出高亮上下文和可执行的 `resume` 命令。
- 常用命令：
  ```bash
  # 全机检索，按最新排序
  orca search "skipped_precheck" --sort newest --limit 5

  # 限定某个目录（不混入其他项目）
  orca search "approval gate" --path "/Users/qunmi/Documents/Github/orca-lab"

  # 限定特定 Agent 或时间范围
  orca search "migration" --agent codex --agent copilot --since 2026-12-01T00:00:00Z

  # 刚结束的会话强制刷新索引（最多等 5s）再搜
  orca search "刚聊过的关键词" --fresh

  # 查看索引健康状态
  orca search --index-status
  ```
- 跨机器：配合 `--environment <远程名>` 可直接检索配对远程机器上的历史会话。

---

### 4. 多账号管理（`orca account`）
- 适用场景：同一 Agent（Claude / Codex / OpenCode / Antigravity）有多个订阅账号（公司号 + 个人号，或主号撞限额切备用号）。
- 核心命令：
  - `orca account list`：查看各 provider 托管账号与当前激活账号及限额状态。
  - `orca account add <provider>`：新增隔离账号配置。
  - `orca account select <provider> <account>`：一键切换默认账号，后续新开会话自动生效。
