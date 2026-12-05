---
version: alpha
name: Cohere-design-analysis
description: Cohere 2026 年的 Web 系统是一套克制的企业级 AI 界面，由纯白编辑式留白、深绿黑产品色带、柔和矿物色表面、圆角媒体卡片，以及等宽感展示标题与精准 Unica77 UI 文本之间鲜明的字体分工构成。

colors:
  primary: "#17171c"
  cohere-black: "#000000"
  ink: "#212121"
  deep-green: "#003c33"
  dark-navy: "#071829"
  canvas: "#ffffff"
  soft-stone: "#eeece7"
  pale-green: "#edfce9"
  pale-blue: "#f1f5ff"
  hairline: "#d9d9dd"
  border-light: "#e5e7eb"
  card-border: "#f2f2f2"
  muted: "#93939f"
  slate: "#75758a"
  body-muted: "#616161"
  action-blue: "#1863dc"
  focus-blue: "#4c6ee6"
  coral: "#ff7759"
  coral-soft: "#ffad9b"
  form-focus: "#9b60aa"
  on-primary: "#ffffff"
  on-dark: "#ffffff"
  error: "#b30000"

typography:
  hero-display:
    fontFamily: CohereText
    fontSize: 96px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: -1.92px
  product-display:
    fontFamily: CohereText
    fontSize: 72px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: -1.44px
  section-display:
    fontFamily: Unica77 Cohere Web
    fontSize: 60px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: -1.2px
  section-heading:
    fontFamily: Unica77 Cohere Web
    fontSize: 48px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: -0.48px
  card-heading:
    fontFamily: Unica77 Cohere Web
    fontSize: 32px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: -0.32px
  feature-heading:
    fontFamily: Unica77 Cohere Web
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0
  body-large:
    fontFamily: Unica77 Cohere Web
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  body:
    fontFamily: Unica77 Cohere Web
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  button:
    fontFamily: Unica77 Cohere Web
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.71
    letterSpacing: 0
  caption:
    fontFamily: Unica77 Cohere Web
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  mono-label:
    fontFamily: CohereMono
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.28px
  micro:
    fontFamily: Unica77 Cohere Web
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0

rounded:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 22px
  xl: 30px
  pill: 32px
  full: 9999px

spacing:
  xxs: 2px
  xs: 6px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  xxl: 32px
  section: 80px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 12px 24px
  button-secondary:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.xs}"
    padding: 8px 0
  button-pill-outline:
    backgroundColor: transparent
    textColor: "{colors.primary}"
    typography: "{typography.button}"
    rounded: "{rounded.xl}"
    padding: 6px 12px
  announcement-bar:
    backgroundColor: "{colors.cohere-black}"
    textColor: "{colors.on-dark}"
    typography: "{typography.micro}"
    height: 36px
  hero-photo-card:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
  agent-console-card:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.sm}"
    padding: 24px
  trust-logo-strip:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
  capability-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.xs}"
    padding: 24px
  dark-feature-band:
    backgroundColor: "{colors.deep-green}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.lg}"
    padding: 80px
  product-card:
    backgroundColor: "{colors.soft-stone}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    padding: 32px
  blog-filter-chip:
    backgroundColor: transparent
    textColor: "{colors.coral}"
    typography: "{typography.card-heading}"
    rounded: "{rounded.sm}"
    padding: 8px 14px
  research-table:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-large}"
  contact-form-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: 32px
  footer-newsletter:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-dark}"
    typography: "{typography.micro}"
---

## 概述

Cohere 当前的网站像一座冷静的企业级 AI 指挥中心，带有编辑式的克制。首页以白色画布上一句巨大的排版宣言开场，随后用摄影、深色产品模型、信任 Logo 和大量留白，让 AI 基础设施显得可控而非投机。产品页把基调反转为深绿黑或深藏青色带，博客和研究页则转向出版系统的清晰感：大号筛选器、细线分隔、密集列表和浅色技术背景。

这套系统的独特之处，在于冷峻的黑白 UI 与富有质感的品牌图像之间的混搭。常规界面不用装饰性边框；色彩来自摄影、抽象 3D 媒体、珊瑚色博客分类标签、蓝色研究链接和深色产品环境。卡片是圆角的，但不卖萌。字体大、字距紧、气质近乎等宽，在营销、产品和编辑页面上营造出研究实验室般的节奏。

**关键特征：**
- 纪念碑式的展示标题，行高极紧，字距为负。
- 白色编辑式画布，被深绿、深藏青和图像主导的 CTA 色带打断。
- 圆角媒体卡片和产品卡片，通常为 8px 到 22px。
- 近黑或白色的胶囊 CTA，多数次级操作渲染为带下划线的文本链接。
- 信任 Logo 条带，单色合作伙伴标识，垂直间距极宽。
- Agent 控制台模型，使用深色面板、小状态标签和产品集成徽章。
- 博客和研究页面有醒目的分类标签、长分隔线列表和搜索框。

## 颜色

### 品牌与强调色

- **Cohere 黑**（`#000000`）：公告栏、最高对比度文本和全球品牌锚点。
- **近黑主色**（`#17171c`）：主 CTA 按钮、深色页脚和深色 UI 卡片。
- **深企业绿**（`#003c33`）：North 和 Command 风格深色区块的产品主视觉色带。
- **深藏青**（`#071829`）：金融服务和安全导向的解决方案色带。
- **操作蓝**（`#1863dc`）：编辑链接、分页和次级操作强调。
- **珊瑚色**（`#ff7759`）：博客分类标签、分类描边和暖色产品标记。
- **柔珊瑚色**（`#ffad9b`）：浅色标签边框和分段文章标签细节。

### 表面与背景

- **画布白**（`#ffffff`）：主导页面背景和表单/卡片表面。
- **柔石色**（`#eeece7`）：产品卡片、推荐语占位和暖中性表面区块。
- **浅绿洗色**（`#edfce9`）：North 页面区块背景，位于堆叠的深色能力面板之后。
- **浅蓝洗色**（`#f1f5ff`）：博客 CTA 表面，位于抽象 3D 图像之后。
- **卡片边框**（`#f2f2f2`）：最柔和的卡片包裹线。

### 文本与分隔线

- **墨色**（`#212121`）：默认正文和浅色背景上的多数链接文本。
- **柔和石板色**（`#93939f`）：页脚链接、日期、元数据和弱化标签。
- **石板色**（`#75758a`）：研究分隔线和三级文本。
- **细线色**（`#d9d9dd`）：标准列表分隔线和区块分隔线。
- **浅边框色**（`#e5e7eb`）：次级分隔线和工具分隔线。

### 语义色

- **聚焦蓝**（`#4c6ee6`）：键盘聚焦和聚焦环颜色。
- **表单聚焦紫**（`#9b60aa`）：文本输入框的聚焦边框。
- **错误红**（`#b30000`）：提取出的环/阴影颜色，关联校验类状态。

### 渐变系统

Cohere 不把渐变当作通用 UI 填充。渐变和色场由媒体主导：抽象 3D 主视觉图像、深蓝开放科学粒子场、红橙产品视频海报，以及深绿到黑的产品环境。UI 表面保持扁平；渐变丰富度留给大型媒体面板和 CTA 图像色带。

## 字体排印

### 字体系列

- **展示字体**：`CohereText`，回退到 `Space Grotesk`、`Inter`、`ui-sans-serif` 和 `system-ui`。
- **正文/UI**：`Unica77 Cohere Web`，回退到 `Inter`、`Arial`、`ui-sans-serif` 和 `system-ui`。
- **技术标签**：`CohereMono`，回退到 `Arial`、`ui-sans-serif` 和 `system-ui`。
- **图标**：Cohere 使用自定义图标字体和细线几何插画。

### 层级

| 角色 | 字体 | 字号 | 字重 | 行高 | 字距 | 备注 |
|---|---|---:|---:|---:|---:|---|
| 主视觉展示 | CohereText | 96px | 400 | 1.00 | -1.92px | 首页宣言尺度。 |
| 产品展示 | CohereText | 72px | 400 | 1.00 | -1.44px | 产品和研究主视觉标题。 |
| 区块展示 | Unica77 | 60px | 400 | 1.00 | -1.2px | 产品页大标题。 |
| 区块标题 | Unica77 | 48px | 400 | 1.20 | -0.48px | 分栏主视觉和 CTA 标题。 |
| 卡片标题 | Unica77 | 32px | 400 | 1.20 | -0.32px | 功能卡片和列表区块标题。 |
| 功能标题 | Unica77 | 24px | 400 | 1.30 | 0 | 卡片、筛选器和文章标题。 |
| 大号正文 | Unica77 | 18px | 400 | 1.40 | 0 | 引导文本和较大段落。 |
| 正文 | Unica77 | 16px | 400 | 1.50 | 0 | 默认文案和链接文本。 |
| 按钮 | Unica77 | 14px | 500 | 1.71 | 0 | 紧凑 CTA 标签。 |
| 说明文字 | Unica77 | 14px | 400 | 1.40 | 0 | 元数据和小号说明文本。 |
| 等宽标签 | CohereMono | 14px | 400 | 1.40 | 0.28px | 大写技术标签。 |
| 微型 | Unica77 | 12px | 400 | 1.40 | 0 | 页脚、导航微文案和小链接。 |

### 原则

- 克制使用超大字体；Cohere 页面通常只有一个超大标题，然后转入克制的 16px-24px UI 文案。
- 展示字体保持紧凑。主视觉文案应显得紧凑、雕琢，而非松散。
- 避免粗重字重。层级主要靠字号、间距和表面对比完成。
- 分类和系统标记使用大写等宽标签，尤其是产品页和研究页。
- 编辑页面可以用珊瑚色标签和蓝色链接，但基础字体排印保持黑色和克制。

## 布局

### 间距系统

系统使用 8px 基准，并有许多一次性对齐值：`2px`、`6px`、`8px`、`10px`、`12px`、`16px`、`20px`、`22px`、`24px`、`28px`、`32px`、`36px`、`40px`、`56px`、`60px`、`64px` 和 `80px`。

大区块依赖戏剧性的垂直呼吸空间。首页把信任 Logo 条带放在主视觉媒体下方很远的位置。产品页常把深色面板放在大片白色空白中，只在接近末尾时才过渡到密集表单或页脚。

### 网格与容器

- 全局导航采用三区布局：左侧 Logo，中间菜单，右侧登录/CTA。
- 首页主视觉是居中文本，下方是双卡片媒体组合：一张宽产品模型卡旁边一张较窄摄影卡。
- 功能区块在桌面端通常使用 3 列卡片。
- 产品页交替使用居中主视觉区块、信任 Logo 条带、大型单功能色带和 2 列或 3 列卡片网格。
- 研究页使用全宽列表，带日期和标签列，而非装饰性卡片。
- 表单在深色或石色区块背景上的圆角白色卡片内使用双列输入行。

### 留白哲学

Cohere 把留白当作信任信号。大段空白间隔分隔品牌主张、客户证明、产品证明和 CTA。密集内容只出现在服务于信息架构的地方：研究论文行、博客卡片网格和联系表单字段。

## 高度与深度

Cohere 基本是扁平的。深度来自表面交替、媒体对比、圆角和细边框，而非投影。

| 层级 | 处理方式 | 用途 |
|---|---|---|
| 扁平 | 无阴影，白色或深色场 | 主视觉文案、研究列表、编辑表面 |
| 描边 | 1px `#d9d9dd`、`#e5e7eb` 或深色半透明分隔线 | 研究行、表单、浅色卡片、页脚输入框 |
| 媒体抬升 | 圆角图像或视频置于对比区块色上 | 主视觉照片卡、产品视频、CTA 图像 |
| 深色产品场 | 深绿或藏青全宽色带 | Command、North、金融服务、安全区块 |

## 形状

### 圆角尺度

| Token | 值 | 角色 |
|---|---:|---|
| `xs` | 4px | 小图像、搜索框、文章缩略图、工具元素 |
| `sm` | 8px | 博客标签、卡片、小媒体、对话框 |
| `md` | 16px | 中型产品卡片和分组区块 |
| `lg` | 22px | 标志性媒体卡片和柔和占位圆角 |
| `xl` | 30px | 研究/主题筛选胶囊 |
| `pill` | 32px | 主 CTA 按钮 |
| `full` | 9999px | 圆形状态元素和完全胶囊形控件 |

### 图像处理

除 CTA 色带外，图像不是文本的装饰背景。多数图像以可见圆角的卡片形式呈现：产品视频、企业摄影、文章缩略图和抽象 3D 渲染。主导圆角为 8px 和 22px。

## 组件

### **`button-primary`**

近黑或白色胶囊 CTA，取决于表面对比。使用 14px-16px Unica77、12px 24px 内边距和 32px 胶囊圆角。这是“Request a demo”、“Submit”和主视觉 CTA 的主操作样式。

### **`button-secondary`**

纯文本操作链接，通常带下划线或与分隔线对齐，无填充背景。用于“Explore products”、“Try the Playground”、新闻订阅和次级主视觉操作。

### **`button-pill-outline`**

描边胶囊控件，透明填充，1px 深色边框，30px 圆角。用于研究筛选器、主题标签和轻量分类控件。

### **`announcement-bar`**

导航上方的全宽黑色条带，高 36px，居中微文案，