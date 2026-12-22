# 我的足迹藏宝图 · 安卓安装包

网页版（手机浏览器打开后可「添加到主屏幕」）：https://footprint-treasure.pages.dev/

本仓库做一件事：把线上网页用 Capacitor 套成安卓 App，由 GitHub Actions 自动编译 APK 并发布到 Releases，任何人点开即可下载安装。

- `.github/workflows/build-apk.yml`：抓取线上网页 → 生成 Android 工程 → 编译 → 发布 Release
- `capacitor.config.json`：应用名、包名、深色主题

网页每次更新后，在本仓库点一次 Run workflow 就能出新版本 APK。

> 构建触发记录：2026-12-22T05:45:05Z（免登录直接进地图版）
