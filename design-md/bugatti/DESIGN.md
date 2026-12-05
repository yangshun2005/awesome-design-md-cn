---
version: alpha
name: Bugatti-design-analysis
description: 一个极简的豪华汽车界面，使用近乎纯黑的画布、白色大写字母加宽字距的展示字体，以及全出血汽车摄影作为唯一的视觉张力。系统运行三款定制 Bugatti 字体——Bugatti Display、Bugatti Text Regular 和 Bugatti Monospace——以适中的字重和宽字距组合，营造欧洲工程感、超极简和低调昂贵的气质。没有强调色，没有装饰元素，没有镀铬——只有摄影、排版和品牌字标。

colors:
  primary: "#ffffff"
  ink: "#ffffff"
  body: "#cccccc"
  body-strong: "#e6e6e6"
  muted: "#999999"
  muted-soft: "#666666"
  hairline: "#262626"
  hairline-strong: "#3a3a3a"
  canvas: "#000000"
  surface-soft: "#0d0d0d"
  surface-card: "#141414"
  surface-elevated: "#1f1f1f"
  on-primary: "#000000"
  on-dark: "#ffffff"
  on-photo: "#ffffff"
  link: "#c3d9f3"
  warning: "#d4a017"
  success: "#5fa657"

typography:
  display-xl:
    fontFamily: "Bugatti Display, sans-serif"
    fontSize: 64px
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: 4px
  display-lg:
    fontFamily: "Bugatti Display, sans-serif"
    fontSize: 48px
    fontWeight: 400
    lineHeight: 1.15
    letterSpacing: 3px
  display-md:
    fontFamily: "Bugatti Display, sans-serif"
    fontSize: 32px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 2px
  display-sm:
    fontFamily: "Bugatti Display, sans-serif"
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 1.5px
  wordmark:
    fontFamily: "Bugatti Display, serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: 6px
  title-md:
    fontFamily: "Bugatti Display, sans-serif"
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 1px
  title-sm:
    fontFamily: "Bugatti Display, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 1.5px
  caption-uppercase:
    fontFamily: "Bugatti Monospace, ui-monospace, monospace"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 2px
  body-md:
    fontFamily: "Bugatti Text Regular, serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "Bugatti Text Regular, serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  button:
    fontFamily: "Bugatti Monospace, ui-monospace, monospace"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: 2.5px
  nav-link:
    fontFamily: "Bugatti Monospace, ui-monospace, monospace"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 2px

rounded:
  none: 0px
  pill: 9999px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 40px
  xxl: 64px
  section: 120px

components:
  button-primary:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 14px 32px
    height: 44px
  button-icon:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    rounded: "{rounded.full}"
    size: 40px
  text-link:
    backgroundColor: transparent
    textColor: "{colors.link}"
    typography: "{typography.button}"
  top-nav:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    typography: "{typography.nav-link}"
    height: 56px
  wordmark-display:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    typography: "{typography.wordmark}"
  hero-photo-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-xl}"
    padding: 96px
  caption-overlay:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    typography: "{typography.caption-uppercase}"
  career-callout-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 16px
    width: 320px
  model-photo-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-md}"
    rounded: "{rounded.none}"
  newsroom-article-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.on-dark}"
    typography: "{typography.title-md}"
    rounded: "{rounded.none}"
    padding: 24px
  career-listing-row:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    typography: "{typography.title-md}"
    padding: 24px 0
  text-input:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 12px 0
    height: 44px
  spec-cell:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    typography: "{typography.title-md}"
    padding: 24px 0
  date-pill:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.caption-uppercase}"
  category-tag:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.caption-uppercase}"
  cta-band-photo:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-md}"
    padding: 80px
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.muted}"
    typography: "{typography.body-sm}"
    padding: 64px
---

## 概述

Bugatti 的营销界面是豪华汽车领域最极简的界面：近乎纯黑的画布（`{colors.canvas}` — #000000）承载白色大写**加宽字距**的展示字体和全出血汽车摄影。系统没有强调色，没有表面卡片装饰，没有阴影，没有渐变，没有镀铬——只有**摄影、排版和品牌字标**。该品类中其他所有豪华汽车网站（BMW M、Aston Martin、Lamborghini）都使用某种形式的强调色或标志性元素；Bugatti 什么都不用。留白、照片和精确字距的 Bugatti Display 标题就是品牌本身。

系统运行**三款定制 Bugatti 字体**：**Bugatti Display**（展示标题、"BUGATTI" 字标、全大写加宽字距）、**Bugatti Text Regular**（正文段落，衬线文本字体）和 **Bugatti Monospace**（按钮标签、导航、说明文字、日期——任何需要精确和机械感的地方）。这种分工是刻意且不可打破的：绝不在按钮中使用 Bugatti Text，绝不在段落中使用 Bugatti Monospace。

展示字号使用字重 400（常规）——从不加粗。视觉强调来自**字号和字距**，而非字重。字标的字距为 6px；展示标题为 2-4px；大写标签为 2-2.5px。紧凑字距是品牌违规。宽字距营造出其他豪华品牌无法匹敌的"工程精度"感。

**关键特征：**
- 纯黑画布（`{colors.canvas}` — #000000）配白色文字。系统没有浅色模式。
- 三款定制 Bugatti 字体：**Display**（大写标题 + 字标）、**Text Regular**（正文衬线）、**Monospace**（按钮、说明文字、导航）。
- 所有展示标题均为大写，字距加宽（2-4px）。正文保持句首大写，标准字距。
- 没有强调色。网站上唯一的非单色是 `{colors.link}`（#c3d9f3）——一种低饱和冰蓝色，用于行内锚链接，且极少出现。
- 按钮为胶囊形（`{rounded.pill}`），**透明背景**加 1px 白色描边。Bugatti 是唯一一个主 CTA 完全透明的豪华汽车品牌。
- 摄影是唯一的深度元素。没有投影。没有渐变。没有卡片表面。表面卡片最多是 `{colors.surface-card}`（#141414）——一种与黑色几乎无差的色调。
- 区块节奏宽松——主要区块之间为 `{spacing.section}`（120px），比大多数营销网站更长，因为 Bugatti 的页面主要是摄影，文字密度极低。

## 颜色

### 品牌与强调色
- **Primary**（`{colors.primary}` — #ffffff）：唯一的品牌色。黑色画布上的白色文字和白色 CTA 描边。
- **Link**（`{colors.link}` — #c3d9f3）：系统中唯一的非单色——一种低饱和冰蓝色，用于行内锚链接，偶尔用于焦点状态。Bugatti 的品牌纪律如此严格，以至于这一个 token 基本上就是黑白之外的全部色彩词汇。

### 表面
- **Canvas**（`{colors.canvas}` — #000000）：所有表面的默认页面底色。纯黑。
- **Surface Soft**（`{colors.surface-soft}` — #0d0d0d）：一种与黑色几乎无差的色调，用于规格表行和密集数据区块。
- **Surface Card**（`{colors.surface-card}` — #141414）：卡片（招聘提示、新闻稿文章容器、偶尔的内容卡片）。即使是卡片表面也保持近乎黑色——没有对比跳跃。
- **Surface Elevated**（`{colors.surface-elevated}` — #1f1f1f）：比黑色更进一步，用于罕见密集页面中的嵌套卡片。
- **Hairline**（`{colors.hairline}` — #262626）：1px 分隔线色调。可见但安静。用于表格行、正文区块之间、卡片轮廓。
- **Hairline Strong**（`{colors.hairline-strong}` — #3a3a3a）：较重的分隔线，用于输入框底部（输入框没有边框——只有一条下划线细线）。

### 文字
- **Ink / On Dark**（`{colors.on-dark}` — #ffffff）：深色画布上的所有标题和主要文字。
- **Body**（`{colors.body}` — #cccccc）：默认正文颜色（比纯白略冷）。用于正文段落。
- **Body Strong**（`{colors.body-strong}` — #e6e6e6）：强调正文 / 导语段落。
- **Muted**（`{colors.muted}` — #999999）：页脚链接、日期、说明文字、次要元数据。Dembrandt 的频率分析确认此为 palette-2（计数 6，中等置信度）。
- **Muted Soft**（`{colors.muted-soft}` — #666666）：第二级弱化色，用于非常次要的文字（法律免责声明、版权行）。

### 语义色
- **Warning**（`{colors.warning}` — #d4a017）：保留用于技术警告提示（规格、召回通知）。几乎从不出现在营销页面上。
- **Success**（`{colors.success}` — #5fa657）：订单确认状态（营销页面上罕见）。

## 排版

### 字体家族
系统运行**三款定制 Bugatti 字体**，构成严格的三位一体：
1. **Bugatti Display** — 所有展示标题（h1、h2、h3）、"BUGATTI" 字标、车型铭牌。大写，宽字距。任何视觉强调的默认选择。
2. **Bugatti Text Regular** — 一种衬线文本字体，专用于正文、导语段落、车型描述。标准句首大写，无字距。
3. **Bugatti Monospace** — 按钮标签、导航、说明文字、日期、等宽精度场景。始终大写，2-2.5px 字距。

这种分工是功能性的且绝对的。按钮中使用 Bugatti Display 会破坏"机械精度"的语调；段落中使用 Bugatti Monospace 会破坏"工程优雅"的语调；按钮中使用 Bugatti Text 是不可想象的。

回退字体栈：Bugatti Display 使用 `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`，Bugatti Text Regular 使用 `Garamond, "Times New Roman", serif`，Bugatti Monospace 使用 `ui-monospace, "SF Mono", "Cascadia Mono", monospace`。

### 层级

| Token | 字号 | 字重 | 行高 | 字距 | 用途 |
|---|---|---|---|---|---|
| `{typography.display-xl}` | 64px | 400 | 1.1 | 4px | 首屏 h1（"THE BUGATTI F.K.P. HOMMAGE"、"TOURBILLON"）—— Bugatti Display，大写，宽字距 |
| `{typography.display-lg}` | 48px | 400 | 1.15 | 3px | 区块标题 —— Bugatti Display，大写 |
| `{typography.display-md}` | 32px | 400 | 1.2 | 2px | 子区块标题、车型名称 —— Bugatti Display |
| `{typography.display-sm}` | 24px | 400 | 1.3 | 1.5px | 卡片标题 —— Bugatti Display |
| `{typography.wordmark}` | 14px | 400 | 1.0 | 6px | 顶部导航中的 "BUGATTI" 品牌字标 —— Bugatti Display，系统中最大字距 |
| `{typography.title-md}` | 20px | 400 | 1.3 | 1px | 招聘列表标题、介绍段落 —— Bugatti Display |
| `{typography.title-sm}` | 16px | 400 | 1.3 | 1.5px | 中级标题、提示卡片 |
| `{typography.caption-uppercase}` | 11px | 400 | 1.4 | 2px | 照片说明、元数据、"EXPLORE OUR OPPORTUNITIES" —— Bugatti Monospace，大写 |
| `{typography.body-md}` | 16px | 400 | 1.5 | 0 | 默认正文 —— Bugatti Text Regular（衬线字体），句首大写，无字距 |
| `{typography.body-sm}` | 14px | 400 | 1.5 | 0 | 页脚正文、细则法律文本 —— Bugatti Text Regular |
| `{typography.button}` | 14px | 400 | 1.0 | 2.5px | 所有按钮标签 —— Bugatti Monospace，大写，2.5px 字距 |
| `{typography.nav-link}` | 12px | 400 | 1.4 | 2px | 顶部导航菜单项（"MENU"、"STORE"）—— Bugatti Monospace |

### 原则
系统从不使用粗体字重。每款 Bugatti 字体都以字重 400（常规）设置。视觉强调来自：
1. **字号** — 64px 首屏 vs 16px 正文，4 倍层级差
2. **字距** — 6px 字标 vs 0px 正文
3. **大小写** — 大写展示 vs 句首大写正文
4. **字体对比** — Display vs Text Regular vs Monospace

在任何地方使用字重 700 都会破坏"适度工程"感，让 Bugatti 读起来像通用豪华模板。

衬线字体 Bugatti Text Regular 使品牌区别于全无衬线的豪华阵营（BMW、Aston Martin、Lamborghini 均使用无衬线正文字体）。Bugatti 的衬线正文语调传达文学性、深思熟虑、慢读的散文——这正是品牌的编辑哲学。

### 字体替代说明
如果 Bugatti Display、Bugatti Text Regular 和 Bugatti Monospace 不可用，最接近的开源替代品为：
- **Bugatti Display** → **Saira Condensed**（可变字体，字重 400），字距 +0.05em
- **Bugatti Text Regular** → **Cormorant Garamond**（常规）或 **EB Garamond**
- **Bugatti Monospace** → **JetBrains Mono** 或 **IBM Plex Mono**（常规字重）

替代方案保留了三种字体的分工，这比精确的字体匹配更重要。

## 布局

### 间距系统
- **基础单位：** 4px。
- **Token：** `{spacing.xxs}` 4px · `{spacing.xs}` 8px · `{spacing.sm}` 12px · `{spacing.md}` 16px · `{spacing.lg}` 24px · `{spacing.xl}` 40px · `{spacing.xxl}` 64px · `{spacing.section}` 120px。
- **区块内