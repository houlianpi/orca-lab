# 08 插件开发（自定义面板/Hooks）与 Artifacts / Skills 分享

定制属于自己的 Orca 扩展：侧边栏 HTML/TSX 面板、自定义编辑器、响应 Agent/Workspace 生命周期的 Node Worker 钩子，以及对外分享 Artifacts 与 Skills。

## 我的真实需求
- （开始本模块时填写：例如做一个项目专属状态面板、在 Agent 结束时触发自定义通知/检查、打包团队 Skills 等）

## 涉及的核心命令
- `orca plugin create | dev watch | dev load | dev reload | dev emit | dev hook | check | test`
- `orca agent hooks`
- `orca artifacts`
- `orca skills installed | share`
- 参考内置指南：`orca skills get orca-plugin-authoring`

## 最小验收标准（Smoke）
1. 用 `orca plugin create` 在本目录下脚手架一个最小插件，并用 `orca plugin dev load` / `orca plugin open` 在 Orca 中渲染出来。
2. 跑通一次 `orca plugin check` 与生命周期事件测试（`orca plugin dev emit`）。

## 实验笔记
- （待补充）
