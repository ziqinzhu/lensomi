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

## 为什么做 Lensomi（中文说明）

一开始我自己也弄不明白：**焦距、光圈、对焦距离、画幅、色彩风格这些数值，单独调会怎样，搭配起来又会怎样？** 看教程里的公式能背下来，可一拿起相机还是凭感觉猜。

所以做了这个「镜头实验室」：**把一枚带真实金属刻度的镜头摆到你手边，转动镜头环、拨动光圈，画面、景深标尺、视角锥图和直方图当场一起变化。** 希望它能帮到更多热爱摄影的人——**不管你是刚按下第一次快门的新手，还是已经有一定基础、想把光学直觉补齐的爱好者。**

全部画面与色彩模拟都在你自己的浏览器本地实时完成：**不用注册账号、不用上传照片、不用装软件。**

### 一键直达几个典型画面

- [人像 · 定距 85mm ƒ/1.4 · Portra 400 暖肤色（机位不动，看人物拉近）](https://ziqinzhu.github.io/lensomi/?scene=fixed&mm=85&f=1.4&crop=1&look=portra)
- [人像 · 定脸 35mm ƒ/2.8（机位随焦段移动，看脸部透视形变）](https://ziqinzhu.github.io/lensomi/?scene=face&mm=35&f=2.8&crop=1&look=std)
- [星空 · 银河广角 14mm ƒ/2.8](https://ziqinzhu.github.io/lensomi/?scene=starry&mm=14&f=2.8&crop=1&look=std)

---

### 从刚入门到有基础：一条路径玩明白

| 阶段 | 你是谁 | 建议这样玩 | 你会看懂什么 |
| --- | --- | --- | --- |
| **L0 · 3 分钟直觉** | 完全零基础 / 路过好奇 | 打开首页，用手指或鼠标左右拖动画面下方粗的那条**焦距环**（14–300mm），看人物怎样一步步被“拉近”。 | 机位不动时，焦距只改变视角宽窄；看到的“拉近”是视角收窄，透视本身没变。 |
| **L1 · 新手 15 分钟** | 刚买相机 / 手机专业模式入门 | ① 在「人像」里切换 **定距**（机位固定在 5m）与 **定脸**（脸在画面里一样大、机位随焦段前后移动），分别拨动焦距环，对比 24mm 与 85mm 下脸部形变。② 拖动带 `ƒ/1.4 – ƒ/16` 的**光圈环**，看右上角「景深」数值与右侧**景深标尺图**。 | **“透视由机位（拍摄距离）决定，不是焦距本身决定”** 这个最难懂的点；大光圈（ƒ/1.4）为什么背景化开、小光圈（ƒ/11）为什么前后都清楚。 |
| **L2 · 进阶有基础** | 拍过一段时间，想搞懂等效焦距与超焦距 | 切换右侧 **1英寸 / M43 / 半画幅 / 全画幅 / 4433 中画幅** 传感器画幅，观察「等效焦距、视角、超焦距、清晰范围」联动；点画面右上角 `|◀▶|` **对比按钮**锁定上一张做分割对比。 | 同一支镜头在不同画幅机身上的视角差异；等效光圈与景深换算；超焦距对焦的实际意义。 |
| **L3 · 色彩与分享** | 想建立色彩审美、做学习笔记 | 底部 15 款相机 / 胶片色彩（徕卡 M9、富士 X100V、理光 GR、哈苏、Portra 400、Tri-X 400 等）切换感受；点右上角 **保存**，在弹窗里勾选「附参数二维码」，导出一张带参数白边和二维码的拍立得相纸。 | 不同色彩科学的取向差异；把调好的一组参数通过二维码或网址发给朋友，对方扫码/点开就能 1:1 还原你的镜头设置。 |

---

### 界面导览（保持了原版克制布局）

- **顶部**：品牌标识（**点击可打开「关于 Lensomi」卡片**，手机端点击左上角光圈图标即可）· 当前「照片类型」下拉按钮（**语言选项就在这个弹层的最底部**）· 快门声开关 · 保存照片。

![Lensomi — 镜头实验室](social-card.jpg)
- **画面右上浮动小图标**：锁定/解锁对比、播放演示、网格参考线等快捷工具。
- **右侧参数区**：焦距、光圈、对焦距离、景深、视角锥图、直方图、详细光学参数（等效焦距、视角、清晰范围、超焦距、背景弥散圆、曝光参考），以及 5 档传感器画幅切换。
- **底部镜头组件**：金属滚花**焦距环** + 刻字**光圈环** + 画幅切换卡，支持鼠标拖拽、触控滑动与点击刻度。
- **底部色彩条**：15 款胶片 / 相机色彩预设横向排列，带分类筛选（全部 / 纪实 / 人像 / 风光 / 胶片 / 黑白）。

### 8 种语言

支持：**简体中文、繁體中文、English、日本語、한국어、Deutsch、Français、Português**。

- **自动识别**：首次打开会根据浏览器语言自动选择（不在支持列表中的语言默认回退到英语；未指定地区的繁体/简体按常见系统语言标签智能判断）。
- **手动切换**：点击顶部「照片类型 / Scene type」按钮 → 在弹层底部「语言 · Language」区域点选语言。**切换时弹层保持打开、不弹任何提示气泡**，方便连续预览；选择后自动记忆在该浏览器本地，下次打开保持。
- **链接指定语言**：在网址后加 `&lang=en`（可选值：`zh-CN`、`zh-TW`、`en`、`ja`、`ko`、`de`、`fr`、`pt`），别人点开就是你的界面语言。

### 网址参数与嵌入（进阶玩家 / 教程作者向）

你在页面上调节镜头后，地址栏会通过 `history.replaceState` **自动、无刷新地同步当前参数**（停止操作约 0.65 秒后写入，不打断拖动）。直接复制浏览器地址发给别人，对方打开就是完全相同的镜头状态。

支持的参数：

| 参数 | 含义 | 示例 |
| --- | --- | --- |
| `mm` | 焦距（14–300） | `mm=85` |
| `f` | 光圈值 | `f=1.4`、`f=5.6` |
| `crop` | 画幅裁切系数（1=全画幅，1.5=半画幅，2=M43，2.7=1英寸，0.79=4433） | `crop=1` |
| `look` | 色彩风格 ID（如 `std`、`portra` 等，可直接在页面底部点选后看地址栏） | `look=portra` |
| `scene` | 场景类型：`fixed`（人像·定距）、`face`（人像·定脸）、`starry`（星空·银河）、`mountain`（自然风光·雪山）、`city`（城市·江畔） | `scene=fixed` |
| `lang` | 界面语言（可选，不加则按对方浏览器/记忆语言显示） | `lang=en` |
| `embed` | 设为 `1` 时隐藏顶部栏，仅保留取景与镜头操控核心区域，适合嵌入博客/课程页 | `embed=1` |

**博客 / 课件 iframe 嵌入示例：**

```html
<iframe
  src="https://ziqinzhu.github.io/lensomi/?scene=fixed&mm=85&f=1.4&crop=1&look=portra&lang=zh-CN&embed=1"
  width="100%"
  height="680"
  style="border:0;border-radius:12px;background:#0b0c0d"
  loading="lazy"
  title="Lensomi 镜头实验室">
</iframe>
```

### 离线单文件与隐私

- **离线版**：在 [Releases](https://github.com/ziqinzhu/lensomi/releases/latest) 下载 `Lensomi-v1.0.0-standalone.html`（约 8MB）。下载后双击用现代浏览器打开即可使用，无需联网、无需本地服务器。
- **为什么单文件约 8MB？** 为了离线可用且打开即用，所有示例场景原图素材（base64 纹理）都内嵌在这一个 HTML 文件里；运行时只做本地 WebGL2 着色器渲染，不持续消耗网络流量，也不会因为文件大小而让交互变卡。
- **显卡兼容性兜底**：需要支持 WebGL2 的现代浏览器（新版 Chrome / Edge / Firefox / Safari）。若浏览器不支持 WebGL2 或显存被系统临时回收，页面会弹出对应语言的说明卡片和一键重载按钮，不会死白屏。
- **隐私**：没有账号系统、没有统计追踪脚本、没有后端服务器。所有图像渲染与二维码生成均在本地完成；导出的二维码里只编码公开网页参数链接（焦段/光圈等数值），绝不包含你的照片文件。

### 关于 Lensomi 卡片：点一下左上角，和你聊聊心里话

点击左上角的 `LENSOMI` 品牌标识（手机端点击左上角的光圈图标），会弹出一张安静的小卡片——**「关于 Lensomi」**：

- **一段真实的话**：里面写着作者做这个小工具的起因——刚学摄影时，也曾被光圈、焦距、画幅那些数字绕晕；后来才明白，参数不该是门槛，而是帮你看懂光的语言。卡片上印着一句作者很喜欢的话：*“细节见真章，真正的科技温暖人心。”*
- **两个不打扰的按钮**：**去 GitHub 点个 Star**、**下载离线单文件版**——都在新标签页打开，不会打断你正在调的参数和画面。按 `Esc` 或点击空白处关闭后，焦点会自动回到刚才的位置，接着拍就行。
- **8 种语言，一字不落**：标题、故事、按钮、页脚，连鼠标悬停提示和屏幕阅读器标签，都会跟随当前语言实时切换——哪怕卡片开着切语言，每一个字也会当场变成你选择的语言。

![关于 Lensomi 卡片实拍](docs/about-zh.jpg)

### 风格化边界声明（重要）

Lensomi 是一款**用于光学原理学习与直觉训练的交互式模拟器**：

- 镜头视角、透视关系、景深虚化、画幅换算、暗角以及胶片/机身色彩倾向，均基于几何光学模型与风格化色彩映射进行**近似模拟**，目的是直观呈现“参数变化的方向与相对关系”。
- **本项目不宣称与任何特定镜头、机身或胶片的实拍结果百分百一致。** 真实成像还会受到镜头个体差异、镜片镀膜与光学结构、传感器响应、光源光谱、白平衡以及后期流程等多种因素影响。
- 胶片与相机名称仅用于描述色彩风格参考，不构成对应商业产品的色彩科学复刻承诺。选购器材请以实物试拍与专业评测为准。

### 仓库结构与自行部署

```text
lensomi/
├── index.html        # 完整应用（单文件，内嵌全部素材与二维码库）
├── social-card.jpg   # 社交分享预览图（1200×630）
├── docs/             # README 演示动图与预览截图
├── .nojekyll         # 告诉 GitHub Pages 跳过 Jekyll 构建，原样分发静态文件
├── LICENSE           # 代码 MIT 许可证（标准原文）
├── NOTICE.md         # 示例照片素材边界、商标声明与第三方二维码库 MIT 许可
└── README.md
```

想部署到你自己的 GitHub Pages（免费）：

1. Fork 本仓库（或新建一个公开仓库上传这些文件）。
2. 把 `index.html` 里的 `https://ziqinzhu.github.io/lensomi/` 替换为你自己的 Pages 地址（用于 canonical、OG 预览图与二维码链接）。
3. 仓库 **Settings → Pages → Build and deployment → Source 选 Deploy from a branch**，Branch 选 `main`、目录选 `/ (root)`，保存后约 1–2 分钟即可访问。

### 许可证与版权边界

- **代码**：MIT License（见 [LICENSE](LICENSE)）。你可以自由使用、修改、分发代码。
- **内嵌示例摄影作品素材**：不随代码 MIT 授权被单独提取或商用，详见 [NOTICE.md](NOTICE.md)。
- **第三方二维码生成库**：内嵌了 minified 的 [`qrcode-generator`](https://github.com/kazuhikoarase/qrcode-generator)（v1.4.4，MIT License，Copyright (c) 2009 Kazuhiko Arase），许可声明已完整附于 [NOTICE.md](NOTICE.md)。

### 如果它刚好帮到了你，欢迎点一颗星 ⭐

做 Lensomi 的起因很简单：我自己刚接触摄影时，也被那些数字绕晕过。如果它帮你搞懂了一点光圈和焦距的搭配、省下了一次盲买器材的钱，或者只是陪你度过了一个安静调色的下午——欢迎来 [GitHub 仓库](https://github.com/ziqinzhu/lensomi) 点一颗 **Star**。

一颗星很轻，但它能让我知道：这个一个人慢慢打磨出来的小工具，真的照亮过别人。也欢迎把它分享给身边正在学摄影的朋友。

---

<a id="english"></a>

## Lensomi · Lens & Film-Look Lab

An interactive, zero-install camera optics sandbox in your browser. Drag a knurled metal focal-length ring, click the aperture ring, switch sensor formats and film looks, and watch the frame, depth-of-field scale, field-of-view diagram and histogram respond in real time.

[![GitHub stars](https://img.shields.io/github/stars/ziqinzhu/lensomi?style=flat-square&color=dcb374)](https://github.com/ziqinzhu/lensomi)

### Try it now

- **[Launch Lensomi in your browser](https://ziqinzhu.github.io/lensomi/)** — no sign-up, no downloads, everything renders locally on your device.
- **[Download offline single-file HTML](https://github.com/ziqinzhu/lensomi/releases/latest)** — save `Lensomi-v1.0.0-standalone.html` and double-click to run offline.

### Why I built it

When I started learning photography, I honestly couldn't tell what focal length, aperture, focus distance, sensor size, and film looks actually did — alone or in combination. Textbooks gave me formulas, but I still guessed in the field. So I built Lensomi: put a tactile lens ring in your hand and see every parameter's effect instantly. It is made for everyone who loves photography, **from the very first shutter click to enthusiasts who want solid optical intuition.**

### What you can explore

- **14–300 mm focal length ring & aperture ring (ƒ/1.4–ƒ/16)** with realistic depth-of-field scales and hyperfocal distance readouts.
- **5 sensor formats** (1-inch, Micro Four Thirds, APS-C, Full Frame, 44×33 medium format) to see crop factor, equivalent focal length, angle of view and bokeh disc size side by side.
- **Multiple scene types** (portraits, starry sky, landscapes, cityscapes — switch from the top selector) and **15 camera / film looks**.
- **Split-screen comparison** to lock a reference frame and compare changes side by side.
- **Polaroid-style photo export**: optionally attach a QR code at the bottom border that encodes the exact lens parameters — anyone scanning it (or opening the link) lands on the exact same setup.

### About Lensomi — a quiet hello from the maker

Click the **LENSOMI** wordmark at the top-left (or the aperture icon on mobile) to open a quiet card with the maker's first-person story, the note *"Thoughtful craft lives in the details, and true technology brings warmth."*, version `v1.0.0`, and signature `ZiQhin Funhouse`. Inside are two non-intrusive buttons — **Star on GitHub** and **Download offline HTML** — that open in new tabs without interrupting your shot. `Esc` closes it and returns focus right where you left off. Every word, tooltip and screen-reader label switches in real time with all **8 languages**.

![About Lensomi card](docs/about-en.jpg)

### 8 languages, in the exact same clean layout

Simplified Chinese, Traditional Chinese, English, Japanese, Korean, German, French, and Portuguese.

- **Where to find it:** click the **Scene type** button at the top → scroll to **Language · 语言** at the bottom of that popover. Switching languages never closes the popover, never fires toast popups, and never shifts the layout.
- **Automatic detection:** on first visit Lensomi reads your browser language (`navigator.languages`) and falls back to English for unsupported locales.
- **Shareable language links:** append `&lang=en` (or `ja`, `de`, `fr`, `pt`, `ko`, `zh-TW`, `zh-CN`) to any share URL.

### Share links & embedding

Settings sync silently to the address bar (`?scene=fixed&mm=85&f=1.4&crop=1&look=portra`) without reloading the page. Copy the URL to share your exact optical setup. Add `&embed=1` to hide the top bar for clean iframe embedding in blog posts or tutorials.

### Stylized simulation disclaimer

Lensomi models focal length, perspective framing, depth of field, crop factor, and color rendition using geometric optics and stylized color mappings for **educational and intuitive understanding**. It is **not a lab-grade prediction of any specific lens, camera body, or film stock**, and does not claim 100% pixel-identical match with real-world exposures. Real results depend on lens sample variation, coatings, sensor response, lighting spectrum, white balance, and post-processing. Camera and film names refer to color-style inspiration only and imply no affiliation or endorsement by their trademark owners.

### Privacy & offline

100% client-side. No accounts, no analytics trackers, no uploads. QR codes only encode public URL parameters (focal length, aperture, etc.) — never your image data. A modern browser with WebGL2 is recommended; a localized fallback card with a reload button appears if WebGL2 is unavailable or the GPU context is lost.

### License

Code is released under the [MIT License](LICENSE). Embedded sample photographs are **not** relicensed under MIT for standalone extraction or commercial reuse — see [NOTICE.md](NOTICE.md). Bundled `qrcode-generator` (MIT, Copyright (c) 2009 Kazuhiko Arase) license text is included in [NOTICE.md](NOTICE.md).

---

### If Lensomi helped you, a star means a lot ⭐

I built Lensomi for a simple reason: when I first picked up a camera, those numbers confused me too. If it helped focal length or aperture finally click, saved you from a blind gear purchase, or just gave you a quiet afternoon of playing with light — I'd be genuinely grateful for a **Star** on [GitHub](https://github.com/ziqinzhu/lensomi).

A star takes a second to click, and it's how an indie maker knows the thing they built actually reached someone. Feel free to share it with a friend who is learning photography.
