# 简体中文汉化（zh-cn 分支）

本分支为 **decky-optiscaler 0.0.7** 提供简体中文界面翻译。

- 基于上游 tag `v0.0.7` 创建
- `dist/index.js` 为汉化后的预构建前端（上游仓库默认忽略 dist/，所以用 `git add -f` 纳入分支）
- 只翻译显示文案；被代码拿来比较的值保持英文
- 安装：把 `dist/index.js` 替换到掌机插件目录对应位置后重启 plugin_loader
- 上游插件更新会覆盖汉化，升级后需要重新替换

上游项目：https://github.com/decky-optiscaler （fork 自上游仓库）
