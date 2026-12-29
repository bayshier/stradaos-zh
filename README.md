> **中文翻译版说明**：本仓库是 [lordnordic-debug/StradaOS](https://github.com/lordnordic-debug/StradaOS)（1.6k+ star，GPL-3.0）的 **README 中文翻译，不含上游任何源代码**。上游 README 原文是**西班牙语**（英文版为 `README.en.md`），本译文以英文版为准，翻译锚定提交 [`d2c41f9`](https://github.com/lordnordic-debug/StradaOS/tree/d2c41f9b1fa7)。素材来自上游 `docs/readme/en/`，版权归原作者。
>
> **三条需要先知道的实情**（译注，非原文）：
> 1. **它不是操作系统**。作者在 FAQ 第一条自己澄清：「OS」是 **Open Source**（开源）的缩写。它是一个 **launcher（桌面）APK**，装上去只换界面，不刷机、不动系统。
> 2. **CarPlay / Android Auto 是「入口按钮」**，协议本身靠你车机自带的功能或第三方 [Open Headunit](https://github.com/andreknieriem/headunit-revived)。StradaOS 自己不做协议。
> 3. **网传「豆包能帮忙部署、生成 APK」与项目无关**。上游在 GitHub Releases 和 Google Play 都提供现成 APK，无需任何人生成。

<div align="center">
<a href="https://stradaos.org/en/"><img src="docs/readme/en/banner.jpg" alt="StradaOS：让你的车机 Android 屏焕然一新" width="100%"></a>
<br><br>
<a href="https://play.google.com/store/apps/details?id=com.stradaos.launcher"><img src="docs/readme/google-play-en.svg" height="60" alt="前往 Google Play 下载"></a>&nbsp;&nbsp;
<a href="https://github.com/lordnordic-debug/StradaOS/releases/latest"><img src="docs/readme/en/apk.png" height="60" alt="从 GitHub 下载 APK"></a>
<br><br>
<a href="https://github.com/lordnordic-debug/StradaOS/releases"><img src="https://img.shields.io/github/v/release/lordnordic-debug/StradaOS?color=FE3211&labelColor=16181d&label=版本" alt=""></a>
<a href="https://github.com/lordnordic-debug/StradaOS/releases"><img src="https://img.shields.io/github/downloads/lordnordic-debug/StradaOS/total?color=FE3211&labelColor=16181d&label=下载量" alt=""></a>
<a href="https://github.com/lordnordic-debug/StradaOS/stargazers"><img src="https://img.shields.io/github/stars/lordnordic-debug/StradaOS?color=FE3211&labelColor=16181d&label=星标" alt=""></a>
<img src="https://img.shields.io/badge/Android-4.1%2B-FE3211?labelColor=16181d&logo=android&logoColor=white" alt="Android 4.1+">
<a href="LICENSE"><img src="https://img.shields.io/github/license/lordnordic-debug/StradaOS?color=FE3211&labelColor=16181d&label=许可证" alt=""></a>
<br><br>
<a href="https://github.com/lordnordic-debug/StradaOS/blob/d2c41f9b1fa7/README.md">Español</a> · <a href="https://github.com/lordnordic-debug/StradaOS/blob/d2c41f9b1fa7/README.en.md">English</a> · <b>中文</b> &nbsp;|&nbsp; <b><a href="https://stradaos.org/en/">stradaos.org</a></b>
</div>

**StradaOS** 是一款**免费、无广告、开源**的车机 Android 桌面（launcher）。它像普通 app 一样安装，**无需刷机、不碰系统**：不喜欢就卸载，一切恢复原样。它诞生于一个具体问题——救活那些标着 *「Android 6」* 但实际跑着 Android 4 的车机，同时也支持现代车机。

<table>
<tr><td width="50%" align="center"><img src="docs/readme/antes.webp" alt="原厂菜单"><br><sub><b>之前：</b>原厂菜单</sub></td><td width="50%" align="center"><img src="docs/readme/en/despues.webp" alt="使用 Arco 主题的 StradaOS"><br><sub><b>之后：</b>使用 Arco（免费主题）的 StradaOS</sub></td></tr>
</table>

> [!WARNING]
> **StradaOS 是免费的，不出售。** 唯一官方来源是 [Google Play](https://play.google.com/store/apps/details?id=com.stradaos.launcher)、本仓库与 [stradaos.org](https://stradaos.org/en/)。**`stradaos.com` 不是我们的**——尽管它自称官方，还在卖所谓的「StradaOS Pro」。如果有人向你收了 StradaOS 的钱，那不是我们做的：[请告诉我们](https://github.com/lordnordic-debug/StradaOS/issues)。

**目录：** [功能](#-功能) · [主题](#-主题) · [StradaOS Link](#-stradaos-link把手机投到车机屏) · [安装](#-安装) · [兼容性](#-兼容性) · [常见问题](#-常见问题) · [支持项目](#-支持项目)

## ✨ 功能

<table>
<tr><td width="50%"><img src="docs/readme/en/navegacion.webp" alt="StradaOS 中的引导导航"><br><sub>图为 Cristal 主题。导航在所有主题中都可用。</sub></td><td width="50%"><h3>🧭 地图与导航，断网也能用</h3>免费下载你所在国家的地图（OpenStreetMap），没有网络也能使用。引导导航是可选功能：语音播报、备选路线、3D 视野、走错路自动重新规划。显示道路限速，地图包含的话还会提示测速摄像头、收费站与减速带。</td></tr>
<tr><td width="50%"><h3>🔧 发动机数据实时显示</h3>接一个 ELM327 OBD-II 扫描器（蓝牙、Wi-Fi 或 USB），即可查看温度、电瓶电压、转速与油耗，支持语音告警与故障码解释。任意主题下都能把最多 4 项读数固定到顶栏。</td><td width="50%"><img src="docs/readme/en/obd.webp" alt="OBD-II 扫描器面板"></td></tr>
</table>

<table>
<tr><td width="30%">🎵 <b>你的音乐</b></td><td>标题、艺术家、专辑封面与大型控制按钮，通吃当前正在播放的内容：蓝牙、Android Auto 或车机上的音乐 app。</td></tr>
<tr><td width="30%">📲 <b>Android Auto 与 CarPlay</b></td><td>一键直达，用你车机自带的 app，或第三方 <a href="https://github.com/andreknieriem/headunit-revived">Open Headunit</a>。</td></tr>
<tr><td width="30%">🧩 <b>自定义快捷入口</b></td><td>每个按钮都能打开你指定的 app 或功能。也支持直接跳转原厂 app 的单个界面（收音机、均衡器）以及其它 app 的快捷方式。</td></tr>
<tr><td width="30%">🛠️ <b>保养提醒</b></td><td>机油、滤芯、保险，以及你自建的提醒项，最近的排在最前。</td></tr>
<tr><td width="30%">⏱️ <b>速度表与天气</b></td><td>基于 GPS，支持 km/h 或 mph，可开启超速提醒。</td></tr>
<tr><td width="30%">🌗 <b>浅色 / 深色</b></td><td>手动切换、按时段、按日出日落，或跟随系统。</td></tr>
<tr><td width="30%">📐 <b>横屏与竖屏</b></td><td>标准、紧凑或侧边栏布局，播放器可放左侧或右侧。</td></tr>
<tr><td width="30%">💾 <b>备份</b></td><td>把设置导出为文件，存在车机上或 U 盘里。不上云。</td></tr>
<tr><td width="30%">🌍 <b>14 种语言</b></td><td>西班牙语、英语、葡萄牙语、法语、意大利语、德语、马来语、阿拉伯语、土耳其语、中文、匈牙利语、波兰语、俄语、日语。</td></tr>
</table>

👉 各版本更新内容见 [Releases](https://github.com/lordnordic-debug/StradaOS/releases)。

## 🎨 主题

每个主题都有浅色与深色两版。付费主题是可选的：它们帮助 StradaOS 持续运转，**没有任何基础功能依赖付费主题**。

<table>
<tr><td width="50%" align="center"><img src="docs/readme/en/tema-clasico.webp" alt="Clásico"><br><b>Clásico（经典）</b> · 免费<br><sub>最初的那套：三栏布局、10 种配色</sub></td><td width="50%" align="center"><img src="docs/readme/en/tema-aurora.webp" alt="Aurora"><br><b>Aurora（极光）</b> · 免费<br><sub>弥散色块与大号时钟</sub></td></tr>
<tr><td width="50%" align="center"><img src="docs/readme/en/tema-cobalto.webp" alt="Cobalto"><br><b>Cobalto（钴蓝）</b> · 免费<br><sub>午夜蓝三栏</sub></td><td width="50%" align="center"><img src="docs/readme/en/tema-arco.webp" alt="Arco"><br><b>Arco（弓）</b> · 免费<br><sub>弧形速度表，带光轨拖尾</sub></td></tr>
<tr><td width="50%" align="center"><img src="docs/readme/en/tema-faro.webp" alt="Faro"><br><b>Faro（车灯）</b> · 付费<br><sub>俯视你的车，大灯亮着</sub></td><td width="50%" align="center"><img src="docs/readme/en/tema-carbono.webp" alt="Carbono"><br><b>Carbono（碳纤）</b> · 付费<br><sub>大图展示你的车，卡片简洁</sub></td></tr>
<tr><td width="50%" align="center"><img src="docs/readme/en/tema-cards.webp" alt="Premium Cards"><br><b>Premium Cards（卡片）</b> · 付费<br><sub>克制的卡片，播放器可自动隐藏</sub></td><td width="50%" align="center"><img src="docs/readme/en/tema-cockpit.webp" alt="Sport Cockpit"><br><b>Sport Cockpit（运动座舱）</b> · 付费<br><sub>运动仪表盘，配圆形地图</sub></td></tr>
<tr><td width="50%" align="center"><img src="docs/readme/en/tema-mirage.webp" alt="Mirage Glass"><br><b>Mirage Glass（幻影玻璃）</b> · 付费<br><sub>玻璃拟态卡片，手机面板放侧边</sub></td><td width="50%" align="center"><img src="docs/readme/en/tema-cristal.webp" alt="Cristal"><br><b>Cristal（水晶）</b> · 付费<br><sub>玻璃面板之下的全屏地图</sub></td></tr>
<tr><td colspan="2" align="center"><img src="docs/readme/en/tema-halo.webp" alt="Halo" width="50%"><br><b>Halo（光环）</b> · 付费<br><sub>居中速度表，两张卡片分别放地图、视频或 app</sub></td></tr>
</table>

**如何解锁付费主题：** 在 **Google Play** 版里，app 内逐个购买。**GitHub 版**则通过 [Ko-fi](https://ko-fi.com/stradaos) 捐赠或在 [GitHub Sponsors](https://github.com/sponsors/lordnordic-debug) 单次赞助：1 个主题 5 美元，2 个 8 美元。

## 📱 StradaOS Link：把手机投到车机屏

<img src="docs/play/link/feature-en.png" alt="StradaOS Link：手机把屏幕投到车机屏" width="100%">

把 Android 手机的屏幕投到车机上——**走 Wi-Fi、不用线、不经过互联网**。在大屏上看地图或听音乐，一个按钮就能旋转手机画面，想的话还能直接触摸车机屏来操作手机。

1. 车机上装 **StradaOS**，手机上装 **StradaOS Link**（需要 Android 5 或更高）。
2. 让车机连上手机开的热点。
3. 在 StradaOS Link 里滑动 **开始**，选择你的车机。

<a href="https://play.google.com/store/apps/details?id=com.stradaos.link"><img src="docs/readme/google-play-en.svg" height="60" alt="从 Google Play 获取 StradaOS Link"></a>&nbsp;&nbsp;
<a href="https://github.com/lordnordic-debug/StradaOS/releases/latest/download/StradaOS-Link.apk"><img src="docs/readme/en/apk.png" height="60" alt="下载 StradaOS Link APK"></a>

免费、无广告；**其代码是闭源的**（见上游 [`link/`](https://github.com/lordnordic-debug/StradaOS/tree/d2c41f9b1fa7/link/)）。开车时请只用于地图、音乐与通话。

<sub>图中使用的是付费主题 Mirage Glass。手机面板在免费主题下同样可用。</sub>

## 📥 安装

| | Google Play | GitHub APK |
|---|---|---|
| **适用对象** | 系统为 Android 6 或更高、且带 Play 商店的车机 | 任何车机，最低 Android 4.1 |
| **更新方式** | 由 Google Play 自动安装 | StradaOS 会提示你，附二维码 |
| **下载** | [在 Google Play 中打开](https://play.google.com/store/apps/details?id=com.stradaos.launcher) | [最新版本](https://github.com/lordnordic-debug/StradaOS/releases/latest) |

**使用 APK 安装：**
1. 下载 **`StradaOS-x.y.z.apk`** 并拷到车机上（如果用 U 盘，先复制到内部存储）。
2. 打开 **设置 → 安全 → 未知来源**，然后安装。
3. 按 **Home 键**，选择 **StradaOS → 始终**。之后会有引导向导帮你完成剩余设置。

**已经在用 GitHub 版？** 可以无损迁到 Google Play，主题和设置都不丢：**不要卸载**，等 Play 上的版本号高于你当前版本后，点 **更新**。分步说明见 [stradaos.org](https://stradaos.org/en/preguntas.html)。

**车机本身没有 Android Auto 的：** 安装 [Open Headunit](https://github.com/andreknieriem/headunit-revived/releases)，用 USB 连上手机，然后点 **Android Auto**。

## 📋 兼容性

| 最低要求 | 已实测 |
|---|---|
| Android 4.1（API 16），横屏或竖屏。体积小于 4 MB。 | Autochips AC8227 车机（Android 4.2）、Android 10 与 12 的平板、一台 Android 17 手机。每个版本还会在 Android 4.1、4.2、6 与 14 上额外回归测试。 |

跑不了 Android 的 MP5 车机用不了。在别的车机上试过？去 [issue](https://github.com/lordnordic-debug/StradaOS/issues) 告诉我们。

## ❓ 常见问题

<details><summary><b>它叫 StradaOS，可它又不是操作系统？</b></summary>
“OS” 指的是 <b>Open Source</b>（开源）。StradaOS 是一个 launcher（桌面）：它不替代 Android，也不碰系统，只改变你在车机屏上看到的东西。而 “Strada” 在意大利语里是「道路」的意思。一个为道路而生的免费桌面。
</details>

<details><summary><b>开机后显示的是原厂菜单，不是 StradaOS</b></summary>
把 StradaOS 设为默认桌面：<b>设置 → 系统 → 主屏幕（桌面）</b>。如果你的车机每次开机都固执地回到自己的菜单，就在那里打开 <b>「开机时启动 StradaOS」</b>。
</details>

<details><summary><b>为什么蓝牙播放时没有专辑封面？</b></summary>
手机与车机之间的蓝牙只传标题、艺术家和时间，不传图片。用 Android Auto，或用车机上安装的音乐 app 播放时，封面是正常的。也可以打开 <b>设置 → 音乐</b> 里的在线封面搜索。
</details>

<details><summary><b>地图加载不出来，或定位不显示</b></summary>
实时地图需要联网；离线地图不需要。如果提示没有 GPS 信号，检查车机的 GPS 天线是否接好。长按地图可以查看诊断信息。
</details>

<details><summary><b>怎么彻底不用 StradaOS？</b></summary>
在 <b>设置 → 系统</b> 里可以切回原厂菜单，或直接卸载。如果屏幕变黑了，重启车机即可（按 <b>RES</b> 孔，或把车熄火再启动）。
</details>

## 🔒 隐私

本 app 没有账号、没有广告、没有埋点统计。你的位置信息只用于你自己看得见的功能，例如地图、天气与路线。详情见上游 [PRIVACY.md](https://github.com/lordnordic-debug/StradaOS/blob/d2c41f9b1fa7/PRIVACY.md)。

## ☕ 支持项目

StradaOS 现在是免费的，将来也会一直免费。如果它帮到了你，可以：
- 给这个仓库点个 ⭐，或到 [Google Play](https://play.google.com/store/apps/details?id=com.stradaos.launcher) 分享你的使用体验；
- 在 **[Ko-fi](https://ko-fi.com/stradaos)**（支持银行卡或 PayPal，无需注册）或 **[GitHub Sponsors](https://github.com/sponsors/lordnordic-debug)** 上支持作者；
- 报 bug、提想法或参与翻译：看 [CONTRIBUTING.md](https://github.com/lordnordic-debug/StradaOS/blob/d2c41f9b1fa7/CONTRIBUTING.md)。

### 👥 贡献者

StradaOS 由 [lordnordic-debug](https://github.com/lordnordic-debug) 创建与维护，并有以下贡献者参与：

<table>
<tr><td align="center" width="25%"><a href="https://github.com/linorks-maker"><b>linorks-maker</b></a><br><sub>地图、3D 导航与图标</sub></td><td align="center" width="25%"><a href="https://github.com/Jaacern"><b>Jaacern</b></a><br><sub>OBD-II 扫描器与视频</sub></td><td align="center" width="25%"><a href="https://github.com/nothanks91"><b>nothanks91</b></a><br><sub>引导导航</sub></td><td align="center" width="25%"><a href="https://github.com/mryusufcan"><b>mryusufcan</b></a><br><sub>土耳其语</sub></td></tr>
<tr><td align="center" width="25%"><a href="https://github.com/imccyu"><b>imccyu</b></a><br><sub>土耳其语与语言校对</sub></td><td align="center" width="25%"><a href="https://github.com/iznDev"><b>iznDev</b></a><br><sub>在线专辑封面</sub></td><td align="center" width="25%"><a href="https://github.com/darlo-Pl"><b>darlo-Pl</b></a><br><sub>波兰语</sub></td><td align="center" width="25%"><a href="https://github.com/9M2PJU"><b>9M2PJU</b></a><br><sub>马来语</sub></td></tr>
<tr><td align="center" width="25%"><a href="https://github.com/MartinDean07"><b>MartinDean07</b></a><br><sub>阿拉伯语</sub></td><td align="center" width="25%"><a href="https://github.com/gugezhushou789-dotcom"><b>gugezhushou789-dotcom</b></a><br><sub>中文</sub></td><td align="center" width="25%"><a href="https://github.com/solovey1"><b>solovey1</b></a><br><sub>俄语</sub></td><td align="center" width="25%"><a href="https://github.com/jadjer"><b>jadjer</b></a><br><sub>俄语</sub></td></tr>
<tr><td align="center" width="25%"><a href="https://github.com/vickoc911"><b>vickoc911</b></a><br><sub>地图稳定性</sub></td><td align="center" width="25%"><a href="https://github.com/small2cats"><b>small2cats</b></a><br><sub>地图标注</sub></td><td align="center" width="25%"><a href="https://github.com/wsx79"><b>wsx79</b></a><br><sub>全屏与速度表</sub></td><td align="center" width="25%"><a href="https://github.com/marcellomazzini"><b>marcellomazzini</b></a><br><sub>Arco 主题草案</sub></td></tr>
<tr><td align="center" width="25%"><a href="https://github.com/4km0k"><b>4km0k</b></a><br><sub>日语</sub></td><td align="center" width="25%"><a href="https://github.com/nisrulz"><b>nisrulz</b></a><br><sub>离线天气与自动化</sub></td><td align="center" width="25%"><a href="https://github.com/rhaulh"><b>rhaulh</b></a><br><sub>高温下的 OBD 告警</sub></td><td align="center" width="25%"><a href="https://github.com/jaheaga"><b>jaheaga</b></a><br><sub>TW / Topway 车机支持</sub></td></tr>
</table>

同样感谢每一位报 bug、并在自己车上实测每个版本的人。

## 📄 许可证与致谢

[GNU GPL v3.0](LICENSE)。地图 © [OpenStreetMap 贡献者](https://www.openstreetmap.org/copyright)、OpenTopoMap 与 Esri；离线地图阅读器改编自 [mapsforge](https://github.com/mapsforge/mapsforge)（LGPL-3.0），地图数据来自 [download.mapsforge.org](https://download.mapsforge.org/)。天气：[Open-Meteo](https://open-meteo.com)。Android Auto 通过 [Open Headunit](https://github.com/andreknieriem/headunit-revived)（GPL-3.0）。二维码：[Project Nayuki](https://github.com/nayuki/QR-Code-generator)（MIT）。图标：[Material Symbols](https://fonts.google.com/icons)（Apache 2.0）。

StradaOS 是独立项目，与 Google、Apple 及任何汽车厂商均无隶属关系。*Android Auto* 与 *Google Play* 是 Google LLC 的商标，*CarPlay* 是 Apple Inc. 的商标。**请勿在驾驶时操作。**

<br>
<a href="https://stradaos.org/en/"><img src="docs/readme/en/cierre.jpg" alt="StradaOS：一个为道路而生的免费桌面" width="100%"></a>
