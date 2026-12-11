# Nieve 更新日志 / Changelog

## 3.2.1 — 2026-12-11

上一个公开版本：3.1.7（versionCode 317）  
本次版本：3.2.1（versionCode 321）

### 中文

#### 应用市场

- 今日、游戏、应用、更新、搜索五个一级页面统一 Nieve 共享元素转场：应用图标与名称从列表原位平滑过渡到详情页头部，分类、搜索结果、更新列表和相关推荐保持一致。
- 详情页改为吸顶大标题：滚动时标题由约 22sp 连续收缩为 16sp，使用 `graphicsLayer` 做变换，不逐帧修改字号，不触发布局重排。
- 今日页文章增加纵向展开效果：文章页 entry 使用 `scaleY 0.90 → 1.0` 与轻微 `translationY`，只改 transform / opacity，与共享元素并行播放。
- 今日页文章同时记录封面与单应用图标两个共享源；加载态先占住头图与顶部应用栏位置，避免接口返回后才闪出目标。
- 详情页加载骨架保留共享目标，内容返回后先让导航转场结束，再切换正式头部，规避 `SharedTransitionStateMachine.configureActiveMatch` 空指针。
- 应用市场独立 Activity 跟随主 App 的动画总开关；关闭动画时不注册共享元素、不做页面淡入，吸顶标题与一级 Tab 直接落位。
- 应用市场开源仓库入口固定为：设置 → 关于 Nieve → 开源项目 → AppMarket 应用市场。

#### 主壳与界面

- 首页、解析、功能、设置四个 Tab 增加衔接切换动画，页内滚动位置与业务状态保持。
- 全局界面按 Nieve 中性色主题整理：浅色页面 `#F7F7F8`、深色页面 `#171717`，卡片、分隔线和文字层级统一走主题常量。
- 底部液态玻璃浮动导航保留原有结构和跳转逻辑，配色、透明度、圆角跟随当前主题。
- 列表、卡片、按钮、输入框和解析结果气泡统一圆角、间距与字阶；普通卡片不再叠加大面积毛玻璃。
- 低配设备继续使用流畅模式：关闭残留模糊与阴影，保留纯色条目，页面过渡只做位移和淡入淡出。

#### 公告与更新

- 应用启动后自动查询云端公告；存在未读公告时显示公告弹窗。
- 公告页增加“一键已读”，公告读取状态保存在本机，未读数量和启动弹窗同步刷新。
- 更新通道从 123 云盘切换为 139 网盘（中国移动云盘）长期链接。
- 更新弹窗提供 GitHub 更新与 139 网盘更新两个入口；未登录 139 时先提示登录，登录后可在设置中重新检查更新。
- 云端 `update.json` 的版本、下载地址和更新说明已同步到 3.2.1。

#### 修复与构建

- 修复应用市场详情页共享元素在加载态切换时可能触发的 `SharedTransitionStateMachine.configureActiveMatch` 崩溃。
- 修复 release 构建被 WorkManager 重复初始化 lint 阻断的问题：`YunXApp` 使用 `Configuration.Provider` 时移除默认 `WorkManagerInitializer`。
- 正式版使用 release 变体构建，非 debuggable；当前项目没有独立 release keystore，安装包沿用历史版本的 Android Debug 证书签名，保证覆盖升级兼容。

#### 发布说明

- 本次 Release 只上传安装包，不推送 3.2.1 源码提交。
- APK：`Nieve-3.2.1.apk`
- SHA-256：`DC4E7B19B1B4458BEF0A9B38E7C27617799A77E4997EAA22A89F09501B00F6B4`

### English

#### App Market

- Unified Nieve shared-element transitions across Today, Games, Apps, Updates, and Search. App icons and names animate from their list positions to the detail header; category results, search results, update rows, and related apps follow the same path.
- Detail pages now use a collapsing large title: the title scales continuously from roughly 22sp to 16sp with `graphicsLayer`, without changing font size per frame or triggering layout reflow.
- Today articles gain a vertical reveal: the article entry uses `scaleY 0.90 → 1.0` plus a slight `translationY`, implemented with transform/opacity only and played alongside shared elements.
- Today article cards record both the cover and the single-app icon as shared sources. Loading placeholders reserve the header image and top app bar positions so targets do not pop in after the network response.
- Detail loading placeholders keep their shared targets until the navigation transition settles; the content header is swapped in afterwards to avoid the `SharedTransitionStateMachine.configureActiveMatch` null pointer.
- The standalone market Activity follows the main app's global animation switch. With animation disabled, shared elements are not registered, page fades are skipped, and sticky titles/tabs snap into place.
- The App Market repository entry is fixed at Settings → About Nieve → Open Source → AppMarket.

#### Shell and UI

- Added transition animations between the four main tabs: Home, Resolve, Tools, and Settings, while preserving scroll position and feature state.
- Reworked the global palette around Nieve neutral colors: light background `#F7F7F8`, dark background `#171717`, with cards, dividers, and text hierarchy driven by theme constants.
- The liquid-glass floating bottom navigation keeps its structure and routing; color, opacity, and corner radius now follow the active theme.
- Lists, cards, buttons, input fields, and result bubbles share consistent radii, spacing, and type scale; regular cards no longer use large blur layers.
- Low-RAM mode keeps solid rows and short transform/opacity transitions, with residual blur and shadows disabled.

#### Announcements and updates

- The app checks cloud announcements on startup and shows the announcement dialog when unread items exist.
- The announcement page adds “Mark all as read”; read state is stored locally and reflected in the unread count and startup prompt.
- The update channel switched from 123 Cloud Drive to the 139 Cloud Drive (China Mobile Cloud) long-term link.
- The update dialog offers GitHub and 139 Cloud Drive channels. If 139 is not signed in, the app prompts for login and lets the user re-check updates from Settings afterwards.
- Cloud `update.json` now points to version 3.2.1 and the new release asset.

#### Fixes and build

- Fixed a possible `SharedTransitionStateMachine.configureActiveMatch` crash when the market detail loading state changed.
- Fixed the release build lint failure caused by duplicate WorkManager initialization: the default `WorkManagerInitializer` is removed when `YunXApp` provides `Configuration.Provider`.
- The release APK is built as a non-debuggable release variant. The project has no separate release keystore, so the APK uses the same Android Debug certificate as previous public builds to preserve upgrade compatibility.

#### Release notes

- This Release contains the APK only; no 3.2.1 source commits were pushed.
- APK: `Nieve-3.2.1.apk`
- SHA-256: `DC4E7B19B1B4458BEF0A9B38E7C27617799A77E4997EAA22A89F09501B00F6B4`
