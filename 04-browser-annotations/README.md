# 04 内置浏览器自动化 & 页面批注闭环

通过 Orca 内置浏览器的无障碍树（`snapshot` + `@eN`）驱动页面、管理多套登录态 Profile，并用 `tab annotations` 把页面批注直接喂给 Agent 改代码。

## 我的真实需求
- （开始本模块时填写：例如本地前端页面视觉走查、多账号 Profile 切换、页面直接圈注让 Agent 改样式等）

## 涉及的核心命令
- `orca tab create | list | show | current | annotations | close`
- `orca tab profile list | create | set | clone`
- `orca snapshot` → `orca click | fill | type | select | keypress | scroll | eval | screenshot`
- `orca set device | offline | media`

## 最小验收标准（Smoke）
1. 启动一个本地静态示例页，用 `orca tab create` 打开并完成 `snapshot` → `fill/click` → `screenshot` 全链路。
2. 在内置浏览器里给页面留一条批注，用 `orca tab annotations` 读取并完成一次「批注 → 改代码 → 刷新验证」闭环。

## 实验笔记
- （待补充）
