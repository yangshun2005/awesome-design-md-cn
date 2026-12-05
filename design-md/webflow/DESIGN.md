---
version: alpha
name: Webflow-Inspired-design-analysis
description: 对 Webflow 设计语言的灵感解读——Webflow 是一个可视化 Web 开发平台，其界面以深近黑 `#080808` 主色对比大面积白色画布，并以五色强调系统（紫 / 粉 / 蓝 / 橙 / 绿）点缀，对应品牌的产品品类，同时以专有的 WF Visual Sans 字体家族为锚点，采用克制的 500 / 600 字重与负字距。

colors:
  primary: "#080808"
  on-primary: "#ffffff"
  ink: "#080808"
  ink-strong: "#222222"
  body: "#363636"
  body-mid: "#5a5a5a"
  mute: "#898989"
  mute-soft: "#ababab"
  hairline: "#d8d8d8"
  canvas: "#ffffff"
  accent-purple: "#7a3dff"
  accent-pink: "#ed52cb"
  accent-blue: "#3b89ff"
  accent-blue-deep: "#006acc"
  accent-blue-info: "#146ef5"
  accent-orange: "#ff6b00"
  accent-green: "#00d722"
  accent-yellow: "#ffae13"
  accent-red: "#ee1d36"

typography:
  display-xxl:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, -apple-system, sans-serif
    fontSize: 80px
    fontWeight: 600
    lineHeight: 83.2px
    letterSpacing: -0.8px
  display-xl:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, -apple-system, sans-serif
    fontSize: 56px
    fontWeight: 600
    lineHeight: 58.24px
  display-lg:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, -apple-system, sans-serif
    fontSize: 44.8px
    fontWeight: 600
    lineHeight: 46.6px
  display-md:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, -apple-system, sans-serif
    fontSize: 32px
    fontWeight: 500
    lineHeight: 41.6px
  display-sm:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, -apple-system, sans-serif
    fontSize: 24px
    fontWeight: 500
    lineHeight: 31.2px
  display-xs:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, -apple-system, sans-serif
    fontSize: 20px
    fontWeight: 500
    lineHeight: 28px
  eyebrow-uppercase:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, -apple-system, sans-serif
    fontSize: 15px
    fontWeight: 500
    lineHeight: 19.5px
    letterSpacing: 1.5px
  eyebrow-uppercase-sm:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, -apple-system, sans-serif
    fontSize: 12px
    fontWeight: 500
    lineHeight: 12px
    letterSpacing: 0.6px
  body-lg:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, -apple-system, sans-serif
    fontSize: 28.8px
    fontWeight: 400
    lineHeight: 46.08px
    letterSpacing: -0.288px
  body-md:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, -apple-system, sans-serif
    fontSize: 16px
    fontWeight: 400
    lineHeight: 25.6px
    letterSpacing: -0.16px
  body-md-strong:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, -apple-system, sans-serif
    fontSize: 16px
    fontWeight: 500
    lineHeight: 25.6px
    letterSpacing: -0.16px
  body-sm:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, -apple-system, sans-serif
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22.4px
  body-sm-strong:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, -apple-system, sans-serif
    fontSize: 14px
    fontWeight: 500
    lineHeight: 22.4px
  caption:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, -apple-system, sans-serif
    fontSize: 12.8px
    fontWeight: 550
    lineHeight: 15.36px
  caption-mono:
    fontFamily: WFVisualSans-Mono, Inconsolata, ui-monospace, SFMono-Regular, Menlo, monospace
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
  button-md:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, -apple-system, sans-serif
    fontSize: 16px
    fontWeight: 500
    lineHeight: 25.6px
    letterSpacing: -0.16px

rounded:
  none: 0px
  xs: 2px
  sm: 4px
  md: 8px
  full: 9999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 20px
  2xl: 24px
  3xl: 32px

components:
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-strong}"
    padding: "{spacing.lg} {spacing.3xl}"
  nav-link:
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-strong}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md} {spacing.xl}"
  button-secondary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md} {spacing.xl}"
  button-text-arrow:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    padding: "{spacing.xl} 0"
  button-icon-circular:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    padding: "{spacing.sm}"
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md} {spacing.lg}"
  badge-info:
    backgroundColor: "{colors.accent-blue-info}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs} {spacing.sm}"
  badge-info-soft:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.accent-blue-info}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs} {spacing.sm}"
  card-feature:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  card-feature-dark:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  card-pricing:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  hero-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-xxl}"
    padding: "{spacing.3xl} {spacing.3xl}"
  hero-band-dark:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.display-xxl}"
    padding: "{spacing.3xl} {spacing.3xl}"
  content-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-lg}"
    padding: "{spacing.3xl} {spacing.3xl}"
  category-card-purple:
    backgroundColor: "{colors.accent-purple}"
    textColor: "{colors.on-primary}"
    typography: "{typography.display-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  category-card-blue:
    backgroundColor: "{colors.accent-blue}"
    textColor: "{colors.on-primary}"
    typography: "{typography.display-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  category-card-orange:
    backgroundColor: "{colors.accent-orange}"
    textColor: "{colors.on-primary}"
    typography: "{typography.display-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  category-card-green:
    backgroundColor: "{colors.accent-green}"
    textColor: "{colors.primary}"
    typography: "{typography.display-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  category-card-pink:
    backgroundColor: "{colors.accent-pink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.display-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body-mid}"
    typography: "{typography.body-sm}"
    padding: "{spacing.3xl} {spacing.3xl}"

  # ─── Examples (illustrative) — auto-derived; resolve any TO_FILL markers below ───
  ex-pricing-tier:
    description: "默认定价层级卡片。复用功能卡片外观，搭配品牌 canvas-soft 表面。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  ex-pricing-tier-featured:
    description: "精选/高亮层级——极性翻转表面（浅色模式下深色填充 + 浅色文字，深色模式下浅色填充 + 深色文字）。"
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  ex-product-selector:
    description: "包含内容摘要卡片——为 SaaS / B2B 垂直领域重新设计（并非字面意义上的产品画廊）。"
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  ex-cart-drawer:
    description: "订阅摘要——为 SaaS / B2B 重新设计（按附加项列出明细，并非字面意义上的购物车）。"
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.2xl}"
    item-divider: "{colors.hairline}"
  ex-app-shell-row:
    description: "App Shell 示例中的侧边栏导航行。激活状态使用品牌主色作为指示器。"
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md} {spacing.lg}"
  ex-data-table-cell:
    description: "默认数据表 th + td 外观。表头使用等宽大写 eyebrow 字体；正文使用 body-sm。"
    headerBackground: "{colors.canvas}"
    headerTypography: "{typography.caption}"
    bodyTypography: "{typography.body-sm}"
    cellPadding: "{spacing.md} {spacing.lg}"
    rowBorder: "{colors.hairline}"
  ex-auth-form-card:
    description: "登录 / 注册卡片。复用功能卡片外观，内部使用文本输入基础组件。"
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  ex-modal-card:
    description: "模态对话框表面——与功能卡片相同的外观，搭配更高阴影。"
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  ex-empty-state-card:
    description: "空状态插图框架。"
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
    captionTypography: "{typography.body-md}"
  ex-toast:
    description: "Toast 通知表面——功能卡片形状 + 中等阴影。"
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.md} {spacing.lg}"
    typography: "{typography.body-sm}"

---


## 概述

Webflow 将自身定位为可视化 Web 开发平台——其营销界面读起来像一款自信的专业产品，而非科技初创公司。默认页面是大面积白色画布（`{colors.canvas}`），以深近黑 `{colors.primary}`（`#080808`）用于品牌主 CTA、字体和墨色。围绕这一克制的主色，品牌叠加了五色强调系统——`{colors.accent-purple}` `#7a3dff`、`{colors.accent-pink}` `#ed52cb`、`{colors.accent-blue}` `#3b89ff`、`{colors.accent-orange}` `#ff6b00`、`{colors.accent-green}` `#00d722`——每种颜色对应平台的一个产品品类（设计、CMS、托管、电商等）。这些强调色以整卡填充的形式出现在产品品类网格中，而非按钮颜色；品牌主 CTA 始终保持近黑色。

字体承载第二决定性的声音。专有的 `WF Visual Sans Variable` 字体家族以 500 / 600 字重承载所有展示、正文和标签角色——品牌从不重于半粗体，从不轻于常规体。主视觉展示为 80 px / 字重 600 / `-0.8 px` 字距——自信但不喧哗。15 px 字重 500、`1.5 px` 正字距的大写 eyebrow 标记每个区块标题。

形状系统克制。按钮采用紧凑的 `{rounded.sm}` 4 px 圆角——既非胶囊也非方形；品牌读起来像工程化产品。卡片升级到 `{rounded.md}` 8 px。胶囊形（`{rounded.full}` 9999 px）仅保留给圆形图标容器。精选卡片上的分层投影增加适度层次感，但从不显得材质沉重。

**关键特征：**
- 双色转化层级——`{colors.primary}` 近黑色用于每个主 CTA，白色配细线边框用于每个次级 CTA。彩色强调色用作品类卡片的整面填充，从不作为按钮背景。
- 品牌的标志是**五色品类调色板**：紫 / 粉 / 蓝 / 橙 / 绿，每种对应一个产品表面。以全饱和度用作卡片填充。
- 主视觉字体为 80 px 字重 600，`-0.8 px` 字距——克制、自信，从不广告牌式喧哗。
- WF Visual Sans Variable 是唯一字体家族；品牌不为正文 / 展示使用单独的无衬线字体。WFVisualSans-Mono / Inconsolata 仅用于技术说明文字。
- 紧凑的 `{rounded.sm}` 4 px 按钮几何；卡片为 `{rounded.md}` 8 px。品牌从不使用胶囊形 CTA。
- 精选卡片上的分层多偏移投影——品牌唯一的层次感线索。

## 颜色

### 品牌与强调色
- **墨黑**（`{colors.primary}` — `#080808`）：品牌的主转化色。每个主 CTA、每个标题、每个字标。比纯黑更深，读起来像品牌色。
- **强调紫**（`{colors.accent-purple}` — `#7a3dff`）：五色品类强调色之一——用于设计 / 构建产品表面。
- **强调粉**（`{colors.accent-pink}` — `#ed52cb`）：品红强调色——用于动画 / 交互产品表面。
- **强调蓝**（`{colors.accent-blue}` — `#3b89ff`）：明亮青蓝——用于 SEO / 分析产品表面。
- **深强调蓝**（`{colors.accent-blue-deep}` — `#006acc`）：用于强调链接的更深蓝色。
- **信息强调蓝**（`{colors.accent-blue-info}` — `#146ef5`）：信息徽章蓝色。
- **强调橙**（`{colors.accent-orange}` — `#ff6b00`）：用于托管 / 基础设施产品表面。
- **强调绿**（`{colors.accent-green}` — `#00d722`）：用于电商 / 状态成功表面。
- **强调黄**（`{colors.accent-yellow}` — `#ffae13`）：用于警告 / 协作产品表面。
- **强调红**（`{colors.accent-red}` — `#ee1d36`）：用于错误 / 破坏性状态。

### 表面
- **画布**（`{colors.canvas}` — `#ffffff`）：默认页面背景。
- **细线**（`{colors.hairline}` — `#d8d8d8`）：1 px 实线边框——输入框边框、卡片外观、分割线。

### 文本
- **墨色**（`{colors.ink}` — `#080808`）：默认文本和标题