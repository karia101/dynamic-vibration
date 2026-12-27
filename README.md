# 动态振动 / Dynamic Vibration

把手机正在播放的音乐、视频和电影里的低频节奏转换成触觉振动。**本仓库发布手动版和磁贴版两个版本（中英双语）**。

> 本项目基于 [Haptify](https://github.com/ALEX5402/Haptify-android)（作者 ALEX5402）修改，原始版权和 MIT 许可证见 [LICENSE](LICENSE)。本项目不是 Haptify 官方版本。

## 下载

两个版本功能相同，都是手动版、都支持中文 / English：

- **手动版 Manual**（`versionCode 27`）：[DynamicVibration-v1.0.5-Manual-Language.apk](https://github.com/karia101/dynamic-vibration/releases/download/v1.0.5/DynamicVibration-v1.0.5-Manual-Language.apk)
  - SHA-256：`1a42e898821fab35e38cd0f6803174ad6df4a6e62a512a897726b903badf813a`
- **磁贴版 Tile**（`versionCode 28`）：[DynamicVibration-v1.0.5-Manual-Language-Tile.apk](https://github.com/karia101/dynamic-vibration/releases/download/v1.0.5/DynamicVibration-v1.0.5-Manual-Language-Tile.apk)
  - SHA-256：`540b1ad7a639729ac72e49757e2247ca7e51084e9e38494366b4a7c8d811a56e`
  - 额外修复了 Android 14+ 控制中心磁贴点按无响应；要使用顶部磁贴就装这个版本。

包名：`com.audio.haptify`。手机上一次只安装一个版本；切换版本前先卸载当前版本。

**最近任务说明**：手动版不会出现在最近任务列表中，因此用最近任务上滑清理其他应用时不会把它强制停止。需要回到应用时，点桌面图标或常驻通知进入；停止服务请用应用内的「停止服务」按钮。

## 手动版有什么

- 「参数调节 / Tuning」页面可以调触发阈值、最短触发间隔、振动时长、强度上下限和预留参数。
- 参数页顶部可以切换 **中文 / English**，切换后应用自动重启。
- 点「恢复电影默认值 / Restore movie defaults」可以回到默认调校。
- 打开后主界面有「开始服务 / Start service」和「停止服务 / Stop service」。
- 「反馈问题 / Report an issue」会打开本仓库的 Issues 页面。

## 默认调校参数

- 触发阈值：`3.0 × 平均通量 + 5.0`
- 最短触发间隔：`300ms`
- 单次振动时长：`28–84ms`（最短 `28ms`，最长附加 `56ms`）
- 振动强度：`30–170`
- 低频分析频点：`45 / 65 / 85 / 110 / 140 / 180 / 230 Hz`
- 分析帧 `1024` 采样、步进 `512`、读取缓冲 `512`、额外延迟 `0`
- 抖音和抖音极速版在前台时抑制振动

这些默认值与昨晚稳定版相同；参数加载代码已逐项核对。

## 控制中心磁贴

如果系统收回后台权限、清理后服务被停掉，可以安装**磁贴版**：不用回到应用，直接下拉控制中心点一下「动态振动」磁贴，按提示重新授权「整个屏幕」就能重新启动。系统收回权限后仍需要重新授权，磁贴只是让重新开启更省事。


下拉控制中心，找到「动态振动」磁贴：

- 点一下磁贴，会打开屏幕/音频捕获授权；选择「整个屏幕」并确认后开始振动。
- 再点一下磁贴，停止振动。
- 如果控制中心里暂时看不到，点控制中心的编辑/添加按钮，把「动态振动」磁贴加进去。

磁贴版（versionCode 28）使用 Android 14+ 的 `PendingIntent` 授权入口；手动版（versionCode 27）的磁贴入口未做这项修复，请用应用内按钮启动。

## 打开应用怎么使用

1. 安装 APK，打开「动态振动」。
2. 系统询问通知、录音权限时选择允许。
3. 在主界面点 **「开始服务 / Start service」**。
4. 系统会弹出屏幕 / 音频捕获授权：
   - **选择「整个屏幕 / Entire screen」并确认。**
   - **不要选「单个应用 / A single app」，也不要选抖音等某个应用。** Android 14+ 的授权页可能默认选中单个应用；单个应用会让 Haptify 被切到后台，并且只捕获那一个应用。
   - 如果先出现应用列表，请返回并改选「整个屏幕」。
5. 授权成功后，通知栏会出现「动态振动 · 运行中 / Dynamic Vibration · Running」。
6. 打开要看的视频或音乐，低频节奏会自动触发振动。
7. 不用时回到应用点「停止服务 / Stop service」。

注意：

- 更新 APK、重启手机、手动停止服务后，捕获授权会失效；再次使用时重新点「开始服务」并完成第 4 步。
- 系统的屏幕共享提示是 Android 内部音频捕获（AudioPlaybackCapture）的强制要求；只要使用该功能就会显示，不是本应用额外加的功能。
- 抖音 / 抖音极速版在前台时，振动会被过滤模块抑制；测试请用其他视频或音乐应用。
- 抖音过滤需要「使用情况访问」权限：系统设置 → 应用 → 特殊应用权限 → 使用情况访问 → 动态振动 → 允许。未授权时过滤不会生效。
- 系统「触感反馈 / 触摸振动」总开关需要保持开启。打字时不想振动，可单独关闭输入法按键振动和键盘触感。
- 省电策略可能清理后台服务；遇到自动停止时，给「动态振动」开启后台运行 / 不限制电池。

## 语言切换

点主界面「参数调节 / Tuning」→ 设置页顶部的语言按钮 → 选择中文或 English。切换后应用会自动重启，语言选择会保存在本机。

主界面、设置页、通知和快捷设置状态文案会跟随语言切换。**已知范围**：首次启动引导页和部分系统级静态标签仍为中文；系统弹出的投影授权界面语言由系统决定。

## 常见问题

**为什么一启动就要共享屏幕？**

本应用通过 `MediaProjection` + `AudioPlaybackCapture` 采集手机内部正在播放的音频，所以 Android 一定要求一次捕获授权和屏幕共享指示。选择「整个屏幕 / Entire screen」即可；每次更新、重启或停止服务后再次启动，需要重新授权。

**选了抖音后完全没振动？**

这是抖音前台过滤。换到其他视频 / 音乐应用测试。

**安装失败 / 提示版本降级？**

手机上一个包名只保留一个安装实例。当前安装版本比要安装的 APK 新时，需要先卸载当前版本再安装。卸载会清除设置和授权。

## 已知限制

- 受 DRM / 应用隐私策略保护的内容可能无法被内部音频捕获。
- 不同机型的 MediaProjection 和后台省电策略不同；本版本在 Xiaomi HyperOS 4 / Android 17 上测试使用。
- 首次引导页等静态资源仍为中文；语言切换覆盖主界面、参数页、通知和磁贴状态。
- 振动强度还受手机共振、系统触感和当前播放设备（扬声器 / 耳机）影响。

## 反馈

- Issue：https://github.com/karia101/dynamic-vibration/issues
- 应用内「反馈问题」按钮会打开：https://github.com/karia101/dynamic-vibration/issues/new

## 原作者与许可

- 原始项目：[ALEX5402/Haptify-android](https://github.com/ALEX5402/Haptify-android)
- 原始版权：Copyright (c) 2025 Alex
- 许可证：MIT，全文见 [LICENSE](LICENSE)
- 修改内容：中文界面与中英文切换、低频触觉触发调校、抖音前台过滤、参数调节页、单图标、振幅修复等
- 修改署名：YG（[karia101](https://github.com/karia101)）

## English quick guide

- This repository releases two builds: **Manual** (`versionCode 27`) and **Tile** (`versionCode 28`). The Tile build includes the Android 14+ Quick Settings tile fix; both are bilingual manual builds.
- Install the APK, open the app, grant notification and audio permissions, and tap **Start service**.
- In the Android capture dialog choose **Entire screen**, not **A single app**. Accept; then play music or video in another app.
- A system screen-sharing indicator is required for internal audio capture and stays visible while capturing. After updates, reboots or stopping the service, grant capture again.
- Open **Tuning** to adjust the parameters and switch between Chinese and English; **Restore movie defaults** resets the defaults.
- Douyin / Douyin Lite are intentionally filtered while in the foreground; grant Usage Access for that filter.
- Keep the system touch-feedback master switch on. The first-run guide and a few system-level static labels remain Chinese.
- Credits: based on Haptify by ALEX5402, MIT License (Copyright (c) 2025 Alex); modifications by YG (karia101).
