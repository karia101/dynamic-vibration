# 动态振动 v1.0.5（versionCode 28）· 手动版

本 Release 提供两个版本（均为中英双语手动版）：

- `DynamicVibration-v1.0.5-Manual-Language.apk`：手动版，versionCode 27。
- `DynamicVibration-v1.0.5-Manual-Language-Tile.apk`：磁贴版，versionCode 28，修复了 Android 14+ 快捷磁贴点按无响应。

磁贴版快捷磁贴已修复：Android 14+ 改用 PendingIntent 启动捕获授权页，控制中心点一下即可开始，再点一下停止。

手动版不会出现在最近任务列表，避免用最近任务清理时被 HyperOS 强制停止；从桌面图标或常驻通知进入应用。

修复：Android 14+ 的整屏捕获配置分支判断写反，导致系统仍弹出单应用选择器；选中应用后应用退后台，前台服务启动被拒并崩溃。现在会直接使用整屏捕获配置。

- 安装后打开应用，点「开始服务」。
- 系统捕获授权里选择 **整个屏幕 / Entire screen**；不要选「单个应用」。
- 抖音/抖音极速版在前台时会抑制振动；请用其他音频/视频应用测试。
- 更新、重启或停止服务后需要重新授权。
- 抖音过滤需要「使用情况访问」权限；系统触感总开关需要开启。
- 打开「参数调节」可调整参数，也可切换中文 / English；「恢复电影默认值」回到默认调校。
- 应用内反馈问题会打开本仓库 Issues：https://github.com/karia101/dynamic-vibration/issues/new

默认参数：阈值 3.0×平均通量+5.0，冷却 300ms，时长 28–84ms，强度 30–170，低频 45–230Hz。

基于 Haptify（MIT，Copyright (c) 2025 Alex）修改，原作者与许可证见仓库。
