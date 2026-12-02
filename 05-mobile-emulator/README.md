# 05 移动端模拟器 / 真机直控（iOS / Android）

在 Orca 侧边栏直接挂载 iOS Simulator 或 Android 模拟器/真机，通过 CLI 执行点击、输入、手势、硬件按键、旋转与无障碍树检查。

## 我的真实需求
- （开始本模块时填写：例如 App 端到端回归、复现某条页面跳转路径、配合 logcat 排查问题等）

## 涉及的核心命令
- `orca emulator list | attach <device> | kill`
- `orca emulator tap <x> <y> | type <text> | gesture <json> | button <name> | rotate <o>`
- `orca emulator exec --command ...`
- 参考内置指南：`orca skills get orca-emulator` / `orca skills get orca-emulator-android`

## 最小验收标准（Smoke）
1. 挂载一台已启动的 iOS Simulator 或 adb Android 设备（`orca emulator attach`）。
2. 完成「查看设备列表 → 执行一次点击/按键 → 读取界面状态或日志 → 断开清理」的最小闭环。

## 实验笔记
- （待补充）
