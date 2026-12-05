---
version: alpha
name: NerdWallet 分析
description: 对 NerdWallet 设计语言的分析——这是一个个人理财比较平台，几乎完全由一种深绿色及其下方的一整套薄荷绿构成。编辑类页面以绿色渐变带开场，随后转入近乎纯白的区域，密集的比较表格在此承担实际工作。圆角近乎直角，阴影几乎不存在，整个系统用细线和浅薄荷色底纹而非高度来分隔内容。

colors:
  primary: "#008254"
  primary-deep: "#006642"
  forest: "#00482f"
  on-primary: "#ffffff"
  lime-hero: "#9ae600"
  lime-panel: "#e8fdac"
  lime-accent: "#ddfa88"
  lime-ribbon: "#a8ea4c"
  logo-lime: "#8dc63f"
  canvas: "#ffffff"
  canvas-soft: "#f7f7f7"
  mint-50: "#effcf8"
  mint-100: "#e3faf2"
  mint-200: "#b7ecda"
  hairline: "#ebebec"
  hairline-strong: "#d8d9da"
  ink: "#000000"
  body: "#3d4045"
  muted: "#64666a"
  faint: "#b1b3b5"
  link: "#005fb9"
  info: "#4b99e6"
  error: "#de2828"

typography:
  display-xl:
    fontFamily: Gotham
    fontSize: 52px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: 0
  display-lg:
    fontFamily: GothamDisplay
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0
  heading-1:
    fontFamily: GothamDisplay
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0
  heading-2:
    fontFamily: Gotham
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: 0
  heading-3:
    fontFamily: GothamDisplay
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: 0
  heading-4:
    fontFamily: Gotham
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0
  stat-value:
    fontFamily: Gotham
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0
  body-lg:
    fontFamily: Gotham
    fontSize: 18px
    fontWeight: 300
    lineHeight: 1.5
    letterSpacing: 0
  body-md:
    fontFamily: Gotham
    fontSize: 16px
    fontWeight: 300
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: Gotham
    fontSize: 14px
    fontWeight: 300
    lineHeight: 1.5
    letterSpacing: 0
  ui-label:
    fontFamily: Gotham
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0
  ui-sm:
    fontFamily: Gotham
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0
  caption:
    fontFamily: Gotham
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0
  eyebrow:
    fontFamily: Gotham
    fontSize: 12px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0
  micro:
    fontFamily: Gotham
    fontSize: 11px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0

rounded:
  none: 0px
  xxs: 1px
  xs: 2px
  sm: 4px
  md: 6px
  lg: 8px
  xl: 10px
  xxl: 12px
  xxxl: 16px
  tooltip: 20px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 20px
  xl: 24px
  xxl: 32px
  section: 40px

components:
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.ui-label}"

  logo-wordmark:
    textColor: "{colors.primary}"
    typography: "{typography.heading-4}"

  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui-label}"
    rounded: "{rounded.xs}"
    padding: "{spacing.md}"

  button-secondary:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.primary}"
    typography: "{typography.ui-label}"
    rounded: "{rounded.xs}"
    padding: "{spacing.md}"

  button-outline:
    textColor: "{colors.primary}"
    typography: "{typography.ui-label}"
    rounded: "{rounded.lg}"
    padding: "8px 16px"
    borderColor: "{colors.hairline-strong}"

  text-input:
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"

  hero-band:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"

  breadcrumb:
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"

  editorial-badge:
    textColor: "{colors.lime-panel}"
    typography: "{typography.micro}"

  expert-tip-panel:
    backgroundColor: "{colors.lime-panel}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"

  stat-block-dark:
    backgroundColor: "{colors.primary-deep}"
    textColor: "{colors.on-primary}"
    typography: "{typography.stat-value}"
    rounded: "{rounded.lg}"

  stat-chip-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.muted}"
    typography: "{typography.caption}"
    rounded: "{rounded.lg}"

  product-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    borderColor: "{colors.hairline-strong}"

  category-tile:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.xxl}"

  section-panel-mint:
    backgroundColor: "{colors.mint-50}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xxxl}"

  media-frame-mint:
    backgroundColor: "{colors.mint-100}"
    rounded: "{rounded.xxxl}"

  award-ribbon-pill:
    backgroundColor: "{colors.mint-100}"
    textColor: "{colors.primary}"
    typography: "{typography.eyebrow}"
    rounded: "{rounded.none}"

  icon-circle-active:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"

  icon-circle-inactive:
    backgroundColor: "{colors.mint-50}"
    textColor: "{colors.primary}"
    rounded: "{rounded.full}"

  comparison-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"

  spec-cell:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.caption}"

  accordion-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.ui-label}"
    rounded: "{rounded.lg}"

  link-inline:
    textColor: "{colors.link}"
    typography: "{typography.body-sm}"

  link-green:
    textColor: "{colors.primary}"
    typography: "{typography.body-sm}"

  eyebrow-label:
    textColor: "{colors.muted}"
    typography: "{typography.eyebrow}"

  footer:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"

  rate-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.xxl}"

  badge-compare:
    backgroundColor: "{colors.lime-panel}"
    textColor: "{colors.primary}"
    typography: "{typography.eyebrow}"
    rounded: "{rounded.xl}"

  carousel-control:
    backgroundColor: "{colors.mint-50}"
    textColor: "{colors.primary}"
    rounded: "{rounded.full}"

  marquee-ribbon:
    backgroundColor: "{colors.lime-ribbon}"
    textColor: "{colors.primary}"
    typography: "{typography.ui-label}"

  # ─── 示例（示意） ───
  ex-pricing-tier:
    description: "默认定价层级卡片。复用功能卡片外观，搭配品牌 canvas-soft 表面。"
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-pricing-tier-featured:
    description: "精选/高亮层级——极性翻转表面（浅色模式下深色填充+浅色文字，深色模式下浅色填充+深色文字）。"
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-product-selector:
    description: "包含内容摘要卡片——为 SaaS / B2B 垂直领域重新设计（并非字面意义上的产品画廊）。"
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  ex-cart-drawer:
    description: "订阅摘要——为 SaaS / B2B 重新设计（按附加项列出行项目，并非字面意义上的购物车）。"
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
    item-divider: "{colors.hairline}"
  ex-app-shell-row:
    description: "App Shell 示例中的侧边栏导航行。激活状态使用品牌主色作为指示器。"
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm} {spacing.md}"
  ex-data-table-cell:
    description: "默认数据表格 th + td 外观。表头使用等宽大写 eyebrow 字体；正文使用 body-sm。"
    headerBackground: "{colors.canvas-soft}"
    headerTypography: "{typography.eyebrow}"
    bodyTypography: "{typography.body-sm}"
    cellPadding: "{spacing.sm} {spacing.md}"
    rowBorder: "{colors.hairline}"
  ex-auth-form-card:
    description: "登录/注册卡片。复用功能卡片外观，内部使用文本输入基础组件。"
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-modal-card:
    description: "模态对话框表面——与功能卡片相同的外观，搭配更高阴影。"
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-empty-state-card:
    description: "空状态插图框架。"
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
    captionTypography: "{typography.body-md}"
  ex-toast:
    description: "Toast 通知表面——功能卡片形状 + 中等阴影。"
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.sm} {spacing.lg}"
    typography: "{typography.body-sm}"

---


## 概述

NerdWallet 是一个披着编辑外衣的比较引擎，其设计也反映了这两面。文章页面以一条宽大的 `{colors.primary}` 渐变带开场，承载白色标题、署名行和一组信任徽章——这是品牌唯一提高声量的地方。渐变带以下全部转入 `{colors.canvas}` 和 `{colors.canvas-soft}`，密集的利率表格和产品卡片在此承担实际工作。这种过渡是刻意为之的突兀：一个饱和的绿色矩形，然后是一份非常长、非常安静的文档。

调色板在色相上几乎是单色的。`{colors.primary}` 是一种深云杉绿，填充每个按钮、每个活动标签和每颗评分星，其下方是一整套薄荷绿阶梯——`{colors.mint-50}`、`{colors.mint-100}`、`{colors.mint-200}`——用于铺陈区块面板、图标方块和照片框架。这些薄荷绿承载了巨大的表面积，远超任何强调色，这正是让一页财务表格不至于读起来像电子表格的原因。绿色系之外唯一的颜色是用于行内链接的 `{colors.link}` 和一个用于强调的柠檬绿系。

形状语言才是出人意料之处。对于一个插画如此密集的消费产品，圆角近乎直角：主按钮位于 `{rounded.xs}`——两个像素——卡片很少超过 `{rounded.lg}`。系统基本上没有高度；唯一的阴影是一层非常宽、非常淡的双层叠加。分隔依靠 `{colors.hairline}` 细线和薄荷色填充完成。整体读起来可信且实用，而非柔软。

**关键特征：**
- 一种深绿色 `{colors.primary}` 填充所有页面类型中的每个操作和每个活动状态。
- 三级薄荷绿阶梯（`{colors.mint-50}` → `{colors.mint-100}` → `{colors.mint-200}`）承载系统中最大的表面。
- 按钮近乎直角，位于 `{rounded.xs}`；即使插画风格活泼，形状语言依然紧凑。
- 几乎无阴影——`{colors.hairline}` 细线和薄荷色底纹替代了高度。
- 编辑类页面遵循固定节奏：绿色渐变带 → 白色正文 → 薄荷色标注 → 白色比较表格。
- 柠檬绿系（`{colors.lime-hero}`、`{colors.lime-panel}`、`{colors.lime-accent}`）提供绿色无法提供的强调，因为绿色已用于控件。
- 标题使用纯 `{colors.ink}` 黑色，而非柔化的近黑色。

## 颜色

来源页面：首页、高收益储蓄比较页和最佳信用卡页。

### 品牌与强调色

- **云杉绿**（`{colors.primary}` — #008254）：品牌色。填充 `{button-primary}`、`{icon-circle-active}`、评分星和所有正文内绿色链接，也是编辑类主视觉渐变的基色。按像素量计算，它是系统中使用最多的非中性色。
- **深云杉绿**（`{colors.primary-deep}` — #006642）：`{stat-block-dark}` 的填充色，即位于薄荷色专家提示标注内的深色统计面板。
- **森林绿**（`{colors.forest}` — #00482f）：最深的绿色，用于主视觉渐变最暗处和密集的编辑类外观。
- **标志柠檬绿**（`{colors.logo-lime}` — #8dc63f）：字标前导标记中的柠檬绿。以极小尺寸出现在每个页面上，别处不用。
- **主视觉柠檬绿**（`{colors.lime-hero}` — #9ae600）：在首页主视觉标题中设置品牌名称的鲜艳柠檬绿——一个词，每页一次。
- **面板柠檬绿**（`{colors.lime-panel}` — #e8fdac）：`{expert-tip-panel}` 的填充色，以及绿色带上 `{editorial-badge}` 文字的颜色。
- **强调柠檬绿**（`{colors.lime-accent}` — #ddfa88）：用于比较页高亮标记的更亮柠檬绿。
- **缎带柠檬绿**（`{colors.lime-ribbon}` — #a8ea4c）：`{marquee-ribbon}` 渐变的柠檬绿端——柠檬绿系唯一覆盖大面积的场景。

### 表面

- **画布**（`{colors.canvas}` — #ffffff）：页面、导航栏和每张卡片。
- **柔和画布**（`{colors.canvas-soft}` — #f7f7f7）：长比较页背后的页面底色，以及 `{button-secondary}` 的填充色。在储蓄页上，它承载的面积超过任何其他表面。
- **薄荷 50**（`{colors.mint-50}` — #effcf8）：最浅的底纹，用于 `{section-panel-mint}` 和 `{icon-circle-inactive}`。
- **薄荷 100**（`{colors.mint-100}` — #e3faf2）：深一级，用于 `{media-frame-mint}` 和 `{award-ribbon-pill}`。
- **薄荷 200**（`{colors.mint-200}` — #b7ecda）：最饱和的薄荷绿，保留用于小面积强调填充。
- **细线**（`{colors.hairline}` — #ebebec）：表格行之间和卡片内部的细线。
- **强细线**（`{colors.hairline-strong}` — #d8d9da）：`{product-card}` 和 `{button-outline}`