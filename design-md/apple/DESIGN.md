---
version: alpha
name: Apple-design-analysis
description: 以摄影为核心的界面，将营销转化为博物馆画廊。通栏产品磁贴交替使用浅色与深色画布，由带负字距的 SF Pro Display 标题和单一 Action Blue（#0066cc）交互色框定。UI 外壳退隐，让产品发声——无装饰性渐变，外壳无阴影，仅在产品图像置于表面时使用唯一标志性投影。

colors:
  primary: "#0066cc"
  primary-focus: "#0071e3"
  primary-on-dark: "#2997ff"
  ink: "#1d1d1f"
  body: "#1d1d1f"
  body-on-dark: "#ffffff"
  body-muted: "#cccccc"
  ink-muted-80: "#333333"
  ink-muted-48: "#7a7a7a"
  divider-soft: "#f0f0f0"
  hairline: "#e0e0e0"
  canvas: "#ffffff"
  canvas-parchment: "#f5f5f7"
  surface-pearl: "#fafafc"
  surface-tile-1: "#272729"
  surface-tile-2: "#2a2a2c"
  surface-tile-3: "#252527"
  surface-black: "#000000"
  surface-chip-translucent: "#d2d2d7"
  on-primary: "#ffffff"
  on-dark: "#ffffff"

typography:
  hero-display:
    fontFamily: "SF Pro Display, system-ui, -apple-system, sans-serif"
    fontSize: 56px
    fontWeight: 600
    lineHeight: 1.07
    letterSpacing: -0.28px
  display-lg:
    fontFamily: "SF Pro Display, system-ui, -apple-system, sans-serif"
    fontSize: 40px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: 0
  display-md:
    fontFamily: "SF Pro Text, system-ui, -apple-system, sans-serif"
    fontSize: 34px
    fontWeight: 600
    lineHeight: 1.47
    letterSpacing: -0.374px
  lead:
    fontFamily: "SF Pro Display, system-ui, -apple-system, sans-serif"
    fontSize: 28px
    fontWeight: 400
    lineHeight: 1.14
    letterSpacing: 0.196px
  lead-airy:
    fontFamily: "SF Pro Text, system-ui, -apple-system, sans-serif"
    fontSize: 24px
    fontWeight: 300
    lineHeight: 1.5
    letterSpacing: 0
  tagline:
    fontFamily: "SF Pro Display, system-ui, -apple-system, sans-serif"
    fontSize: 21px
    fontWeight: 600
    lineHeight: 1.19
    letterSpacing: 0.231px
  body-strong:
    fontFamily: "SF Pro Text, system-ui, -apple-system, sans-serif"
    fontSize: 17px
    fontWeight: 600
    lineHeight: 1.24
    letterSpacing: -0.374px
  body:
    fontFamily: "SF Pro Text, system-ui, -apple-system, sans-serif"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.47
    letterSpacing: -0.374px
  dense-link:
    fontFamily: "SF Pro Text, system-ui, -apple-system, sans-serif"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 2.41
    letterSpacing: 0
  caption:
    fontFamily: "SF Pro Text, system-ui, -apple-system, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
    letterSpacing: -0.224px
  caption-strong:
    fontFamily: "SF Pro Text, system-ui, -apple-system, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.29
    letterSpacing: -0.224px
  button-large:
    fontFamily: "SF Pro Text, system-ui, -apple-system, sans-serif"
    fontSize: 18px
    fontWeight: 300
    lineHeight: 1.0
    letterSpacing: 0
  button-utility:
    fontFamily: "SF Pro Text, system-ui, -apple-system, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.29
    letterSpacing: -0.224px
  fine-print:
    fontFamily: "SF Pro Text, system-ui, -apple-system, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.0
    letterSpacing: -0.12px
  micro-legal:
    fontFamily: "SF Pro Text, system-ui, -apple-system, sans-serif"
    fontSize: 10px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: -0.08px
  nav-link:
    fontFamily: "SF Pro Text, system-ui, -apple-system, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.0
    letterSpacing: -0.12px

rounded:
  none: 0px
  xs: 5px
  sm: 8px
  md: 11px
  lg: 18px
  pill: 9999px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 17px
  lg: 24px
  xl: 32px
  xxl: 48px
  section: 80px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body}"
    rounded: "{rounded.pill}"
    padding: 11px 22px
  button-primary-focus:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.pill}"
  button-primary-active:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.pill}"
  button-secondary-pill:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.primary}"
    typography: "{typography.body}"
    rounded: "{rounded.pill}"
    padding: 11px 22px
  button-dark-utility:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-utility}"
    rounded: "{rounded.sm}"
    padding: 8px 15px
  button-pearl-capsule:
    backgroundColor: "{colors.surface-pearl}"
    textColor: "{colors.ink-muted-80}"
    typography: "{typography.caption}"
    rounded: "{rounded.md}"
    padding: 8px 14px
  button-store-hero:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-large}"
    rounded: "{rounded.pill}"
    padding: 14px 28px
  button-icon-circular:
    backgroundColor: "{colors.surface-chip-translucent}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    size: 44px
  text-link:
    backgroundColor: transparent
    textColor: "{colors.primary}"
    typography: "{typography.body}"
  text-link-on-dark:
    backgroundColor: transparent
    textColor: "{colors.primary-on-dark}"
    typography: "{typography.body}"
  global-nav:
    backgroundColor: "{colors.surface-black}"
    textColor: "{colors.on-dark}"
    typography: "{typography.nav-link}"
    height: 44px
  sub-nav-frosted:
    backgroundColor: "{colors.canvas-parchment}"
    textColor: "{colors.ink}"
    typography: "{typography.tagline}"
    height: 52px
  product-tile-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-lg}"
    rounded: "{rounded.none}"
    padding: 80px
  product-tile-parchment:
    backgroundColor: "{colors.canvas-parchment}"
    textColor: "{colors.ink}"
    typography: "{typography.display-lg}"
    rounded: "{rounded.none}"
    padding: 80px
  product-tile-dark:
    backgroundColor: "{colors.surface-tile-1}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-lg}"
    rounded: "{rounded.none}"
    padding: 80px
  product-tile-dark-2:
    backgroundColor: "{colors.surface-tile-2}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.none}"
  product-tile-dark-3:
    backgroundColor: "{colors.surface-tile-3}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.none}"
  store-utility-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.lg}"
    padding: 24px
  configurator-option-chip:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    rounded: "{rounded.pill}"
    padding: 12px 16px
  configurator-option-chip-selected:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
  search-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.pill}"
    padding: 12px 20px
    height: 44px
  floating-sticky-bar:
    backgroundColor: "{colors.canvas-parchment}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    height: 64px
    padding: 12px 32px
  environment-quote-card:
    backgroundColor: "{colors.surface-tile-1}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-lg}"
    rounded: "{rounded.none}"
    padding: 80px
  footer:
    backgroundColor: "{colors.canvas-parchment}"
    textColor: "{colors.ink-muted-80}"
    typography: "{typography.fine-print}"
    padding: 64px
---

## 概述

Apple 的网站是**以近乎隐形的 UI 框定虔诚产品摄影**的典范。每个页面都是一叠通栏产品"磁贴"——浅色与深色画布交替，每块磁贴居中放置主标题、一行标语、两个蓝色胶囊 CTA 和一张极致清晰的产品渲染图。没有任何元素与产品争夺注意力。字体自信而安静；颜色要么纯白，要么米白羊皮纸色，要么近黑磁贴色；交互元素只有一种安静的蓝色。

即便以当代 SaaS 标准衡量，密度也异常低。每块磁贴约占一个视口，没有装饰性外壳——无边框、无渐变、无装饰框、标题无阴影。仅当产品图像置于表面时才出现层次感（单一柔和 `rgba(0, 0, 0, 0.22) 3px 5px 30px` 投影提供视觉重量）。最终效果更像博物馆画廊：墙面消失，展品接管一切。

商店和购物界面保留相同底盘但切换模式。产品配置器（iPhone 17 Pro、配件网格）引入紧凑的白色功能卡片网格，`{rounded.lg}`（18px）圆角配细边框，搭配常驻的细条子导航。环境页面更暗、更具编辑感。五个界面共享同一套字体系统、间距节奏和单一蓝色强调色——同一种设计语言以不同音量表达。

**核心特征：**
- 摄影优先呈现；UI 退隐，让产品发声。
- 通栏磁贴分区交替：白/羊皮纸色 ↔ 近黑色，颜色变化本身充当分区分隔。
- 单一蓝色强调色（`{colors.primary}` — #0066cc）承载所有交互元素。不存在第二种品牌色。
- 两种按钮语法：蓝色小胶囊 CTA（`{rounded.pill}`）和紧凑功能矩形按钮（`{rounded.sm}`）。
- SF Pro Display + SF Pro Text——展示尺寸使用负字距，营造标志性"Apple 紧凑"标题感。
- 极轻柔的层次感仅在产品图像需要呼吸时使用——整个系统仅一个投影。
- 紧凑双行导航：纤细的 `{component.global-nav}` + 产品专属 `{component.sub-nav-frosted}`，右侧常驻主 CTA。
- 跨页面分区节奏：浅色主视觉 → 深色产品磁贴 → 浅色功能磁贴 → 深色磁贴 → 羊皮纸色页脚——可预测的脉动。

## 颜色

> **分析源页面：** 首页、环境页、商店、iPhone 17 Pro 购买页、配件索引页。五个界面的颜色系统完全一致；仅表面模式配比不同。

### 品牌与强调色
- **Action Blue**（`{colors.primary}` — #0066cc）：唯一的品牌级交互色。所有文本链接、所有蓝色胶囊 CTA（"了解更多"、"购买"）以及焦点环的根源。这是 Apple 安静但通用的"点击我"信号。按下状态通过 active 缩放变换而非色值变化来呈现稍暗的变体。
- **Focus Blue**（`{colors.primary-focus}` — #0071e3）：Action Blue 的稍亮兄弟色，专用于按钮的键盘焦点环（`outline: 2px solid`）。
- **Sky Link Blue**（`{colors.primary-on-dark}` — #2997ff）：更亮的蓝色，用于深色表面上的正文内链接和内联标注，因为 Action Blue 在磁贴背景上会消失。

### 表面
- **纯白**（`{colors.canvas}` — #ffffff）：主导画布。内容、功能卡片、商店磁贴、配置器网格。
- **羊皮纸色**（`{colors.canvas-parchment}` — #f5f5f7）：标志性 Apple 米白色。用于交替浅色磁贴、页脚区域以及商店功能区的默认页面画布。与白色差异刚好足以创造节奏。
- **珍珠按钮色**（`{colors.surface-pearl}` — #fafafc）：近白色，用作次级"幽灵"按钮的填充——比羊皮纸色画布更浅，使按钮在 `{colors.canvas-parchment}` 上仍读作按钮。
- **近黑磁贴 1**（`{colors.surface-tile-1}` — #272729）：首页产品网格的主要深色磁贴表面。
- **近黑磁贴 2**（`{colors.surface-tile-2}` — #2a2a2c）：微亮一档——用于深色磁贴紧邻磁贴 1 上方或下方时创造最细微的分隔。
- **近黑磁贴 3**（`{colors.surface-tile-3}` — #252527）：微暗一档——用于堆叠底部及嵌入视频/播放器框架。
- **纯黑**（`{colors.surface-black}` — #000000）：保留给真正的虚空——视频播放器背景、通栏摄影叠加层、全局导航栏背景。
- **半透明芯片灰**（`{colors.surface-chip-translucent}` — #d2d2d7）：摄影上方圆形控制按钮所用半透明灰色芯片的基础色值。生产中约以 64% 透明度应用为 `rgba(210, 210, 215, 0.64)`。

### 文本
- **近黑墨色**（`{colors.ink}` — #1d1d1f）：每个标题、每段正文以及深色功能按钮填充的声线。选用它而非纯黑，让页面保持摄影感而非印刷感。
- **正文**（`{colors.body}` — #1d1d1f）：与墨色同色值——Apple 在浅色表面上对所有文本使用同一种近黑色调。
- **深色表面正文**（`{colors.body-on-dark}` — #ffffff）：深色磁贴及全局导航栏上的所有文本。
- **柔和正文**（`{colors.body-muted}` — #cccccc）：深色磁贴上的次级文案，纯白会过于刺眼。
- **墨色柔和 80**（`{colors.ink-muted-80}` — #333333）：白色珍珠按钮表面上的正文——比纯黑稍柔和。
- **墨色柔和 48**（`{colors.ink-muted-48}` — #7a7a7a）：禁用按钮文本和法律细则。

### 细线与边框
- **柔和分隔线**（`{colors.divider-soft}` — #f0f0f0）：次级按钮上的"边框"色调——作为环形阴影而非硬线。生产中常以 `rgba(0, 0, 0, 0.04)` 应用。
- **细线**（`{colors.hairline}` — #e0e0e0）：商店功能卡片和配置器芯片上的 1px 细线边框。

### 品牌渐变
**无装饰性渐变。** 产品摄影（iPhone 17 Pro 摄像头模组、Apple Watch 表带、AirPods 反射）上的氛围深度是图像固有的，而非 CSS 渐变叠加。环境页主视觉使用摄影氛围（黎明山景），但未定义渐变令牌。Apple 是罕见的零渐变设计令牌的奢侈品牌网站。

## 字体

### 字体族
- **展示**：`SF Pro Display, system-ui, -apple-system, sans-serif`——Apple 专有展示字体，针对 ≥ 19px 尺寸优化。定义每个标题的声线。
- **正文 / UI**：`SF Pro Text, system-ui, -apple-system, sans-serif`——文本优化变体，用于 20px 以下的正文、说明文字、按钮和链接。
- **OpenType