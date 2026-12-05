---
version: alpha
name: Renault-design-analysis
description: |
  Renault 的网页形象将全新现代化的 Renault 菱形标志（2021 年扁平线条菱形标识）与鲜明的黑白画布、标志性的 Sunlight Yellow 点缀色以及专有的 NouvelR 展示字体搭配在一起。整个系统呈现出自信、以摄影为先的汽车品牌气质——大型主视觉车辆置于中性或氛围感背景之上，方角或几乎不圆角的容器，以及一个克制的小型调色板，其中每个彩色元素都经过刻意安排。瓷砖网格、全出血横幅以及反复出现的"配置器"界面（白色卡片、黄色点缀圆点、中性产品装饰）承载着大众市场经销商的调性，而不越界进入豪华感。

colors:
  primary: "#ffed00"
  primary-deep: "#e6d200"
  on-primary: "#000000"
  ink: "#000000"
  body: "#222222"
  charcoal: "#333333"
  mute: "#666666"
  ash: "#8a8a8a"
  stone: "#c4c4c4"
  on-dark: "#ffffff"
  on-dark-mute: "rgba(255,255,255,0.72)"
  canvas: "#ffffff"
  surface-soft: "#f7f7f7"
  surface-card: "#ffffff"
  surface-dark: "#000000"
  surface-deep: "#111111"
  hairline: "#f2f2f2"
  hairline-strong: "#000000"
  divider-dark: "rgba(255,255,255,0.16)"
  badge-new: "#ffed00"
  link: "#0000ee"
  error: "#be6464"
  warning: "#f0ad4e"
  success: "#8dc572"
  info: "#337ab7"

typography:
  display-xl:
    fontFamily: NouvelR
    fontSize: 56px
    fontWeight: 700
    lineHeight: 0.95
    letterSpacing: 0
  display-lg:
    fontFamily: NouvelR
    fontSize: 40px
    fontWeight: 700
    lineHeight: 0.95
    letterSpacing: 0
  display-md:
    fontFamily: NouvelR
    fontSize: 32px
    fontWeight: 700
    lineHeight: 0.95
    letterSpacing: 0
  heading-lg:
    fontFamily: NouvelR
    fontSize: 24px
    fontWeight: 700
    lineHeight: 0.95
    letterSpacing: 0
  heading-md:
    fontFamily: NouvelR
    fontSize: 20px
    fontWeight: 700
    lineHeight: 0.95
    letterSpacing: 0
  heading-sm:
    fontFamily: NouvelR
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: 0
  subtitle:
    fontFamily: NouvelR
    fontSize: 19.2px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0
  body-lg:
    fontFamily: NouvelR
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-md:
    fontFamily: NouvelR
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  body-sm:
    fontFamily: NouvelR
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.57
    letterSpacing: 0
  button-lg:
    fontFamily: NouvelR
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: 0
  button-md:
    fontFamily: NouvelR
    fontSize: 14.4px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: 0.144px
  button-sm:
    fontFamily: NouvelR
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.13px
  caption:
    fontFamily: NouvelR
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  overline:
    fontFamily: NouvelR
    fontSize: 10px
    fontWeight: 700
    lineHeight: 1.45
    letterSpacing: 0

rounded:
  none: 0px
  xs: 2px
  sm: 3px
  md: 4px
  pill: 46px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 20px
  xl: 24px
  xxl: 32px
  xxxl: 40px
  section: 80px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.xs}"
    padding: 14px 24px
    height: 48px
  button-primary-pressed:
    backgroundColor: "{colors.primary-deep}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.xs}"
  button-secondary-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-md}"
    rounded: "{rounded.xs}"
    padding: 14px 24px
  button-outline-dark:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.xs}"
    padding: 13px 23px
  button-outline-light:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-md}"
    rounded: "{rounded.xs}"
    padding: 13px 23px
  button-pill:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.pill}"
    padding: 8px 16px
    height: 36px
  button-icon-square:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xs}"
    size: 40px
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 12px 16px
    height: 48px
  hero-banner:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.none}"
    padding: 0
  promo-tile-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.heading-lg}"
    rounded: "{rounded.none}"
    padding: 32px
  promo-tile-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.heading-lg}"
    rounded: "{rounded.none}"
    padding: 32px
  promo-tile-yellow:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.heading-lg}"
    rounded: "{rounded.none}"
    padding: 32px
  vehicle-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: 0
  configurator-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 24px 0
  configurator-swatch:
    backgroundColor: "{colors.surface-soft}"
    rounded: "{rounded.full}"
    size: 56px
  badge-new:
    backgroundColor: "{colors.badge-new}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 6px 14px
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.none}"
    height: 60px
  sub-nav-pill:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.pill}"
    padding: 8px 16px
  footer:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 64px 24px
---

## 概述

Renault 的土耳其市场营销页面毫不掩饰地采用高对比度：白色画布用于浏览，黑色画布用于产品叙事，而唯一的 Sunlight Yellow 点缀色（`{colors.primary}` — `#ffed00`）专用于最重要的操作。品牌现代化的扁平菱形标志定下基调——几何感、自信、略带工业风——整个系统也与之呼应。方角占主导，细线边框很少见，层次感通过色块而非阴影来表达。

字体是单一化的。网站上所有文本均使用 **NouvelR**——Renault 专有的展示字体家族，在展示尺寸下强烈偏好字重 700（配合紧凑的 `lineHeight: 0.95`），正文则使用字重 400。没有辅助衬线体、没有装饰性斜体、没有手写体——这种克制本身就是标志。

页面节奏在三种表面模式之间循环：**白色目录模式**用于列表和配置器（`{colors.canvas}` 搭配细如发丝的 `{colors.hairline}` 分隔线），**黑色叙事模式**用于主视觉区域、生活方式图像和活动页面的下半部分，以及短暂的**黄色点缀时刻**（`{colors.primary}` 瓷砖、"NEW" 徽章、R5 标志性黄色车漆照片），为原本中性的调色板增添节奏。

**关键特征：**
- 双色画布系统——`{colors.canvas}`（白色）用于浏览，`{colors.surface-dark}`（黑色）用于叙事——以全出血色带切换，而非微妙的渐变过渡。
- 单一品牌点缀色——`{colors.primary}` Sunlight Yellow——少量用于主 CTA、"NEW" 徽章、R5 主视觉摄影和配置器圆点指示器。
- **NouvelR 无处不在**，`{typography.display-xl}` 标题为 56px / 字重 700 / `lineHeight: 0.95`，使压缩的多行标题整齐堆叠。
- 方形几何：按钮使用 `{rounded.xs}`（2px），瓷砖和产品卡片使用 `{rounded.none}`，`{rounded.pill}` 专用于子导航标签和装饰性徽章。
- 摄影优先的产品瓷砖——车辆照片全出血置于中性卡片内，文案堆叠在下方而非叠加其上。
- 页面级节奏循环为白色 → 黑色 → 黄色点缀 → 黑色，文字标识和页脚始终以 `{colors.surface-dark}` 收尾。

## 颜色

### 品牌与点缀色
- **Sunlight Yellow**（`{colors.primary}` — `#ffed00`）：品牌点缀色。专用于主 CTA、"NEW" / "yeni" 徽章、配置器圆点指示器和全出血促销瓷砖。绝不用于装饰。
- **Sunlight Yellow 按下态**（`{colors.primary-deep}` — `#e6d200`）：`{colors.primary}` 按钮和瓷砖的激活/按下状态。
- **On-Primary**（`{colors.on-primary}` — `#000000`）：`{colors.primary}` 表面上的标签颜色。黄色始终搭配黑色文字——绝不用白色。

### 表面
- **Canvas**（`{colors.canvas}` — `#ffffff`）：默认页面背景和卡片表面。
- **Surface Soft**（`{colors.surface-soft}` — `#f7f7f7`）：用于分组配置器行和非活动表单字段的微妙层次提升。
- **Surface Dark**（`{colors.surface-dark}` — `#000000`）：替代画布，用于主视觉色带、页脚和全出血叙事区域。
- **Surface Deep**（`{colors.surface-deep}` — `#111111`）：`{colors.surface-dark}` 区域内提升一级的层次，用于内嵌卡片和表单面板。
- **Hairline**（`{colors.hairline}` — `#f2f2f2`）：白色表面上行与行之间的柔和 1px 分隔线。
- **Hairline Strong**（`{colors.hairline-strong}` — `#000000`）：白色表面上的全强度分隔线，以及所有卡片/按钮轮廓线。
- **Divider Dark**（`{colors.divider-dark}` — `rgba(255,255,255,0.16)`）：`{colors.surface-dark}` 区域内对应的低对比度分隔线。

### 文本
- **Ink**（`{colors.ink}` — `#000000`）：白色表面上的主文本颜色。同一值也用于标志、图标和轮廓边框——黑色是结构性的，而非装饰性的。
- **Body**（`{colors.body}` — `#222222`）：长段落中纯黑显得过重时的次级正文文本。
- **Charcoal**（`{colors.charcoal}` — `#333333`）：说明文字、元数据和小标签。
- **Mute**（`{colors.mute}` — `#666666`）：辅助文本和非活动导航标签。
- **Ash**（`{colors.ash}` — `#8a8a8a`）：占位文本、禁用标签。
- **Stone**（`{colors.stone}` — `#c4c4c4`）：禁用状态前景色。
- **On-Dark**（`{colors.on-dark}` — `#ffffff`）：`{colors.surface-dark}` 表面上的主文本。
- **On-Dark Mute**（`{colors.on-dark-mute}` — `rgba(255,255,255,0.72)`）：深色区域中的次级文本；保持品牌的高对比度感，而无需退而使用中灰色。

### 语义色
- **Error**（`{colors.error}` — `#be6464`）：用于内联表单错误的柔和去饱和红色。明显比典型的纯红错误状态更暖。
- **Warning**（`{colors.warning}` — `#f0ad4e`）：琥珀色警告。
- **Success**（`{colors.success}` — `#8dc572`）：柔和绿色确认。
- **Info**（`{colors.info}` — `#337ab7`）：用于信息标签的去饱和中蓝色。
- **Link**（`{colors.link}` — `#0000ee`）：保留的无样式锚点默认值，用于回退的内联文本链接——生产环境链接继承 `{colors.ink}`，依靠下划线/字重而非颜色来区分。

## 字体排印

### 字体家族

整个系统使用 **NouvelR**——Renault 专有的展示字体家族，应用于导航、标题、正文、说明文字和按钮标签。该家族带有略微几何化、半压缩的个性，具有较高的 x 高度和方形顶点，与菱形标志自然搭配。

当无法获得 NouvelR 授权时，合适的开源替代品包括 **Inter Tight**、**Manrope** 或 **HK Grotesk Semi Condensed**——它们都具有几何感与温度并存的特质，并能干净地适配字重 400 / 600 / 700。将展示尺寸的 `lineHeight` 收紧至约 0.95 以匹配原版；不要放松。

### 层级

| Token | 尺寸 | 字重 | 行高 | 字间距 | 用途 |
|---|---|---|---|---|---|
| `{typography.display-xl}` | 56px | 700 | 0.95 | 0 | 主视觉标题、活动标题（"E-TECH ELEKTRİKLİ"、"REVOLUTION"）。 |
| `{typography.display-lg}` | 40px | 700 | 0.95 | 0 | 次级区域标题。 |
| `{typography.display-md}` | 32px | 700 | 0.95 | 0 | 子页面和配置器面板的页面级 H1。 |
| `{typography.heading-lg}` | 24px | 700 | 0.95 | 0 | 区域标题、卡片标题。 |
| `{typography.heading-md}` | 20px | 700 | 0.95 | 0 | 子区域标题、突出标签。 |
| `{typography.heading-sm}` | 18px | 700 | 1.0 | 0 | 瓷砖标题、列表组标题。 |
| `{typography.subtitle}` | 19.2px | 600 | 1.3 | 0 | 引导段落、主视觉副标题。 |
| `{typography.body-lg}` | 18px | 400 | 1.5 | 0 | 长文正文。 |
| `{typography.body-md}` | 16px | 400 | 1.4 | 0 | 默认正文和表单字段。 |
| `{typography.body-sm}` | 14px | 400 | 1.57 | 0 | 说明文字、元数据。 |
| `{typography.button-lg}` | 16px | 700 | 1.0 | 0 | 主视觉色带中的大型 CTA。 |
| `{typography.button-md}` | 14.4px | 700 | 1.0 | 0.144px | 系统中默认的按钮标签。 |
| `{typography.button-sm}` | 13px | 600 |