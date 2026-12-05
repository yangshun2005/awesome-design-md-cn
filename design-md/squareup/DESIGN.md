---
version: "DESIGN.md Pro"
name: Square Inspired
analyzedBy: getdesign.md
license: "getdesign.md License — https://getdesign.md/license"
# 第三方分析，与 Square 无关联。复制或分享本文件时请保留 analyzedBy 和 license 行。
description: 对 Square 设计语言的启发式解读——一个以人为本的商业平台，将定制高对比度展示衬线体与自信的几何无衬线字体搭配，以 Square Blue（#006aff）胶囊形 CTA 为锚点，交替使用以摄影为主的 hero 画布和清爽的白色功能区块。

colors:
  primary: "#006aff"
  primary-pressed: "#0055cc"
  primary-soft: "#4a95ff"
  ink: "#1a1a1a"
  ink-deep: "#000000"
  on-primary: "#ffffff"
  canvas: "#ffffff"
  surface-inverse: "#000000"
  ash: "#333333"
  mute: "#707070"
  stone: "#999999"
  hairline: "#cccccc"
  link-muted: "#bbbbbb"
  accent-rose: "#c14f70"
  accent-plum: "#a1499c"
  accent-red: "#df3320"
  success: "#00b23b"
  success-bright: "#0bb634"
  error: "#cc0023"

typography:
  hero-serif:
    fontFamily: Exact Block
    fontSize: 81px
    fontWeight: 400
    lineHeight: 1.00
    letterSpacing: -2.916px
    fontFeature: "calt, clig, dlig, hlig, liga"
  hero-serif-md:
    fontFamily: Exact Block
    fontSize: 56px
    fontWeight: 500
    lineHeight: 1.00
    letterSpacing: -1.68px
  display-serif-lg:
    fontFamily: Exact Block
    fontSize: 72px
    fontWeight: 400
    lineHeight: 1.00
    letterSpacing: -2.88px
    fontFeature: "calt, clig, dlig, hlig, liga"
  display-serif-md:
    fontFamily: Exact Block
    fontSize: 40px
    fontWeight: 400
    lineHeight: 1.13
    letterSpacing: -0.8px
    fontFeature: "calt, clig, dlig, hlig, liga"
  display-sans:
    fontFamily: Square Sans Display VF
    fontSize: 64px
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: -0.5px
    fontFeature: "calt, clig, dlig, hlig, liga"
  heading-lg:
    fontFamily: Square Sans Text VF
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.20
    letterSpacing: -0.24px
    fontFeature: "calt, clig, dlig, hlig, liga"
  heading-md:
    fontFamily: Square Sans Text VF
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.20
    letterSpacing: -0.2px
    fontFeature: "calt, clig, dlig, hlig, liga"
  heading-sm:
    fontFamily: Square Sans Text VF
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.75
  body-lg:
    fontFamily: Square Sans Text VF
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.50
  body-md:
    fontFamily: Square Sans Text VF
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.50
  body-md-strong:
    fontFamily: Square Sans Text VF
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.50
  button-lg:
    fontFamily: Square Sans Text VF
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.50
  button-md:
    fontFamily: Square Sans Text VF
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.50
  button-sm:
    fontFamily: Square Sans Text VF
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.50
  caption:
    fontFamily: Square Sans Text VF
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.50
  caption-strong:
    fontFamily: Square Sans Text VF
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.50
  caption-xs:
    fontFamily: Square Sans Text VF
    fontSize: 10px
    fontWeight: 500
    lineHeight: 1.00
  mono-caps-eyebrow:
    fontFamily: Cash Sans Mono
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.50
    letterSpacing: 1.4px
    textTransform: uppercase

rounded:
  xs: 4px
  sm: 5px
  md: 6px
  lg: 10px
  xl: 20px
  pill: 50px
  full: 9999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 20px
  xxl: 30px
  xxxl: 40px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
  button-primary-pressed:
    backgroundColor: "{colors.primary-pressed}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
  button-primary-dark:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
  button-secondary-outline:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.primary}"
    borderWidth: 2px
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
    padding: 10px
  button-secondary-on-photo:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
  button-disabled:
    backgroundColor: "{colors.hairline}"
    textColor: "{colors.stone}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
  text-input:
    backgroundColor: "{colors.surface-inverse}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 12px 16px
  text-input-focused:
    backgroundColor: "{colors.surface-inverse}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 12px 16px
    outlineColor: "rgba(0, 106, 255, 0.5)"
    outlineWidth: 2px
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md-strong}"
    borderColor: "{colors.hairline}"
  nav-link:
    textColor: "{colors.ink}"
    typography: "{typography.body-md-strong}"
  pricing-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xl}"
    captionTypography: "{typography.caption}"
    headlineTypography: "{typography.heading-lg}"
  pricing-card-featured:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.primary}"
    borderWidth: 2px
    rounded: "{rounded.xl}"
    captionTypography: "{typography.caption}"
    headlineTypography: "{typography.heading-lg}"
  feature-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    headlineTypography: "{typography.heading-lg}"
    bodyTypography: "{typography.body-md}"
  product-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    captionTypography: "{typography.caption-strong}"
    bodyTypography: "{typography.body-md}"
  product-image-frame:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
  faq-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-lg}"
    borderColor: "{colors.hairline}"
  email-signup-pill-input:
    backgroundColor: "{colors.surface-inverse}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 12px 16px
  footer:
    backgroundColor: "{colors.ink-deep}"
    textColor: "{colors.on-primary}"
    captionTypography: "{typography.caption}"
    linkTypography: "{typography.body-md}"
  footer-link-muted:
    textColor: "{colors.link-muted}"
    typography: "{typography.body-md}"
  hero-photo-overlay:
    backgroundColor: "{colors.surface-inverse}"
    textColor: "{colors.on-primary}"
    headlineTypography: "{typography.hero-serif}"
  hero-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    headlineTypography: "{typography.display-serif-lg}"
  category-pill-link:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.caption-strong}"
    rounded: "{rounded.pill}"

  # ─── 示例（说明性）— 自动派生 ───
  ex-pricing-tier:
    description: "默认定价层级卡片。复用 pricing-card 外观，白色画布加功能清单。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xxxl}"
  ex-pricing-tier-featured:
    description: "推荐层级——Square Blue 边框，在相邻白色层级中突出推荐方案。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.primary}"
    borderWidth: 2px
    rounded: "{rounded.xl}"
    padding: "{spacing.xxxl}"
  ex-product-selector:
    description: "SaaS 方案的 What's Included 摘要卡片外观——复用 pricing-card 表面。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
  ex-cart-drawer:
    description: "订阅摘要卡片——Your plan 行项目，细线分隔，白色表面。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xxl}"
    item-divider: "{colors.hairline}"
  ex-app-shell-row:
    description: "App Shell 示例中的侧边栏导航行。激活状态使用 Square Blue 作为指示器。"
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.md}"
    padding: "{spacing.md} {spacing.lg}"
  ex-data-table-cell:
    description: "默认数据表 th + td 外观。表头使用等宽大写 eyebrow 字体；正文使用 body-md。"
    headerBackground: "{colors.canvas}"
    headerTypography: "{typography.mono-caps-eyebrow}"
    bodyTypography: "{typography.body-md}"
    cellPadding: "{spacing.md} {spacing.lg}"
    rowBorder: "{colors.hairline}"
  ex-auth-form-card:
    description: "登录/注册卡片。复用 pricing-card 外观，内部使用 text-input 基础组件。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xxxl}"
  ex-modal-card:
    description: "模态对话框表面——与 pricing-card 相同外观，细线边框分隔。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xxxl}"
  ex-empty-state-card:
    description: "白色画布表面上的空状态插图框架。"
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xxxl}"
    captionTypography: "{typography.body-md}"
  ex-toast:
    description: "Toast 通知表面——深墨色上的柔和圆角卡片。"
    backgroundColor: "{colors.surface-inverse}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.lg}"
    padding: "{spacing.md} {spacing.xl}"
    typography: "{typography.body-md-strong}"

---


## 概述

Square 的设计语言是一套以人为本的商业系统，将支付软件当作编辑式产品设计来对待——高对比度的展示衬线体标题叠加在真实商户（咖啡吧、餐厅、零售柜台）的照片之上，由清爽的白色功能区块打断，并以深墨黑色页脚收尾。标志性手法是一款名为 **Exact Block** 的定制衬线体，以极大字号搭配紧凑字距（`{typography.hero-serif}`——81 px，−2.92 px 字距）渲染在 hero 照片之上；这种字体上的自信正是 Square 区别于通用 SaaS 极简主义的关键。hero 以下的所有内容回归几何无衬线体（**Square Sans Display VF** 和 **Square Sans Text VF**），用于产品名称、正文和 UI 外观。

色彩叙事刻意克制。系统中恰好有**一种品牌操作色**——`{colors.primary}`（Square Blue，`#006aff`）——它以胶囊形 CTA 出现在每个页面上。品牌从不使用第二种强调色来强调；而是改变 CTA 所处的*背景*（照片上的白色胶囊、奶油色上的白色胶囊、白色上的蓝色胶囊），使操作色在各种表面模式下保持一致。辅助强调色（`{colors.accent-rose}`、`{colors.accent-plum}`、`{colors.accent-red}`、`{colors.success}`）存在于系统中，但仅用于状态、插图和偶尔的产品标签——绝不用于主按钮。

页面节奏遵循刻意的三色调交替：**以摄影为主的 hero**（全出血商户照片配衬线体叠加）、**白色功能表面**（三列卡片网格、对比表、FAQ），以及**深黑色 CTA + 页脚区块**，采用反转极性（白色文字、深色输入框、蓝色胶囊提交按钮）。深色页脚很厚重——多列链接、社交行、法律信息堆叠——作为视觉锚点，稳住原本轻盈的页面。

**关键特征：**

- **单一强调色商业 CTA**——`{colors.primary}`（#006aff）Square Blue 是唯一的主操作色；表面极性（浅色或深色）会变化，但强调色不变。
- **编辑式展示衬线体**——`{typography.hero-serif}`（Exact Block，81 px，−2.92 px 字距）是品牌的标志；它出现在首页风格页面的 hero 中，宣告"有品味的商业平台"。
- **所有主操作采用胶囊几何**——`{rounded.pill}`（50 px）应用于 `button-primary`、`button-primary-dark` 和 `button-secondary-on-photo`，形成可识别的形状语言；更锐利的 `{rounded.sm}`（5 px）保留给 `button-secondary-outline` 的"Buy"变体。
- **以摄影为主的 hero 画布**——全出血商户照片将品牌扎根于实体商业；衬线体标题直接叠加在照片上，无遮罩卡片。
- **反转深色输入框**——`text-input` 使用 `{colors.surface-inverse}`（#000000）背景配白色文字和 `{rounded.lg}`（10 px）圆角；系统在深色邮件订阅带上使用深色输入框，而非传统的浅色填充。
- **深黑色页脚区块**——页脚为 `{colors.ink-deep}`（#000000），链接文字为 `{colors.link-muted}`，提供厚重的视觉标点，为每个页面收尾。
- **色块页面节奏**——页面循环：照片 hero → 白色功能表面 → 对比/定价网格 → 深黑色 CTA + 页脚。推荐定价层级以 `{colors.primary}` 边框而非着色填充来突出自身，保持表面调色板纯净。

## 色彩

> **分析的源页面：** 首页、restaurants/coffee-shop、硬件（概览 + Register + Contactless Chip Reader）和定价页。

### 品牌与强调色

- **Square Blue**（`{colors.primary}` — #006aff）：唯一的主操作色。出现在全站每个"Get started"胶囊按钮上、硬件产品的"Buy"CTA 上，以及 `text-input-focused` 的聚焦轮廓色（50% 透明度）。仅保留给主操作——绝不用于装饰。
- **Blue Pressed**（`{colors.primary-pressed}` — #0055cc）：主胶囊按钮激活/按下状态的深色变体。
- **Blue Soft**（`{colors.primary-soft}` — #4a95ff）：较浅的色调，用于激活指示器和深色背景上的超链接。
- **Accent Rose**（`{colors.accent-rose}` — #c14f70）：保留给插图和装饰性产品标签；不用于操作。
- **Accent Plum**（`{colors.accent-plum}` — #a1499c）：与 accent-rose 角色