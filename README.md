# Nieve

Nieve：网盘解析下载、开屏跳过、工具中心、应用市场与 Nieve 中性色界面的 Android 工具。3.3.0 修复公告、消息、漂流瓶等页面的输入法避让，修复音乐搜索结果的 Unicode / 反斜杠转义显示，修复 Android 11 及以下按压高光崩溃与下载目录创建失败回退，优化音乐大全推荐、搜索与播放以及影视大全缓存、详情与播放链路，新增版本更新引导与每年 1 月 1 日限定新年彩蛋；保留圆形液态玻璃浮动底栏和 GitHub / 139 双下载通道。

- 应用名：Nieve
- 开发者：酷安初雪
- 版本：3.3.0（versionCode 330）
- 源码仓库：<https://github.com/yingxingw/Nieve>
- 安装包：[Nieve-3.3.0.apk](https://github.com/yingxingw/Nieve/releases/download/v3.3.0/Nieve-3.3.0.apk)
- 139 网盘（长期下载）：<https://yun.139.com/shareweb/#/w/i/2zwShodnsFo8k>
- 更新说明：[v3.3.0 Release](https://github.com/yingxingw/Nieve/releases/tag/v3.3.0) · [历史日志](CHANGELOG.md)

> 本次 3.3.0 为强制更新，以 Release 安装包发布，源码分支暂不随版本更新；更新内容、APK 校验值和下载通道以本页和 Release 页为准。

Nieve 围绕日常使用和 Android 深度折腾持续迭代，把常用的小工具收进同一个轻量界面，不接入广告 SDK，不做账号系统，也不上传个人数据。

## 下载

- GitHub Releases（推荐，含历史版本）：<https://github.com/yingxingw/Nieve/releases>
- 最新安装包：[Nieve-3.3.0.apk](https://github.com/yingxingw/Nieve/releases/download/v3.3.0/Nieve-3.3.0.apk)
- 139 网盘（长期备用）：<https://yun.139.com/shareweb/#/w/i/2zwShodnsFo8k>
- 更新说明：[v3.3.0 Release](https://github.com/yingxingw/Nieve/releases/tag/v3.3.0) · [历史日志](CHANGELOG.md) · [3.1.3–3.1.7 历史日志](docs/更新日志-3.1.3-3.1.7.md)

## 功能

### 应用市场

- 今日、游戏、应用、更新、搜索五个一级页面
- 应用详情页吸顶大标题：滚动时大标题连续收缩为导航栏小标题
- 列表应用图标/名称与详情页头部共享元素转场
- 今日文章封面与应用图标双共享源，文章页纵向展开
- 应用安装、更新、下载进度、忽略更新与相关推荐
- 应用市场开源仓库：<https://github.com/HSSkyBoy/AppMarket>
- 入口位置：设置 → 关于 Nieve → 开源项目 → AppMarket 应用市场

### 工具中心

- 功能页支持搜索、分类与最近使用，32 个工具分为日常、影音阅读、计算与转换、文本与编码、文件与图片、系统与折腾六组
- 记账本：收支记录、月度汇总、分类备注，数据只存本机
- 习惯打卡：每日打卡、连续天数、本地记录
- 进制 / 单位 / 日期 / 随机 / 理财计算：大整数互转、常用单位换算、工作日推算、密码与抽签、AA 分账与等额本息月供
- 文本工具与文本对比：URL / Unicode / JSON 处理，按行 diff 并高亮增删
- 图片工具、文件校验、颜色工具、设备信息、两步验证
- 修改步数：登录 Zepp / 小米运动账号后调整并同步步数
- 七猫小说：榜单、搜索、在线阅读、整本下载
- 影视大全：影片检索、详情、选集、缓存与播放
- VIP 解析：内置小T（腾讯视频）、小Q（爱奇艺）、小B（哔哩哔哩）、小Y（优酷）桌面站，可缩放、收藏、切换线路
- 音乐大全：错落推荐分区、综合搜索、收藏、试听、下载与自定义音源
- 网页源码抓取：输入网址查看页面源码
- 随机视频：随机刷取短视频内容

### 解析与下载

- 网盘分享链接识别与提取码匹配：夸克 / UC / 迅雷 / 百度 / 139 / 123 / 115 / 光鸭 / 蓝奏云 / 蓝奏云优享版
- 视频 / 图集链接解析：抖音 / 小红书 / 快手 / 微博 / AcFun / 哔哩哔哩 / Pixiv
- 分片并发下载、断点续传、HLS / DASH、图片 / 视频 / 音频在线预览
- 多网盘账号管理、深链接 / 系统分享 / 磁力直链接入
- 启动 / 回到前台自动识别剪贴板链接，弹窗提供「一键解析」，直链与磁力可「直接下载」

### 自动跳过

- 无障碍服务自动点击开屏广告「跳过」按钮
- 云端规则同步、应用白名单、跳过检视、保活引导与本地日志

### 界面与动效

- Nieve 中性色主题：浅色页面 `#F7F7F8`、深色页面 `#171717`，卡片与文字层级走统一主题常量
- 圆形液态玻璃浮动底栏保留，配色、透明度、圆角跟随主题
- 首页、解析、功能、设置四个 Tab 带衔接切换动画
- 应用市场五个页面统一共享元素转场、吸顶标题连续缩放与今日文章纵向展开
- 公告评论、消息回复与漂流瓶输入适配键盘避让；搜索提交后自动收起键盘
- 页面切换、选中、展开收起统一使用位移与淡入淡出，避免夸张缩放和弹跳
- 流畅模式：按低内存设备或手动开关关闭残留模糊与阴影，缩短过渡，保留纯色条目

### 远程能力

- 公告：启动时查询云端公告，存在未读时显示；公告页支持一键已读
- 远程停用与强制更新：由维护者按版本统一控制
- 检查更新：GitHub 更新与 139 网盘双通道；139 未登录时引导登录后可重新检查
- 网络不可用时按正常可用处理，不会因为拉取失败把应用锁死

## 工程结构

| 模块 | 职责 | 许可证 |
|---|---|---|
| `:yunx`（APK 模块） | Nieve 主工程：壳、工具中心、解析下载、账号、下载器、设置 | AGPL-3.0 |
| `:skip` | 自动跳过服务、规则同步、白名单 | GPL-3.0 |
| `:weavekit` | UI 组件、主题、动效 | GPL-3.0 |
| `market/*` | 应用市场数据、业务与 Compose UI | 见模块内许可与上游署名 |

技术栈：AGP 9.4.1（内置 Kotlin）/ Kotlin 2.4.20 / KSP 2.3.12 / Compose BOM 2026.08.00 /
Material3 1.5.0-alpha18 / Miuix 0.9.4 / Hilt 2.60.1 / Room 2.8.5 / WorkManager 2.12。

## 构建

需要 JDK 21 与 Android SDK（platform 37.0 / build-tools 37.0.0）。

```bash
./gradlew :yunx:assembleDebug
# 产物：yunx/build/outputs/apk/debug/yunx-debug.apk
```

正式版 release 构建：

```bash
./gradlew :yunx:assembleRelease
# 产物：yunx/build/outputs/apk/release/yunx-release-unsigned.apk
# 需要再用 apksigner 签名
```

七猫接口的请求签名不写入公开仓库。本地构建时在 `local.properties` 增加：

```properties
qimao.secret=你的本地签名值
qimao.aesKey=你的本地内容解密值
```

Gradle 会将它写入 `BuildConfig.QIMAO_SECRET` / `BuildConfig.QIMAO_AES_KEY`；未配置时七猫相关功能会提示缺少本地配置，其他功能不受影响。

## 更新节奏与一起开发

接下来 Nieve 会放缓更新节奏，从高频迭代改为按需修复与阶段性整理，但不会停止维护。
如果你有 Android / Kotlin / Compose 开发经验，或愿意帮忙做测试、写文档、维护解析规则，
欢迎一起参与优化。可以在酷安联系初雪：<https://www.coolapk.com/u/39153771>。
不要求全职，也不设门槛。

## 开源许可与致谢

- 许可证：GNU AGPL-3.0（见 `LICENSE`）
- 附加约定：见 `EXTRA_TERMS.md`
- 本项目使用或参考的开源组件按各自许可证保留署名：
  - YunX（云析）— AGPL-3.0
  - SKIP — GPL-3.0
  - WeaveMask — GPL-3.0
  - AppMarket — <https://github.com/HSSkyBoy/AppMarket>

各源文件保留原始版权与许可证头；Nieve 的壳层、工具中心、应用市场接入与合并改动注明在
`YunXApp.kt`、`MainActivity.kt`、`MyApp.kt`、`AccessibilityStateUtils.kt` 等文件。

## 免责声明

- 解析 / 下载能力仅用于个人合法内容存档，请遵守目标网盘 / 平台的服务条款。
- 自动跳过依赖 Android 无障碍服务，仅供个人使用。
- VIP 解析使用第三方线路，应用本身不存储、不托管任何视频内容。
- 应用市场中的第三方应用与内容归各自权利人所有，安装前请自行确认来源与风险。
