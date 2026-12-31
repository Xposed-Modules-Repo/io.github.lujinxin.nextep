<p align="center">
  <img src="https://raw.githubusercontent.com/lujinxin/NeXtep/main/assets/nextep-logo.png" alt="NeXtep icon" width="220">
</p>

<h2 align="center">NeXtep — A Tribute to and Continuation of OneStep</h2>

<p align="center">
  <a href="#english">English</a> / <a href="#中文">中文</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-14%2B-3DDC84?style=flat&logo=android&logoColor=white" alt="Android 14+ (experimental on 14 and 15)">
  <img src="https://img.shields.io/github/v/release/Xposed-Modules-Repo/io.github.lujinxin.nextep?display_name=release" alt="Latest release">
  <img src="https://img.shields.io/badge/status-stable-2EA44F?style=flat" alt="Status: stable">
  <img src="https://img.shields.io/badge/Root-Required-C62828?style=flat" alt="Root required">
  <img src="https://img.shields.io/badge/license-Apache--2.0-4C1?style=flat" alt="Apache License 2.0">
  <img src="https://img.shields.io/badge/LSPosed-Module-3F51B5?style=flat" alt="LSPosed module">
  <img src="https://img.shields.io/badge/Kotlin-Source-7F52FF?style=flat&logo=kotlin&logoColor=white" alt="Kotlin source">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/lujinxin/NeXtep/main/assets/screenshots/workspace-overview.jpg" alt="NeXtep workspace overview" width="17%">&nbsp;
  <img src="https://raw.githubusercontent.com/lujinxin/NeXtep/main/assets/screenshots/quick-settings.jpg" alt="NeXtep Quick Settings workspace" width="17%">&nbsp;
  <img src="https://raw.githubusercontent.com/lujinxin/NeXtep/main/assets/screenshots/recent-tasks.jpg" alt="NeXtep recent tasks page" width="17%">&nbsp;
  <img src="https://raw.githubusercontent.com/lujinxin/NeXtep/main/assets/screenshots/app-settings.jpg" alt="NeXtep app settings" width="17%">&nbsp;
  <img src="https://raw.githubusercontent.com/lujinxin/NeXtep/main/assets/screenshots/multitasking.jpg" alt="NeXtep multitasking workspace" width="17%">
</p>

## English

**NeXtep** is an **LSPosed module** that adds a **native side workspace** to ColorOS 16 / 17 while keeping the **stock launcher**. Move apps between **one main window and three live slots**, or move an app or landscape game into the upper control area and interact with it there.

The project primarily targets **OnePlus PLK110**, previously verified on **Android 16 / ColorOS 16**. Recent feature and compatibility testing is based on **Android 17 / ColorOS 17**. It relies on private Android and ColorOS behavior, so **other devices, ROM versions, and vendor launchers require adaptation**.

**Stable release 2.3.3** · Follow the [beta branch](https://github.com/lujinxin/NeXtep/tree/beta) for development builds.

[Download and release notes](https://github.com/Xposed-Modules-Repo/io.github.lujinxin.nextep/releases) · [Demo video on Bilibili](https://www.bilibili.com/video/BV1iKHj6fEtL)

[Features](#features) · [Apps in the control area](#apps-in-the-upper-control-area) · [Notification banners](#repair-notification-banners) · [Energy monitoring](#energy-monitoring-and-resource-use) · [Requirements](#requirements) · [Installation](#installation) · [Workspace controls](#open-and-close-the-workspace) · [External commands](#external-commands) · [Behavior switches](#behavior-switches)

### Features

#### Workspace and layout

- **Stock launcher:** keeps the ColorOS launcher without registering a replacement HOME app, with adaptations for launcher shortcut menus, desktop search, and the assistant panel.
- **Experimental launcher support** — Xiaomi HyperOS (China and global launchers) and Honor MagicOS. Adaptations for some Honor devices help apps fit their slots and regain their original size when returning to the main window. Compatibility varies by device and system version.
- **One main window and three live slots** — Move whole tasks between windows. The preview scales with the window during the transition. When leaving a landscape game, the app icon and wallpaper follow the portrait home screen layout as it comes back into view.
- **Left and right layouts** — Tap either side of the layout switch or drag the slider and release to move the sidebar. The slider follows your finger and the exit arrow turns with the layout.
- **Liquid glass** — Workspace buttons, the app search field, media and video controls, volume sliders, and the **+** buttons in empty slots share a liquid-glass appearance.
- **Portrait and both landscape orientations:** keep the control area and three slots in their layout relative to the phone while the main app follows system rotation. The embedded video can follow the screen direction independently, without moving the control area or rebuilding the slot layout.
- **Navigation-button adaptation:** optionally fit the main window and slots around the system navigation bar. Enable it for three-button navigation and disable it for gesture navigation; after changing the system navigation mode, toggle the option again.
- **Task retention:** restore eligible slot tasks that remain in the system when closing and reopening the workspace. Locking pauses slot output; unlocking restores the workspace with its tasks.
- **System integration:** coexists with native floating windows above the workspace panels, and includes adaptations for keyboard focus, notification shade and Control Center interaction, brightness controls, and video-window sizing.

From left to right, the five control-area pages are **Tasks**, **Controls**, **Video**, **App**, and **App volume**. From **Controls**, swipe right for recent tasks or swipe left to explore the other three pages.

#### Task management

| Action | How to use it |
|--------|---------------|
| Put the main app in a slot | With a regular app in the main window, tap the **+** in an empty slot. |
| Add from Recents | Center the desired task card in system Recents, then tap an empty slot's **+**. Recents stays open so you can add more apps. Centered card detection supports ColorOS Launcher 17.6.3. Exit split screen before adding a grouped split-screen card. |
| Exchange a slot with the main window | Tap an occupied slot, or long-press it and drag it onto the main window. |
| Move or exchange slots | Long-press an occupied slot and drag it onto an empty slot to move, or another occupied slot to exchange. Drop targets are highlighted during dragging. |
| Open an app in the main window | Tap its icon in the app strip. |
| Add from the app strip | Long-press an app icon and drag it onto the target slot. |
| Move a slot app to the background | Swipe outward: left for left-side slots, right for right-side slots. No long press is needed. This gesture can be disabled in Settings. |
| Move to the background by dragging | Long-press a slot and drag it onto the control area; release when **Release to move to background** appears. This remains available when swipe dismissal is disabled. |

Moving a slot app to the background frees the slot while retaining its task and leaving the main window unchanged. Opening an app from the launcher when it already occupies a slot exchanges it with the main window.

The optional **Minimize the main-window app when switching from the top bar** setting moves the previous main app into an empty slot when switching from the app strip. If all slots are occupied, the previous app moves to the background. It is disabled by default.

#### Recent tasks

- Swipe right from **Controls** to open **Tasks**. Tap a card to restore it in the main window, or long-press and drag it into a slot.
- Swipe up on a card to close the app or down to toggle its ColorOS background lock. A lock icon marks apps that will stay open when you clear recent tasks.
- Swipe left with two fingers on the **Tasks** page to return to **Controls**.
- Swipe up with two fingers to clear background tasks. Locked tasks and apps in use in the workspace are preserved.

#### Cross-window sharing

Drag text, images, or files from the main app onto an occupied slot to open the receiving app’s share screen. **Return to the source app after sharing** brings back the original app when the share flow ends. **Block system drag suggestions in the workspace** keeps the ColorOS suggestions bar from taking over the drag.

#### App strip and cloned apps

- **App search** — Tap the magnifying glass to expand the search field and bring up the keyboard. As the field opens, icons shift and app names fade in. Search by app name or package name. Tap the close button to collapse the field. Hide the shortcut in **Settings → App strip**.
- **Automatic ordering:** arrange app shortcuts by recent usage; this is the default mode.
- **Manual ordering:** choose up to **36 apps**, remove shortcuts, and long-press selected entries to reorder them.
- **System app clones:** show cloned apps in the app strip and manual selection list, with clone labels to distinguish them from the original apps. On ColorOS, choosing a specific original or cloned app also reduces repeated clone-selection prompts.

#### Gestures and app exclusions

- **Four-finger gesture:** pinch four fingers together to enter the workspace and spread them apart to exit. It is enabled by default and can be switched independently of the status-bar gesture.
- **Game exclusion** — Enabled by default. Four-finger gestures pause when a game recognized by the system is visible in the main window, any slot, or the upper **App** page.
- **App blacklist** — Select apps to pause four-finger gestures whenever the app or its system clone is visible in the main window, any slot, or the upper **App** page. The list is empty by default.

These exclusions apply to the four-finger gesture. Other workspace entry points remain available.

#### Top functions and workspace monitoring

In **Settings → Top functions**, enable monitoring, media controls, or the jump game independently. Drag the handles to reorder them, then swipe up or down in the workspace header to cycle through the enabled pages. The media controls show artwork and track details and provide previous, play/pause, and next actions when the media session supports them.

When monitoring is enabled, open **Workspace monitoring** under **Top functions**, choose up to nine of 42 readings and use **Restore defaults** to reset the grid. The defaults cover upload and download speed, free storage, memory usage, CPU and GPU frequency and usage, and battery temperature. Other options include Wi-Fi link rates, cellular signal, cumulative traffic, screen brightness, processor temperatures, and battery cycle count. Availability varies by device and connection.

The panel retains readings across screen lock and refreshes transfer rates shortly after unlock.

#### Control-area video

The **Video** page can automatically display system picture-in-picture (PiP) and eligible floating video windows provided by apps. The source app handles playback. OEM freeform windows and secure or protected video are generally unsupported.

1. Start playback in the source app and enable system PiP or the app's own floating video window.
2. Open the workspace. With **Automatically capture floating video** enabled, a supported floating window moves into the **Video** page.
3. Swipe left or right across the control area to switch between **Controls** and **Video**. If the window remains outside, use the video shortcut on **Controls** or tap **Show video here** on **Video**.

Tap the video to show or hide playback buttons and the progress bar. The controls fade out after a short delay. Tap during the fade to bring them back immediately.

| Control | Behavior |
|---------|----------|
| Play / pause | Use the source app's media session or an available native player control. Availability depends on the player. |
| Previous / next | Switch episodes or tracks when the source player supports these actions. |
| Seek | Drag the progress slider when the player reports duration, playback position, and seek support. |
| Return to playback in app | Return to the original player or expand system PiP. For supported Bilibili mini-players, this reopens the current video or live room. The button appears when the player provides a return action. |
| Show full picture / Fill area | Default to uniform scaling with the complete picture centered in both axes. Choose fill explicitly to crop the edges and cover the area. |
| Return to floating window | Restore the original native window. The return shortcut on **Controls** provides the same action. |
| Close | Request the source player's own close action when available. |

- **Independent orientation:** the control area stays in place while the picture follows the current system display direction. With the phone held sideways, the control region appears tall: a portrait picture can use that space, while a landscape picture remains upright and gets space above and below when needed. System rotation lock is respected.
- **Retained embedding:** a rotation keeps the same valid native window embedded, rather than returning it to a floating window and capturing it again. Rotation also keeps the selected full-picture/fill mode.
- **Frosted surrounding area:** unused space shows the panel's wallpaper and frost effect. Black bars already drawn by the source player remain part of its picture; they are not detected or removed automatically.

Locking the device or closing the workspace restores the native window. A manually returned window stays outside after unlocking until it is captured again.

**Sharper Bilibili video (optional)**

Select Bilibili (`tv.danmaku.bili`) in NeXtep's LSPosed scope and restart Bilibili. When its own mini-player is docked, NeXtep requests a larger rendering size to match the video panel. Releasing the window restores its original size. If the scope is off or the player cannot resize its video, NeXtep scales the original window as before. Your stream quality setting, system PiP and other apps are unaffected.

#### Apps in the upper control area

1. Open an app or landscape game in the main window. Swipe left from **Video** to open the **App** page.
2. Check the app name and tap **Show app here**. Once the app moves into the upper area, you can tap, swipe, or use multi-touch gestures directly in the app.
3. To switch pages, swipe horizontally on the short bar at the bottom of the picture or in the space around it. Return to **App** to continue.
4. Tap **…** in the upper-right corner and choose **Return to main window** or **Send to background**.

All three sidebar slots remain available. Locking the device pauses the picture until you unlock it. Closing the workspace sends the upper app to the background. Some apps and games may reload when moving between displays.

#### App volume

Swipe left from **App** to open **App volume**. The system media volume slider stays to the left of the app sliders and remains available even when no app is playing media. Scroll horizontally through the app sliders if they do not all fit.

| Control | Behavior |
|---------|----------|
| System volume | Drag the slider to adjust media volume. Tap the icon below to mute or restore it. The slider follows media volume changes made with the phone's volume keys. |
| App volume | The unnumbered slider sets the volume for the whole app (0%–100%). The setting follows the app into the background and applies to new players. |
| Numbered sliders | When an app has several players running at once, adjust each one independently as a percentage of the app volume. |
| Mute / restore | Tap the icon below a slider to mute the app or an individual player. Tap again to restore that slider's last nonzero level. |
| Cloned apps | The original app and its system clones have separate volume controls. |

Numbers identify players independently of window position. When a player is released, its individual setting expires. Windows that share a single player share its volume control.

System media volume limits the output of every app. A dash means adjustment is unavailable. An asterisk beside the percentage means at least one player does not support adjustment. A yellow exclamation mark indicates that a change may not have taken full effect. Tap it to retry.

#### Repair notification banners

If a notification makes a sound and appears in the notification shade but no banner appears at the top of the screen, open **Advanced → Runtime and diagnostics → Notification banners** to check the system setting.

- **Off** — Tap **Repair**, then **Turn on**. Once you confirm, NeXtep enables the system banner setting for all apps and checks that the change took effect.
- **On** — Tap **Check** to refresh the status. If banners are missing for one app, check its notification permissions, notification categories, and Do Not Disturb.
- **SystemUI unavailable** — Select SystemUI in NeXtep’s LSPosed scope and restart the device.

The repair only changes how notifications appear. It leaves notification delivery, app permissions, notification categories, and Do Not Disturb settings unchanged.

#### Energy monitoring and resource use

Open **Advanced → Runtime and diagnostics → Energy monitor** to view live readings and copy a report.

| Readings | Included information |
|----------|----------------------|
| Device battery | Battery level, temperature and temperature change, charge state, voltage, current, estimated net battery power, average discharge power from unplugged samples, thermal status, and power-saving mode. |
| Workspace runtime | Workspace state, retained slot displays, aggregate slot frame updates, module task queries and preview captures, and overall SystemUI host CPU usage. |

Sampling runs every **5 seconds** while this page is visible and the device is unlocked. Leaving the page or locking the device stops sampling. Unsupported readings appear as **—**.

Battery readings describe the whole device; charging power is not the device's total consumption. CPU usage covers the entire shared SystemUI process, with 100% representing one CPU core. These readings cannot isolate NeXtep's own battery consumption.

The workspace reduces idle task polling, combines pending refreshes, and avoids redundant preview captures. Retained slot displays request **60 Hz** independently of the physical screen's refresh rate. Slot output and task polling are suspended while locked, and the retained workspace resumes after unlocking.

#### Appearance and text

The control area and slot backgrounds use the wallpaper, including adaptations for ColorOS live wallpaper. Frosting leaves app content sharp.

| Setting | Options and behavior |
|---------|----------------------|
| Top display content | Choose the NeXtep icon (default), time, date and weekday, blank space or custom text. Two spaces separate the date and weekday. Changes take effect immediately. |
| Clock seconds | Optional, disabled by default; the switch appears beside the time option. |
| Custom text | The editor appears in custom-text mode. Drafts are remembered when switching modes; tap **Save text** to apply edits. |
| Looping text | Disabled by default. Enable continuous scrolling for both short and long text; otherwise text is centered and overflow is ellipsized. Scrolling pauses while the workspace is hidden. |
| Font | Search, preview, and select fonts installed on the device, or choose a generic font family. System default follows the device's font setting. |
| Text size and weight | **10–28 sp**, default **16 sp**, with optional bold styling and an input preview. |
| Frost strength | **0–100**, default **50**. Release the slider to save and apply the value to the control area and slot backgrounds. |
| Launcher icon | Choose default, spring, summer, autumn, winter, or dark artwork, or switch automatically with the season. System dark mode or power-saving mode temporarily uses the dark icon. Icon changes preserve its launcher position. |

#### Settings, languages, and updates

- **Settings / Advanced / About:** use bottom navigation to switch between workspace settings, runtime diagnostics and external-control commands, and project information. The settings interface follows the system's light or dark theme and uses a liquid-glass bottom navigation bar.
- **Advanced** — **Runtime and diagnostics** includes the energy monitor and notification banner repair. **Shell commands** lists prerequisites, copy buttons, and setup instructions.
- **Languages:** follow the system or select **Simplified Chinese, Traditional Chinese, English, Japanese, or Korean** for the app and workspace.
- **Settings shortcut:** tap the control area's gear button to open NeXtep settings while keeping workspace mode active.
- **About** — Check the installed version, look for updates, and view licenses and credits. **Open-source acknowledgements** lists each project's purpose and license. Tap an entry to open its GitHub repository. External links open in the default browser when available.
- **Update download:** view available release notes and open the APK download in a browser. Downloaded updates are installed manually.

### Requirements

- **OnePlus PLK110**: previously verified on **Android 16 / API 36, ColorOS 16**; recent partial device testing uses **Android 17 / API 37, ColorOS 17**.
- The minimum installation version is **Android 14 / API 34**. Support for Android 14 and Android 15 is experimental. GPU power readings require Android 15 or later and device support.
- Use a system build and launcher adapted for the device. ColorOS 16 / 17 is the primary target; Xiaomi HyperOS and Honor MagicOS launcher support is experimental.
- **KernelSU** or another compatible root solution.
- **Zygisk and LSPosed** with modern libxposed API support.
- Enable the module for the applicable system components in the bundled [scope list](https://github.com/lujinxin/NeXtep/blob/main/app/src/main/resources/META-INF/xposed/scope.list), including SystemUI, system framework, launcher, app-clone service, and assistant panel.

This module modifies **SystemUI, Launcher, and system-server behavior**. **Keep a working recovery path**, and disable the module if the device enters a boot loop or core UI becomes unstable.

Testing has not covered every app or edge case. Other devices and ROMs require separate adaptation; untested configurations have no compatibility guarantee.

### Installation

1. Download the APK from [GitHub Releases](https://github.com/Xposed-Modules-Repo/io.github.lujinxin.nextep/releases), or build it using [docs/BUILDING.md](https://github.com/lujinxin/NeXtep/blob/main/docs/BUILDING.md).
2. Install it on the target device.
3. Enable NeXtep in LSPosed for the applicable system components in the bundled scope list. The Bilibili scope is optional.
4. Reboot the device.
5. Open NeXtep's **Settings** page to configure the workspace and add its Control Center tile.

### Open and close the workspace

After enabling the module and rebooting, unlock the device. Use any of these entry points:

- **Status-bar gesture:** swipe horizontally to the left from the top-right status-bar area. Swiping down still opens the system notification shade or Control Center. The gesture is enabled by default and can be disabled independently.
- **Four-finger gesture:** pinch to enter and spread to exit. The independent switch, game exclusion, and app blacklist are on the **Settings** page.
- **Control Center tile:** in NeXtep's Settings, tap **Add** in the **Control Center entry** row and confirm. Pull down Control Center and tap **NeXtep** to toggle the workspace. If adding it from the app fails, use Control Center's edit screen.
- **External commands:** copy commands from the **Advanced** page into a gesture, shortcut, automation, or terminal tool; see below.
- **Exit button:** tap the exit button in the workspace control area to return to fullscreen.

#### External commands

The **Advanced** page provides copy buttons for entering, exiting, and querying workspace mode. The module must be enabled and the device rebooted; run entry and exit commands with **Root privileges while the phone is unlocked**.

Enter the workspace:

```sh
am broadcast -n io.github.lujinxin.nextep/.trigger.WorkspaceControlBrokerReceiver -a io.github.lujinxin.nextep.action.HOST_SET_REQUEST --ez io.github.lujinxin.nextep.extra.REQUESTED_ACTIVE true
```

Exit the workspace:

```sh
am broadcast -n io.github.lujinxin.nextep/.trigger.WorkspaceControlBrokerReceiver -a io.github.lujinxin.nextep.action.HOST_SET_REQUEST --ez io.github.lujinxin.nextep.extra.REQUESTED_ACTIVE false
```

Query the current state:

```sh
settings get global nextep_workspace_active_v1
```

The state is `1` while the workspace layout is active and `0` when inactive. Lock-screen suspension also publishes an inactive state; query after unlocking when using it in an automation.

### Behavior switches

These switches are on the **Settings** page; appearance and app ordering are described in the feature sections above.

| Setting | Default | Behavior |
|---------|---------|----------|
| Status-bar gesture | On | Enable or disable the top-right horizontal gesture. The Control Center tile remains available. |
| Four-finger gesture | On | Pinch four fingers together to enter and spread them apart to exit. |
| Block gestures in games | On | Pause four-finger gestures when a recognized game is visible in the main window, any slot, or the upper App page. App blacklist exclusions can be configured separately. |
| Swipe slot apps to the background | On | Enable or disable outward swipe dismissal. Dragging a slot to the control area remains available. |
| Minimize the main-window app when switching from the top bar | Off | Move the previous app into an empty slot, or send it to the background if all slots are occupied. |
| Automatically capture floating video | On | Show supported floating video windows on the Video page. Turn this off to capture manually. |
| Navigation-button adaptation | Off | Enable for three-button navigation and disable for gesture navigation. Toggle again after changing the system navigation mode. |
| Block system drag suggestions in the workspace | On | Prevent ColorOS from taking over supported content drags inside the workspace. |
| Return to the source app after sharing | On | Restore the source app in the main window when the share flow ends. |

### Architecture

The diagram shows how the NeXtep app works with LSPosed hooks in SystemUI, the stock launcher, the assistant panel, the app-clone service, and system_server. SystemUI manages the main window, three live slots, and the five control-area pages. The **App** page runs an app task on a separate virtual display. The **Video** page embeds a floating window from the source player. A signature permission protects requests to SystemUI to check or manually restore notification banners.

[Architecture details](https://github.com/lujinxin/NeXtep/blob/main/docs/ARCHITECTURE.md) · [Interactive diagram (download HTML to view)](https://github.com/lujinxin/NeXtep/blob/main/docs/architecture/nextep-architecture.html) · [Diagram source](https://github.com/lujinxin/NeXtep/blob/main/docs/architecture/nextep-architecture.json)

<p align="center">
  <a href="https://github.com/lujinxin/NeXtep/blob/main/assets/nextep-architecture.png">
    <img src="https://raw.githubusercontent.com/lujinxin/NeXtep/main/assets/nextep-architecture.png" alt="NeXtep architecture diagram" width="100%">
  </a>
</p>

### Feedback group

QQ group: **1128561895**

<p align="center">
  <img src="https://raw.githubusercontent.com/lujinxin/NeXtep/main/assets/qq-group-qrcode.jpg" alt="NeXtep QQ feedback group QR code" width="360">
</p>

### Acknowledgements

Special thanks to **Smartisan OS OneStep** for the product concept and interaction inspiration behind this project.

### License and attribution

NeXtep is licensed under the [Apache License 2.0](https://github.com/lujinxin/NeXtep/blob/main/LICENSE). See [THIRD_PARTY_NOTICES.md](https://github.com/lujinxin/NeXtep/blob/main/THIRD_PARTY_NOTICES.md) for third-party attribution and design provenance.

Copyright 2026 lujinxin.

---

## 中文

**NeXtep** 是一个 **LSPosed 模块**，在保留 **ColorOS 16 / 17 原生桌面**的同时，为系统加入**原生侧边工作区**。你可以在**一个主窗口和三个实时小窗**之间切换应用，也可以把应用或横屏游戏移到上方控制区直接操作。

本项目主要适配**一加 PLK110**，此前已在 **Android 16 / ColorOS 16** 上验证，近期功能与兼容性验证基于 **Android 17 / ColorOS 17**。项目依赖 Android 和 ColorOS 的私有行为，因此**其他设备、系统版本和厂商桌面需要经过适配**。

**正式版 2.3.3** · 测试版源码位于 [beta 分支](https://github.com/lujinxin/NeXtep/tree/beta)。

[下载与更新记录](https://github.com/Xposed-Modules-Repo/io.github.lujinxin.nextep/releases) · [哔哩哔哩演示视频](https://www.bilibili.com/video/BV1iKHj6fEtL)

[功能](#功能) · [上方应用](#上方应用) · [横幅通知](#修复横幅通知) · [能耗监测](#能耗监测与运行开销) · [使用要求](#使用要求) · [安装](#安装) · [工作区入口](#打开与关闭工作区) · [外部命令](#外部调用命令) · [行为开关](#行为开关)

### 功能

#### 工作区与布局

- **保留原生桌面**：不将 NeXtep 注册为替代的主屏幕应用，并对桌面快捷菜单、桌面搜索和负一屏进行适配。
- **实验性桌面适配**　支持小米 HyperOS（国内版及国际版桌面）与荣耀 MagicOS。针对部分荣耀机型调整了小窗显示和切回主窗时的尺寸恢复，兼容性因设备和系统版本而异。
- **一个主窗口、三个实时小窗**　移动整个应用任务时，预览画面随窗口缩放。横屏游戏返回竖屏桌面时，图标归位动画和壁纸会按竖屏布局衔接。
- **左右侧布局**　点击布局切换按钮的左侧或右侧，也可直接左右拖动滑块，松手切换小窗侧栏位置。滑块跟随手指移动，退出箭头随布局方向变化。
- **液态玻璃**　工作区操作按钮、应用搜索框、媒体与视频控件、音量滑杆和小窗添加按钮采用液态玻璃效果。
- **竖屏与双向横屏**：控制区和三个小窗保持相对机身的原有布局，主窗口应用随系统方向旋转；控制区内的视频画面可独立跟随屏幕方向，无需移动控制区或重建小窗布局。
- **虚拟按键适配**：可根据系统导航栏边界调整主窗与小窗布局。三键导航时开启，手势导航时关闭；更改系统导航方式后，重新开关一次此选项。
- **任务保留与恢复**：关闭并重新打开工作区时，可恢复仍保留在系统中的符合条件的小窗任务；锁屏时暂停小窗输出，解锁后恢复工作区及原有任务。
- **系统交互适配**：支持与系统原生悬浮窗共存，原生悬浮窗位于工作区面板上方；同时适配输入法焦点、通知栏、控制中心、亮度控件和视频窗口尺寸。

控制区从左到右依次是「任务」「功能」「视频」「应用」「应用音量」五页。从「功能」页向右滑动查看最近任务，向左滑动依次进入其余三页。

#### 任务管理

| 操作 | 使用方法 |
|------|----------|
| 将主窗口应用加入小窗 | 主窗口为普通应用时，点击空小窗的 **＋**。 |
| 从多任务页添加 | 在系统多任务页将目标卡片移到屏幕中间，点击空小窗的 **＋**。多任务页保持打开，可连续添加。已适配 ColorOS 桌面 17.6.3 的居中卡片识别。分屏组合卡片需先退出分屏。 |
| 主窗口与小窗交换 | 点击已有应用的小窗，或长按小窗后拖到主窗口。 |
| 小窗之间移动或交换 | 长按已有应用的小窗，拖到空小窗时移动，拖到已占用小窗时交换；拖动时高亮目标区域。 |
| 在主窗口打开应用 | 点击顶部 App 栏中的应用图标。 |
| 从 App 栏加入小窗 | 长按应用图标，拖到目标小窗后松手。 |
| 横滑移到后台 | 在小窗上直接向屏幕外侧滑动：左侧小窗向左滑，右侧小窗向右滑，无需长按；可在设置中关闭。 |
| 拖动移到后台 | 长按小窗并拖到控制区，看到<strong>“松手移到后台”</strong>后释放；关闭横滑退后台后仍可使用。 |

移到后台会释放小窗位置，同时保留应用任务，当前主窗口保持原样。从桌面再次打开已在小窗中的应用时，会与主窗口交换。

可选的<strong>“顶栏切换时缩小主窗应用到小窗”</strong>功能，会在点击顶部 App 栏切换应用时，将原主窗口应用放入空小窗；没有空位时移入后台。此功能默认关闭。

#### 最近任务

- 从「功能」页向右滑动进入「任务」页。点击任务卡可在主窗口恢复应用，长按可拖入小窗。
- 上滑任务卡可关闭任务，下滑可切换 ColorOS 后台锁定状态。已锁定的应用会显示锁标，清理后台时会保留这些应用。
- 在「任务」页用双指向左滑动，可返回「功能」页。
- 双指向上滑动可清理后台，保留已锁定的任务和工作区内正在使用的应用。

#### 跨窗口拖拽分享

从主窗口把文字、图片或文件拖到已有应用的小窗，松手即可打开接收应用的分享界面。「分享后返回原应用」可在分享流程结束后切回原应用。「工作区内屏蔽系统拖拽推荐」可防止 ColorOS 的推荐栏接管这次拖拽。

#### App 栏与系统分身

- **应用搜索**　点击 App 栏开头的放大镜，搜索框会平滑展开并唤起键盘，应用图标随之移动，名称逐渐显示。输入应用名或包名即可查找，点击关闭按钮收起搜索框。可在「设置 → App 栏」关闭搜索入口。
- **自动排序**：按最近使用情况排列应用快捷方式，默认使用此模式。
- **手动排序**：最多选择 **36 个应用**，支持移除快捷方式，并长按已选项目拖动调整顺序。
- **系统分身应用**：分身应用可出现在 App 栏和手动选择列表中，通过分身标记与原应用区分。在 ColorOS 上直接选择本体或分身时，可减少重复弹出分身选择窗口的情况。

#### 手势与应用排除

- **四指手势**：四指捏合进入工作区，四指张开退出；默认开启，可独立于状态栏手势开关。
- **游戏屏蔽**　默认开启。系统识别的游戏出现在主窗口、小窗或上方「应用」页时，暂停四指手势。
- **应用黑名单**　勾选应用后，只要该应用或其系统分身在主窗口、小窗或上方「应用」页可见，就会暂停四指手势。黑名单默认为空。

这些排除设置仅影响四指手势，其他工作区入口仍可使用。

#### 顶部功能区与工作区监测

在「设置 → 顶部功能区」可独立勾选监测信息、媒体控制条和小游戏，也可拖动把手调整顺序。上下滑动工作区顶部，按保存的顺序切换已启用的页面。媒体控制条显示封面和歌曲信息，并在媒体会话支持时提供上一首、播放 / 暂停和下一首。

勾选监测信息后，在下方「工作区监测」中，可从 42 项指标中选择最多 9 项，也可一键恢复默认。默认显示上下行网速、剩余存储、内存占用率、CPU/GPU 频率与占用率，以及电池温度。还可选 Wi-Fi 协商速率、蜂窝信号、累计流量、屏幕亮度、处理器温度、电池循环次数等，具体读数取决于设备和连接状态。

锁屏时面板保留已有读数，解锁后快速补采网速。

#### 控制区视频

「视频」页可自动接入系统画中画（PiP）和符合条件的应用自带视频悬浮窗，播放仍由来源应用负责。厂商自由小窗和安全/受保护视频不属于通用支持范围。

1. 先在来源应用中播放视频，并开启系统画中画或应用自己的悬浮小窗。
2. 打开工作区。开启「自动捕获视频小窗」时，支持的悬浮小窗会自动接入「视频」页。
3. 在控制区左右滑动，切换<strong>“功能”</strong>页与<strong>“视频”</strong>页。如果小窗仍在外部，可点击功能页的视频快捷按钮，或在视频页点击<strong>“在此显示视频”</strong>。

轻点视频即可显示或隐藏播放按钮和进度条。控件会在短暂停留后自动淡出，淡出期间再次轻点画面可立即调出控件。

| 控件 | 行为 |
|------|------|
| 播放/暂停 | 使用来源应用的媒体会话或可用的原生播放控件，是否可用取决于播放器。 |
| 上一集/下一集 | 来源播放器支持时，可切换上一集、下一集或上一首、下一首。 |
| 播放进度 | 播放器提供时长、播放位置和跳转能力时，可拖动进度条。 |
| 返回 App 内播放 | 返回来源播放器或展开系统画中画。使用支持该操作的哔哩哔哩小窗时，可回到当前视频播放页或直播间。播放器提供返回操作时显示此按钮。 |
| 完整显示/铺满 | 默认等比缩放，在两个方向上居中显示完整画面；手动选择铺满时裁切边缘以覆盖播放区域。 |
| 返回原小窗 | 恢复原来的原生悬浮窗，功能页的返回快捷按钮提供相同操作。 |
| 关闭 | 在可用时，请求来源播放器自身执行关闭操作。 |

- **画面独立转向**：控制区保持原位，视频画面跟随系统当前屏幕方向。手机横拿后，控制区在视线上变成竖向区域，竖屏画面可利用这块区域；横屏画面保持正向，按需在上下留边，并遵守系统旋转锁定。
- **保持接入**：同一个有效的原生窗口在转屏时持续嵌入，不再先返回悬浮窗后重新捕获；转屏也会保留所选的完整显示/铺满模式。
- **磨砂留边**：画面外的空余区域继续使用面板壁纸和磨砂效果。来源播放器自身绘制的黑边仍属于原始画面，不会被自动识别和去除。

锁屏或退出工作区时，会归还原悬浮窗。手动返回的小窗在解锁后保持在外部，直到再次接入。

**哔哩哔哩小窗清晰度增强（可选）**

在 LSPosed 的 NeXtep 作用域中勾选哔哩哔哩（`tv.danmaku.bili`），然后重新启动哔哩哔哩。接入视频页时，NeXtep 会根据视频区大小尝试提高哔哩哔哩自带小窗的渲染分辨率，释放时恢复原尺寸。未勾选或播放器无法调整视频尺寸时，继续使用原有的整窗缩放。此项增强不改变片源画质设置，也不影响系统画中画或其他应用。

#### 上方应用

1. 在主窗口打开应用或横屏游戏，从控制区的「视频」页向左滑动进入「应用」页。
2. 确认页面显示的应用名称，点击「在此显示应用」。应用会移至上方，你可以直接在画面内点击、滑动或使用多点触控。
3. 要切换控制区页面，从画面底部的短横条或画面外的留白处左右滑动。切回「应用」页可继续操作。
4. 点击画面右上角的「…」，选择「返回主窗」或「移入后台」。

上方应用不占用侧栏的三个小窗。锁屏时暂停画面输出，解锁后恢复。退出工作区时，上方应用会移入后台。部分应用或游戏在切换显示区域时可能重新加载。

#### 应用音量

从「应用」页向左滑动进入「应用音量」页。系统媒体总音量滑杆固定在应用滑杆左侧，即使没有应用播放媒体也可调节。播放应用较多时，左右滑动可浏览各应用的音量滑杆。

| 控件 | 行为 |
|------|------|
| 系统总音量 | 上下拖动调节系统媒体音量，点击下方图标静音或恢复。使用手机音量键调整媒体音量时，滑杆同步更新。 |
| 应用音量 | 无编号的滑杆控制整个应用（0%–100%）。应用切到后台或更换播放器后仍沿用此设置。 |
| 编号滑杆 | 同一应用有多路播放器同时播放时，每一路可单独调节。编号滑杆的百分比以应用音量为基准。 |
| 静音/恢复 | 点击滑杆下方的图标，静音整个应用或单路播放器。再次点击恢复该滑杆上次的非零音量。 |
| 应用分身 | 应用本体和系统分身分别显示并独立调节。 |

编号跟随播放器，与窗口位置无关。播放器释放后，对应的单路设置随之清除。如果两个窗口共用一个播放器，只能一起调节。

实际音量仍受系统媒体总音量限制。滑杆显示「—」表示无法调节，百分比旁的星号表示有播放器不支持调节。黄色感叹号表示设置可能未完全生效，轻点感叹号可重试。

#### 修复横幅通知

如果收到消息时有提示音、通知中心也有记录，但屏幕上方没有横幅，可打开「高级 → 运行与诊断 → 横幅通知」查看系统横幅总开关的状态。

- **已关闭**　点击「修复」，再点击「开启」。确认后，NeXtep 会开启所有应用共用的系统横幅开关，并重新读取状态，确认设置已生效。
- **已开启**　可点击「检查」重新读取状态。若某个应用仍不显示横幅，请检查该应用的通知权限、通知类别和系统勿扰模式。
- **无法连接系统界面**　请确认已在 LSPosed 中为 NeXtep 勾选系统界面（SystemUI），然后重启设备。

修复只调整横幅显示，不影响消息送达，也不会修改各应用的通知权限、通知类别和系统勿扰设置。

#### 能耗监测与运行开销

在<strong>“高级 → 运行与诊断 → 能耗监测”</strong>中查看实时读数，并可复制监测报告。

| 读数分组 | 包含信息 |
|----------|----------|
| 整机电池 | 电量、温度及温差、充放电状态、电压、电流、估算净功率、未插电采样的平均放电功率、系统热状态与省电模式。 |
| 小窗运行 | 工作区状态、保留的小窗显示数、小窗帧更新合计、模块任务查询与预览截图，以及 SystemUI 宿主整体 CPU 使用情况。 |

仅在页面可见且手机已解锁时，每 **5 秒**采样一次；离开页面或锁屏后停止。不支持的读数显示为 **—**。

电池读数反映整机情况，充电功率不等于整机功耗；CPU 读数包含共享 SystemUI 进程的全部工作，100% 表示占用一个 CPU 核心。这些读数不能单独计算 NeXtep 的耗电量。

工作区降低空闲时的任务轮询频率，合并待处理刷新，减少重复预览抓取。小窗虚拟显示独立请求 **60Hz**，主屏刷新率仍由系统设置决定；锁屏时暂停小窗输出与任务轮询，解锁后恢复保留的工作区。

#### 外观与文字

控制区和小窗背景使用壁纸，并对 ColorOS 动态壁纸进行适配。磨砂效果不影响应用内容的清晰度。

| 设置项 | 选项与行为 |
|--------|------------|
| 顶部显示内容 | 可选 NeXtep 图标（默认）、时间、日期＋星期、留空或自定义文本。日期和星期之间留两个空格。切换选项即时生效。 |
| 显示秒 | 默认关闭，开关位于时间选项右侧。 |
| 自定义文本 | 选择自定义文本时显示编辑框；切换模式会保留草稿，编辑后点击<strong>“保存文本”</strong>生效。 |
| 循环滚动文字 | 默认关闭；开启后短文本与长文本均循环滚动，关闭时居中显示，超长部分省略；工作区隐藏时暂停滚动。 |
| 字体 | 搜索、预览并选择本机已安装字体，也可使用通用字体；系统默认跟随手机的字体设置。 |
| 字号与粗体 | 字号范围 **10–28 sp**，默认 **16 sp**，支持粗体和输入预览。 |
| 磨砂强度 | 范围 **0–100**，默认 **50**；松开滑块后保存并应用到控制区和小窗背景。 |
| 桌面图标 | 可选择默认、春、夏、秋、冬、暗黑图案，或自动随季节切换；系统暗黑/省电模式下临时使用暗黑图标，更换时保留桌面上的图标位置。 |

#### 设置、语言与更新

- **设置/高级/关于**：通过底部导航切换工作区设置、运行诊断与外部调用命令、项目信息；设置界面跟随系统浅色/深色主题，底部导航提供液态玻璃效果。
- **高级页分组**　「运行与诊断」提供能耗监测和横幅通知修复。「Shell 命令」提供命令使用前提、复制按钮及配置步骤。
- **语言选择**：应用与工作区可跟随系统，或手动选择**简体中文、繁体中文、英语、日语、韩语**。
- **设置快捷入口**：点击工作区控制区的齿轮按钮打开 NeXtep 设置，并保持小窗模式。
- **关于页面**　查看当前版本、检查更新、阅读开源协议与致谢名单。在「开源项目致谢」中可查看各项目的用途和许可证，点击条目即可打开对应的 GitHub 仓库。外部链接优先使用默认浏览器打开。
- **更新下载**：查看可用版本的更新说明，通过浏览器下载 APK，下载后手动安装。

### 使用要求

- **一加 PLK110**：此前已在 **Android 16 / API 36、ColorOS 16** 上验证，近期部分真机验证使用 **Android 17 / API 37、ColorOS 17**。
- APK 最低可安装在 **Android 14 / API 34** 上。Android 14 和 Android 15 的适配仍处于实验阶段。GPU 功耗读数需要 Android 15 或更高版本以及设备支持。
- 使用已适配的系统版本和桌面。主要适配 **ColorOS 16 / 17**，小米 HyperOS 和荣耀 MagicOS 桌面为实验性支持。
- **KernelSU** 或其他兼容的 Root 方案。
- **Zygisk 和 LSPosed**，并支持新版 libxposed API。
- 在 LSPosed 中勾选内置[作用域列表](https://github.com/lujinxin/NeXtep/blob/main/app/src/main/resources/META-INF/xposed/scope.list)中适用于当前设备的系统组件，包括 SystemUI、系统框架、桌面、应用分身服务和负一屏。

本模块会修改 **SystemUI、桌面和 system server 的行为**。**请确保设备具备可用的恢复手段**；如果设备出现无法开机或核心界面不稳定等问题，请停用本模块。

真机验证尚未覆盖所有应用和边界场景，其他设备和 ROM 仍需单独适配，未经测试的环境不作兼容性保证。

### 安装

1. 从 [GitHub Releases](https://github.com/Xposed-Modules-Repo/io.github.lujinxin.nextep/releases) 下载 APK，或按照 [docs/BUILDING.md](https://github.com/lujinxin/NeXtep/blob/main/docs/BUILDING.md) 自行构建。
2. 将 APK 安装到目标设备。
3. 在 LSPosed 中为内置作用域列表中适用于当前设备的系统组件启用 NeXtep。哔哩哔哩是可选作用域。
4. 重启设备。
5. 打开 NeXtep 的<strong>“设置”</strong>页，配置工作区并添加控制中心入口。

### 打开与关闭工作区

启用模块并重启设备后，在解锁状态下，可通过以下入口操作：

- **状态栏手势**：从屏幕右上角的状态栏区域水平向左滑动；向下滑动仍按系统原有方式打开通知栏或控制中心。此手势默认开启，可独立关闭。
- **四指手势**：捏合进入、张开退出；独立开关、游戏屏蔽与应用黑名单均可在<strong>“设置”</strong>页配置。
- **控制中心开关**：在 NeXtep 设置页的<strong>“控制中心入口”</strong>一行点击<strong>“添加”</strong>并确认，随后下拉控制中心，点击 **NeXtep** 开关切换工作区状态。应用内添加失败时，可在控制中心编辑页面手动添加。
- **外部命令**：在<strong>“高级”</strong>页复制命令，配置到手势、快捷操作、自动化或终端工具中，具体见下文。
- **退出按钮**：点击工作区控制区的退出按钮，返回全屏模式。

#### 外部调用命令

<strong>“高级”</strong>页提供进入、退出小窗模式及查询状态的命令和复制按钮。请先启用模块并重启设备；进入和退出命令需在**手机解锁后，以 Root 权限执行**。

进入小窗模式：

```sh
am broadcast -n io.github.lujinxin.nextep/.trigger.WorkspaceControlBrokerReceiver -a io.github.lujinxin.nextep.action.HOST_SET_REQUEST --ez io.github.lujinxin.nextep.extra.REQUESTED_ACTIVE true
```

退出小窗模式：

```sh
am broadcast -n io.github.lujinxin.nextep/.trigger.WorkspaceControlBrokerReceiver -a io.github.lujinxin.nextep.action.HOST_SET_REQUEST --ez io.github.lujinxin.nextep.extra.REQUESTED_ACTIVE false
```

查询当前状态：

```sh
settings get global nextep_workspace_active_v1
```

工作区布局处于开启状态时返回 `1`，未开启时返回 `0`。锁屏挂起期间也会记录为未开启，自动化场景请在解锁后查询。

### 行为开关

以下开关均位于<strong>“设置”</strong>页，外观和 App 排列选项见上方功能说明。

| 设置项 | 默认值 | 行为 |
|--------|--------|------|
| 状态栏触发手势 | 开启 | 控制右上角水平滑动手势；关闭后仍可使用控制中心开关。 |
| 四指手势 | 开启 | 四指捏合进入，四指张开退出。 |
| 游戏中屏蔽手势 | 开启 | 当系统识别的游戏在主窗口、小窗或上方「应用」页可见时，暂停四指手势。应用黑名单可单独配置。 |
| 小窗 App 横滑退到后台 | 开启 | 控制向外侧滑动移入后台；关闭后仍可拖到控制区移入后台。 |
| 顶栏切换时缩小主窗应用到小窗 | 关闭 | 从顶栏切换应用时，将原主窗口应用移入空小窗，没有空位时移入后台。 |
| 自动捕获视频小窗 | 开启 | 自动在视频页显示支持的悬浮视频小窗，关闭后可手动捕获。 |
| 虚拟按键适配 | 关闭 | 三键导航时开启，手势导航时关闭；更改系统导航方式后，重新开关一次。 |
| 工作区内屏蔽系统拖拽推荐 | 开启 | 防止系统推荐栏接管工作区内支持的内容拖拽。 |
| 分享后返回原应用 | 开启 | 分享流程结束后，将原应用换回主窗口。 |

### 项目架构

下图展示 NeXtep 应用与经 LSPosed 接入的 SystemUI、原生桌面、负一屏、应用分身和 system_server 之间的协作。SystemUI 管理主窗口、三个实时小窗及五页控制区。上方「应用」页使用独立的虚拟显示来承载应用任务，「视频」页接入来源应用的悬浮播放窗口。横幅通知的检查和手动修复通过受签名权限保护的请求交给 SystemUI 处理。

[架构说明](https://github.com/lujinxin/NeXtep/blob/main/docs/ARCHITECTURE.md) · [交互式架构图（下载 HTML 后打开）](https://github.com/lujinxin/NeXtep/blob/main/docs/architecture/nextep-architecture.html) · [图源 JSON](https://github.com/lujinxin/NeXtep/blob/main/docs/architecture/nextep-architecture.json)

<p align="center">
  <a href="https://github.com/lujinxin/NeXtep/blob/main/assets/nextep-architecture.png">
    <img src="https://raw.githubusercontent.com/lujinxin/NeXtep/main/assets/nextep-architecture.png" alt="NeXtep 项目架构图" width="100%">
  </a>
</p>

### 反馈交流群

QQ 群：**1128561895**

<p align="center">
  <img src="https://raw.githubusercontent.com/lujinxin/NeXtep/main/assets/qq-group-qrcode.jpg" alt="NeXtep QQ 反馈群二维码" width="360">
</p>

### 致谢

特别感谢锤子科技 **Smartisan OS OneStep**，为本项目提供了产品理念与交互设计灵感。

### 许可证与署名

NeXtep 使用 [Apache License 2.0](https://github.com/lujinxin/NeXtep/blob/main/LICENSE) 授权。第三方署名和设计来源请参阅 [THIRD_PARTY_NOTICES.md](https://github.com/lujinxin/NeXtep/blob/main/THIRD_PARTY_NOTICES.md)。

Copyright 2026 lujinxin.
