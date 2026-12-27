# 动态振动 / Dynamic Vibration

把手机正在播放的音乐、视频和电影里的低频节奏转换成触觉振动。提供 **自动版 / Auto** 与 **手动版 / Manual**，都支持中文 / English 切换。

> 本项目基于 [Haptify](https://github.com/ALEX5402/Haptify-android)（作者 ALEX5402）修改，原始版权和 MIT 许可证见 [LICENSE](LICENSE)。本项目不是 Haptify 官方版本。

## 下载

版本：`1.0.5`（`versionCode 24`）

- 自动版 Auto：[DynamicVibration-v1.0.5-Auto-Language.apk](https://github.com/karia101/dynamic-vibration/releases/download/v1.0.5/DynamicVibration-v1.0.5-Auto-Language.apk)
- 手动版 Manual：[DynamicVibration-v1.0.5-Manual-Language.apk](https://github.com/karia101/dynamic-vibration/releases/download/v1.0.5/DynamicVibration-v1.0.5-Manual-Language.apk)

SHA-256：

- Auto：`8e31c3634389c81a0ddafe8b10fae77e37ca2f0be98bd6117f04dafa8b25d753`
- Manual：`47bd7364f15b4be031f97b3504f004c0d3178d6cf0045413657af272e0aa7150`

两个版本共用同一个包名 `com.audio.haptify`，同一台手机一次安装一个版本。切换版本前先卸载当前版本。

## 自动版和手动版

| 版本 | 界面 | 适合 |
| --- | --- | --- |
| 自动版 Auto | 固定使用已经调好的参数，没有参数调节页；语言入口在「支持」卡片的「语言设置 / Language」 | 装好就用的默认体验 |
| 手动版 Manual | 有「参数调节 / Tuning」页面，可改阈值、冷却、时长、强度；语言切换在参数页顶部 | 想自己微调手感 |

两版的默认调校参数相同。手动版点「恢复电影默认值 / Restore movie defaults」即可回到默认值。

## 默认调校参数

- 触发阈值：`3.0 × 平均通量 + 5.0`
- 最短触发间隔：`300ms`
- 单次振动时长：`28–84ms`（最短 `28ms`，最长附加 `56ms`）
- 振动强度：`30–170`
- 低频分析频点：`45 / 65 / 85 / 110 / 140 / 180 / 230 Hz`
- 分析帧 `1024` 采样、步进 `512`、读取缓冲 `512`、额外延迟 `0`
- 抖音和抖音极速版在前台时抑制振动

这些默认值与昨晚稳定版一致；稳定版和语言版的分析代码 / 默认参数逐项核对过。

## 打开应用怎么使用

1. 安装上面的其中一个 APK，打开「动态振动」。
2. 如果系统询问通知、录音权限，选择允许。
3. 在主界面点 **「开始服务 / Start service」**。
4. 系统会弹出屏幕 / 音频捕获授权：
   - **请选择「整个屏幕 / Entire screen」并确认。**
   - **不要选「单个应用 / A single app」，也不要选抖音等某个应用。** Android 14+ 的授权页可能默认选中单个应用；保持单个应用会让 Haptify 被切到后台，并且只捕获那一个应用。
   - 如果先出现应用列表，选它提供的「整个屏幕」选项；只看到应用列表时返回重试。
5. 授权成功后，通知栏会出现「动态振动 · 运行中 / Dynamic Vibration · Running」。
6. 打开要看的视频 / 听音乐，低频节奏会自动触发振动。
7. 不用时回到应用点「停止服务 / Stop service」。

注意：

- 更新 APK、重启手机、手动停止服务后，MediaProjection 捕获授权会失效；再次使用时重新点「开始服务」，再走一次第 4 步。
- 系统显示「正在共享屏幕 / 屏幕共享指示」是 Android 对内部音频捕获的强制要求，**只要使用 AudioPlaybackCapture 就会显示**，关掉它就会无法采集内部音频。这不是本应用额外增加的功能。
- 抖音 / 抖音极速版在前台时振动会被过滤模块抑制，这是按需求保留的；测试振动请使用其他视频或音乐应用。
- 抖音过滤需要「使用情况访问」权限：系统设置 → 应用 → 特殊应用权限 → 使用情况访问 → 动态振动 → 允许。未授权时过滤不会生效。
- 系统「触感反馈 / 触摸振动」总开关需要保持开启，否则振动不会工作。打字时不想振动，可单独关闭输入法按键振动和键盘触感。
- 省电策略可能清理后台服务；遇到自动停止时，给「动态振动」开启后台运行 / 不限制电池。

## 语言切换

- **手动版**：点主界面「参数调节 / Tuning」→ 设置页顶部的语言按钮 → 选择中文或 English。切换后应用会自动重启。
- **自动版**：主界面「支持 / Support」卡片里的「语言设置 / Language」→ 选择中文或 English。切换后应用会自动重启。
- 语言选择会保存到本机；主界面、设置页、通知和快捷设置状态文案会按选择的语言显示。
- **已知范围**：首次启动引导页和部分系统级静态标签目前仍是中文资源；系统弹出的投影授权界面语言由系统决定。

## 常见问题

**为什么一启动就要共享屏幕？**

本应用要采集手机内部正在播放的音频，Android 只允许通过 `MediaProjection` + `AudioPlaybackCapture` 实现，所以系统一定要求一次捕获授权和屏幕共享指示。选择「整个屏幕 / Entire screen」即可；这也是我们最终采用的正常使用方式。若每次更新或重启后再次启动，需要重新授权一次。

**选了抖音后完全没振动？**

这是抖音过滤：抖音在前台时会主动抑制振动。换到其他视频 / 音乐应用测试。

**安装失败 / 提示版本降级？**

同一包名只保留一个安装实例。当前安装版本比要安装的 APK 新时，需要先卸载当前版本，再安装新版本。卸载会清除设置和授权。

**可以把两版同时装上去对比吗？**

不可以，两版包名相同。切换版本需要卸载后重装。

## 已知限制

- 受 DRM / 应用隐私策略保护的内容可能无法被内部音频捕获。
- 不同机型的 MediaProjection 和后台省电策略不同；本版本在 Xiaomi HyperOS 4 / Android 17 上测试使用。
- 首次引导页等静态资源仍为中文；语言切换主要覆盖主界面、参数页、通知和磁贴状态。
- 振动强度还受手机共振、系统触感和当前播放设备（扬声器 / 耳机）影响。

## 原作者与许可

- 原始项目：[ALEX5402/Haptify-android](https://github.com/ALEX5402/Haptify-android)
- 原始版权：Copyright (c) 2025 Alex
- 许可证：MIT，全文见 [LICENSE](LICENSE)
- 本仓库的修改：中文界面与中英文切换、低频触觉触发调校、抖音前台过滤、参数调节页、自动 / 手动双版本、单图标、振幅修复等
- 修改署名：YG（[karia101](https://github.com/karia101)）

## English quick guide

- **Auto**: fixed tuned profile; language setting under Support → Language.
- **Manual**: open Tuning to adjust threshold, cooldown, duration and vibration strength; language switch is at the top of the Tuning page.
- Install only one build: both use the same package name.
- Open the app → tap **Start service** → in the Android capture dialog choose **Entire screen**, not **A single app**. Accept, then play music / video in another app.
- A system screen-sharing indicator is required for internal audio capture and stays visible while capturing.
- Captured audio from Douyin / Douyin Lite is intentionally ignored while those apps are in the foreground. Grant Usage Access if you want that filter to work.
- The system touch-feedback master switch must stay on. After updates, reboots or stopping the service, grant capture again.
- First-run onboarding and a few system-level static labels remain Chinese; the main UI, settings, notifications and quick-settings status follow the selected language.
- Credits: based on Haptify by ALEX5402, MIT License; modifications by YG (karia101).
