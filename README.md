# Lensomi · 镜头实验室

**Turn a real lens ring. Feel focal length, bokeh & film looks.**

![Lensomi 实时演示：机位固定在 5 米外，焦距从 24mm 一步步拉到 120mm](docs/demo.gif)

[![GitHub stars](https://img.shields.io/github/stars/ziqinzhu/lensomi?style=flat-square&color=dcb374)](https://github.com/ziqinzhu/lensomi)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-ziqinzhu.github.io%2Flensomi-dcb374?style=flat-square)](https://ziqinzhu.github.io/lensomi/)
[![Offline Single File](https://img.shields.io/badge/Offline-v1.0.0%20Standalone%20HTML-2ea043?style=flat-square)](https://github.com/ziqinzhu/lensomi/releases/latest)
[![Languages](https://img.shields.io/badge/Languages-8-blue?style=flat-square)](#-8-种语言)
[![License: MIT](https://img.shields.io/badge/Code%20License-MIT-yellow.svg?style=flat-square)](LICENSE)

[在线打开（无需下载 / 免登录）](https://ziqinzhu.github.io/lensomi/) · [下载离线单文件版](https://github.com/ziqinzhu/lensomi/releases/latest) · [English](#english)

*机位固定，只转动焦段——看人物怎样被一步步拉近，看金属镜头环上的刻度怎样跟着转。*

---

## 为什么做 Lensomi

一开始我自己也弄不明白：**焦距、光圈、对焦距离、画幅、色彩风格这些数值，单独调会怎样，搭配起来又会怎样？** 看教程里的公式能背下来，可一拿起相机还是凭感觉猜。

所以做了这个「镜头实验室」：**把一枚带真实金属刻度的镜头摆到你手边，转动镜头环、拨动光圈，画面、景深标尺、视角锥图和直方图当场一起变化。** 希望它能帮到更多热爱摄影的人——**不管你是刚按下第一次快门的新手，还是已经有一定基础、想把光学直觉补齐的爱好者。**

全部画面与色彩模拟都在你自己的浏览器本地实时完成：**不用注册账号、不用上传照片、不用装软件。**

## 去玩之前，先点一下左上角的 Logo

打开网页后，先别急着转镜头——**点一下左上角的 `LENSOMI`（手机端点那个光圈图标）**，你会收到一张小卡片。

里面是我写给摄影同好的一小段心里话，还有一句我很喜欢的话：*“细节见真章，真正的科技温暖人心。”* 如果读完你也有一点共鸣，卡片底下就有 **GitHub Star** 按钮，轻轻一点就是对我最大的支持。

不管网页切到哪一国语言，这张卡片里的每一个字都会跟着变成那种语言。

**[打开 Lensomi，去点左上角的 Logo →](https://ziqinzhu.github.io/lensomi/)**

![关于 Lensomi 卡片实拍](docs/about-zh.jpg)

---

### 界面导览

- **顶部**：品牌标识（**点击可打开「关于 Lensomi」卡片**，手机端点击左上角光圈图标即可）· 当前「照片类型」下拉按钮（**语言选项就在这个弹层的最底部**）· 快门声开关 · 保存照片。

![Lensomi — 镜头实验室](social-card.jpg)

想直接体验几个典型画面？[人像 85mm ƒ/1.4 · Portra 400](https://ziqinzhu.github.io/lensomi/?scene=fixed&mm=85&f=1.4&crop=1&look=portra) · [定脸透视对比 35mm ƒ/2.8](https://ziqinzhu.github.io/lensomi/?scene=face&mm=35&f=2.8&crop=1&look=std) · [星空银河 14mm ƒ/2.8](https://ziqinzhu.github.io/lensomi/?scene=starry&mm=14&f=2.8&crop=1&look=std)

### 8 种语言

支持：**简体中文、繁體中文、English、日本語、한국어、Deutsch、Français、Português**。

- **自动识别**：首次打开会根据浏览器语言自动选择（不在支持列表中的语言默认回退到英语；未指定地区的繁体/简体按常见系统语言标签智能判断）。
- **手动切换**：点击顶部「照片类型 / Scene type」按钮 → 在弹层底部「语言 · Language」区域点选语言。**切换时弹层保持打开、不弹任何提示气泡**，方便连续预览；选择后自动记忆在该浏览器本地，下次打开保持。
- **链接指定语言**：在网址后加 `&lang=en`（可选值：`zh-CN`、`zh-TW`、`en`、`ja`、`ko`、`de`、`fr`、`pt`），别人点开就是你的界面语言。

### 离线、分享与隐私

- **离线可用**：在 [Releases](https://github.com/ziqinzhu/lensomi/releases/latest) 下载 `Lensomi-v1.0.0-standalone.html`（单文件约 8MB，内嵌全部示例素材），下载后双击用支持 WebGL2 的现代浏览器（Chrome / Edge / Firefox / Safari）打开即可离线使用。
- **链接即参数**：调节镜头后网址会自动同步参数，复制链接发给别人就能还原同一组镜头设置；加 `&embed=1` 可隐藏顶栏，方便嵌入博客或课件。
- **完全本地运行**：无账号、无追踪脚本、无后端上传，所有画面渲染与二维码生成都在你的浏览器本地完成；若显卡不支持 WebGL2，会弹出对应语言的说明卡片，不会死白屏。

### 风格化边界与许可

Lensomi 是一款**用于光学原理学习与直觉训练的交互式模拟器**，成像与色彩基于几何光学模型与风格化色彩映射进行**近似模拟**，**不宣称与任何特定镜头、机身或胶片的实拍结果百分百一致**。真实成像受镜头个体差异、镀膜、传感器、光源光谱与后期流程等因素影响；胶片与相机名称仅作色彩风格指代，不构成相关商业产品的色彩科学复刻或商标背书。

- **代码**：[MIT License](LICENSE)（作者 `ZiQhin Funhouse`），可自由使用、修改或 Fork 部署到你自己的 GitHub Pages。
- **素材与第三方库**：内嵌示例摄影作品不随代码 MIT 授权被单独提取或商用；内嵌二维码库 `qrcode-generator`（MIT）许可文本见 [NOTICE.md](NOTICE.md)。

### 如果它刚好帮到了你，欢迎点一颗星 ⭐

做 Lensomi 的起因很简单：我自己刚接触摄影时，也被那些数字绕晕过。如果它帮你搞懂了一点光圈和焦距的搭配、省下了一次盲买器材的钱，或者只是陪你度过了一个安静调色的下午——欢迎来 [GitHub 仓库](https://github.com/ziqinzhu/lensomi) 点一颗 **Star**。

一颗星很轻，但它能让我知道：这个一个人慢慢打磨出来的小工具，真的照亮过别人。也欢迎把它分享给身边正在学摄影的朋友。

---

<a id="english"></a>

## Lensomi · Lens & Film-Look Lab

**Turn a real lens ring. Feel focal length, bokeh & film looks.**

[![GitHub stars](https://img.shields.io/github/stars/ziqinzhu/lensomi?style=flat-square&color=dcb374)](https://github.com/ziqinzhu/lensomi)

[Launch online](https://ziqinzhu.github.io/lensomi/) · [Download offline HTML](https://github.com/ziqinzhu/lensomi/releases/latest) · [中文说明](#lensomi--镜头实验室)

### Why I built it

When I started learning photography, I honestly couldn't tell what focal length, aperture, focus distance, sensor size, and film looks actually did — alone or in combination. Textbooks gave me formulas, but I still guessed in the field. So I built Lensomi: put a tactile lens ring in your hand and see every parameter's effect instantly. It is made for everyone who loves photography, **from the very first shutter click to enthusiasts who want solid optical intuition.**

Everything runs locally in your browser in real time: **no sign-up, no uploads, no installation.**

## Before you touch the dials, click the top-left logo

When you open Lensomi, before you turn the lens ring — **click `LENSOMI` at the top-left** (or the aperture icon on mobile). A small card will greet you.

Inside is a short personal note from me to fellow photography lovers, and a line I truly believe in: *"Thoughtful craft lives in the details, and true technology brings warmth."* If it resonates with you, there's a **Star on GitHub** button right inside the card — one click means the world to an indie maker.

Whichever of the **8 languages** you switch to, every word in this card follows in real time.

**[Open Lensomi & click the top-left logo →](https://ziqinzhu.github.io/lensomi/)**

![About Lensomi card](docs/about-en.jpg)

---

### Interface tour

- **Top bar**: brand mark (**click to open the About Lensomi card**, or tap the aperture icon on mobile) · **Scene type** selector (language switcher sits at the bottom of this popover) · shutter sound toggle · save photo.

![Lensomi interface](social-card.jpg)

Jump straight into a scene: [Portrait 85mm ƒ/1.4 · Portra 400](https://ziqinzhu.github.io/lensomi/?scene=fixed&mm=85&f=1.4&crop=1&look=portra&lang=en) · [Perspective shift 35mm ƒ/2.8](https://ziqinzhu.github.io/lensomi/?scene=face&mm=35&f=2.8&crop=1&look=std&lang=en) · [Starry sky 14mm ƒ/2.8](https://ziqinzhu.github.io/lensomi/?scene=starry&mm=14&f=2.8&crop=1&look=std&lang=en)

### 8 languages, in the exact same clean layout

Simplified Chinese, Traditional Chinese, English, Japanese, Korean, German, French, and Portuguese.

- **Where to find it:** click the **Scene type** button at the top → scroll to **Language · 语言** at the bottom of that popover. Switching languages never closes the popover, never fires toast popups, and never shifts the layout.
- **Automatic detection:** on first visit Lensomi reads your browser language (`navigator.languages`) and falls back to English for unsupported locales.
- **Shareable language links:** append `&lang=en` (or `ja`, `de`, `fr`, `pt`, `ko`, `zh-TW`, `zh-CN`) to any share URL.

### Offline, sharing & privacy

- **Works offline:** download `Lensomi-v1.0.0-standalone.html` from [Releases](https://github.com/ziqinzhu/lensomi/releases/latest) (~8 MB with all sample scenes embedded) and open it in any modern WebGL2 browser.
- **URL sync & embed:** lens settings sync to the address bar automatically — copy the link to share your exact setup, or add `&embed=1` to embed Lensomi in a blog post or tutorial.
- **100% local:** no accounts, no analytics trackers, no uploads. A localized fallback card appears if WebGL2 is unavailable.

### Stylized simulation & license

Lensomi is an interactive simulator for learning optical intuition. Images and colors are **approximations** based on geometric optics and stylized color mappings — it **does not claim pixel-identical or 100% match with any specific lens, camera body, or film stock**. Camera and film names refer to color-style inspiration only and imply no affiliation or endorsement by their trademark owners.

- **Code:** [MIT License](LICENSE) by `ZiQhin Funhouse` — feel free to use, modify, or fork and deploy to your own GitHub Pages.
- **Photos & libraries:** embedded sample photographs are not relicensed under MIT for standalone commercial reuse. Bundled `qrcode-generator` (MIT) license text is included in [NOTICE.md](NOTICE.md).

### If Lensomi helped you, a star means a lot ⭐

I built Lensomi for a simple reason: when I first picked up a camera, those numbers confused me too. If it helped focal length or aperture finally click, saved you from a blind gear purchase, or just gave you a quiet afternoon of playing with light — I'd be genuinely grateful for a **Star** on [GitHub](https://github.com/ziqinzhu/lensomi).

A star takes a second to click, and it's how an indie maker knows the thing they built actually reached someone. Feel free to share it with a friend who is learning photography.
