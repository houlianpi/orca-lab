# 06 后台 GUI 控制（Computer Use）

当目标原生应用或外部浏览器窗口没有 CLI/API 时，通过 `orca computer` 在后台读取无障碍树并执行点击、输入、快捷键操作，尽量不抢前台焦点与键鼠。

## 我的真实需求
- （开始本模块时填写：例如操控某个无 CLI 的 macOS 桌面应用、自动导出报表、读取窗口状态等）

## 涉及的核心命令
- `orca computer capabilities | permissions`
- `orca computer list-apps | launch-app | list-windows | get-app-state`
- `orca computer wait | click | type-text | press-key | hotkey | paste-text | set-value`
- 参考内置指南：`orca skills get orca-computer-use`

## 最小验收标准（Smoke）
1. 检查 macOS 辅助功能/录屏权限状态（`orca computer permissions`、`orca computer capabilities`）。
2. 选一个安全的原生系统应用（如计算器或备忘录），在后台完成一次 `get-app-state` + 点击/输入验证。

## 实验笔记
- （待补充）
