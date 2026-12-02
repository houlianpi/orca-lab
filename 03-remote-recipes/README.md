# 03 远程算力配对 & Per-Workspace 环境 Recipe

把 Orca 的工作区与 Agent 调度到远程机器，或通过 `orca.yaml` 的 `environmentRecipes` 为每个 worktree 按需创建一次性隔离环境（容器 / VM / 云沙箱 / SSH）。

## 我的真实需求
- （开始本模块时填写：例如把重编译/测试丢到远程主机、为每个分支准备干净容器环境等）

## 涉及的核心命令
- `orca serve`（远程端） / `orca environment add | list | show | rm`（本地端）
- `orca host list | rm`
- `orca vm recipe doctor` / `orca vm env doctor`
- `orca worktree activate --worktree <selector>`
- 参考内置指南：`orca skills get orca-per-workspace-env`

## 最小验收标准（Smoke）
1. 盘点本机已配对的远程环境与 SSH hosts（`orca environment list`、`orca host list`）。
2. 编写一个最小可验证的 `orca.yaml` recipe（或完成一次远程配对），通过 `orca vm recipe doctor` / `orca vm env doctor` 校验。

## 实验笔记
- （待补充）
