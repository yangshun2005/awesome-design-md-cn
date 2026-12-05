---
version: "DESIGN.md Pro"
name: v0 分析
analyzedBy: getdesign.md
license: "getdesign.md License — https://getdesign.md/license"
# 第三方分析，与 v0 无关。复制或分享本文件时请保留 analyzedBy 和 license 行。
description: "对 v0 设计语言的分析——一个近乎单色的产品网站，采用米白画布，首页仅由一个提示框承载，Geist 标题采用紧凑的负字距，每个表面都是白色面板、边缘为极细线条，唯一填充色是近黑色胶囊或方角按钮。"

colors:
  primary: "#171717"
  on-primary: "#ffffff"
  canvas: "#fafafa"
  surface: "#ffffff"
  surface-muted: "#f2f2f2"
  hairline: "#ebebeb"
  hairline-strong: "#e4e4e7"
  input-border: "#c9c9c9"
  ink: "#171717"
  ink-black: "#000000"
  ink-muted: "#4d4d4d"

typography:
  display-xl:
    fontFamily: Geist
    fontSize: 72px
    fontWeight: 600
    lineHeight: 72px
    letterSpacing: -4.32px
  display:
    fontFamily: Geist
    fontSize: 64px
    fontWeight: 450
    lineHeight: 64px
    letterSpacing: -3.84px
  heading-xl:
    fontFamily: Geist
    fontSize: 56px
    fontWeight: 450
    lineHeight: 56px
    letterSpacing: -3.36px
  heading-statement:
    fontFamily: Geist
    fontSize: 48px
    fontWeight: 600
    lineHeight: 56px
    letterSpacing: -2.88px
  heading-lg:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: 600
    lineHeight: 40px
    letterSpacing: -1.28px
  quote:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: 400
    lineHeight: 40px
    letterSpacing: -1.28px
  heading-md:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.96px
  heading-md-book:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: 450
    lineHeight: 32px
    letterSpacing: -0.96px
  card-title:
    fontFamily: Geist
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.4px
  faq-question:
    fontFamily: Geist
    fontSize: 20px
    fontWeight: 400
    lineHeight: 32px
    letterSpacing: 0
  lead:
    fontFamily: Geist
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0
  body:
    fontFamily: Geist
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0
  body-app:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0
  table-model:
    fontFamily: Geist
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: -0.32px
  label:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0
  body-sm:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0
  nav-link:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0
  button:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0
  button-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 500
    lineHeight: 24px
    letterSpacing: 0
  caption:
    fontFamily: Geist
    fontSize: 13px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0
  fine-print:
    fontFamily: Geist
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0
  badge:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0.2px
  mono:
    fontFamily: Geist Mono
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0

rounded:
  none: 0px
  xxs: 2px
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 48px
  block: 64px
  band: 80px
  section: 144px

components:
  button-header-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: 0 12px
    height: 32px
  button-header-outline:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: 0 12px
    height: 32px
  button-pill-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.full}"
    padding: 0 16px
    height: 40px
  button-pill-outline:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.full}"
    padding: 0 16px
    height: 40px
  button-pill-large:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.full}"
    padding: 0 20px
    height: 48px
  button-browse:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 0 16px
    height: 40px
  button-ghost:
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 0 8px
    height: 32px
  button-send-disabled:
    backgroundColor: "{colors.surface-muted}"
    textColor: "{colors.input-border}"
    rounded: "{rounded.sm}"
    size: 28px
  button-icon-round:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink-muted}"
    rounded: "{rounded.full}"
    size: 32px
  chip-pill:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.button}"
    rounded: "{rounded.full}"
    padding: 0 12px
    height: 32px
  announcement-pill:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.full}"
    padding: 0 8px 0 12px
    height: 32px
  badge-popular:
    backgroundColor: "{colors.hairline}"
    textColor: "{colors.ink}"
    typography: "{typography.badge}"
    rounded: "{rounded.full}"
    padding: 2px 8px
    height: 20px
  prompt-box:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.lg}"
    padding: 12px
    height: 108px
  model-menu-button:
    textColor: "{colors.ink-muted}"
    rounded: "{rounded.sm}"
    padding: 0 8px
    height: 28px
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-app}"
    height: 64px
  nav-link:
    textColor: "{colors.ink-muted}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.sm}"
    padding: 6px 12px
    height: 32px
  nav-link-active:
    textColor: "{colors.ink}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.sm}"
    padding: 6px 12px
    height: 32px
  audience-tab:
    textColor: "{colors.ink-muted}"
    typography: "{typography.label}"
    rounded: "{rounded.xs}"
    height: 22px
  audience-tab-active:
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.xs}"
    height: 22px
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.body-sm}"
    padding: 16px 24px
  feature-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.card-title}"
    rounded: "{rounded.xl}"
    padding: 32px 32px 16px
    height: 352px
  feature-card-statement:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.heading-statement}"
    rounded: "{rounded.xl}"
    height: 412px
  integration-badge:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.full}"
    size: 88px
  template-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
  template-card-mobile:
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.lg}"
    width: 340px
  cta-block:
    textColor: "{colors.ink}"
    typography: "{typography.heading-statement}"
    rounded: "{rounded.xl}"
    padding: 64px 48px
  pricing-grid:
    rounded: "{rounded.xxs}"
  pricing-tier:
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 32px
  pricing-tier-featured:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 32px
  model-pricing-table:
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    padding: 20px 16px
  faq-row:
    textColor: "{colors.ink}"
    typography: "{typography.faq-question}"
    rounded: "{rounded.sm}"
    padding: 18px 12px
    height: 68px
  capability-column:
    textColor: "{colors.ink-muted}"
    typography: "{typography.body}"
    padding: 24px 0 0
  testimonial:
    textColor: "{colors.ink}"
    typography: "{typography.quote}"
  publish-flow-chip:
    textColor: "{colors.ink}"
    typography: "{typography.mono}"
    rounded: "{rounded.xs}"
    padding: 12px 16px
    height: 46px
  template-mosaic:
    rounded: "{rounded.xs}"
    width: 189px
  video-frame:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.xs}"
    width: 920px
  logo-row:
    textColor: "{colors.ink}"
    height: 32px
  checklist-item:
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
---

## 概述

v0 的呈现方式与产品的工作方式一致：一张空白页和一个文本框。首页以米白色 `{colors.canvas}`（#fafafa）开场，顶部是 64px 高的顶栏、一个小型公告胶囊、一个居中的问题（"What do you want to create?"）和一个 690px 宽的白色提示框。随后是模板行、功能卡片网格和收尾的行动号召，均处于同一单色框架内。没有品牌色：唯一填充的控件是近黑色 `{colors.primary}`（#171717）按钮，每张卡片都是白色 `{colors.surface}` 面板，由 1px `{colors.hairline}` 勾勒。

营销页面（Pricing、Enterprise、iOS）通过字体而非颜色来提升视觉冲击。标题使用 Geist，字号 56–72px，字距极紧；定价是细线分隔的网格，列为方角；Enterprise 页面是一段长篇编辑式滚动内容，包含 logo、缩略图墙、视频、引语和一对定价面板。所有颜色都存在于内容中：缩略图、集成 logo 和产品视频。

密度低、列宽（1,216–1,376px）；各区块之间由 80–144px 的空白画布分隔，从不用色带。

**关键特征：**
- 每个主要操作使用一种近黑色填充（`{colors.primary}`）；次要操作为白色加细线。
- 米白画布配白色面板；深度由 1px 边框或 8% 黑色描边实现，几乎不用阴影。
- 标题使用 Geist，字距约为字号的 −6%；首页的应用外壳控件使用 Inter。
- 两种按钮形状：顶栏中的 6px 矩形，页面内容中的全圆胶囊。
- 颜色仅出现在社区缩略图、插图和 logo 中。
- 页面节奏：画布上的白色首屏 → 模板网格 → 卡片网格 → logo 行 → 收尾 CTA → 无细线的页脚。

## 颜色

### 品牌与强调色
- **近黑色**（`{colors.primary}` — #171717）："Sign Up"、"Get Started"、Plus 档的 "Select Plan"、"Talk to an expert" 以及首页的 "Get Started" 胶囊。
- **主色上的文字**（`{colors.on-primary}` — #ffffff）：近黑色按钮上的标签。

### 表面
- **画布**（`{colors.canvas}` — #fafafa）：每个页面的背景、顶栏、页脚和模板缩略图槽。
- **表面**（`{colors.surface}` — #ffffff）：功能卡片、提示框、描边按钮、胶囊、精选 Plus 定价列和第二个 Enterprise 定价面板。
- **弱化表面**（`{colors.surface-muted}` — #f2f2f2）：提示框内禁用的发送按钮。
- **细线**（`{colors.hairline}` — #ebebeb）：卡片轮廓、定价网格线、表格行分隔线、"Popular" 徽章填充以及顶栏下方的 1px 线（白色上 8% 黑）。
- **强细线**（`{colors.hairline-strong}` — #e4e4e7）："Log In" 和模板网格下方 "Browse all" 按钮的轮廓。
- **输入边框**（`{colors.input-border}` — #c9c9c9）：提示框的 1px 轮廓和禁用发送按钮上的箭头图标。

### 文本
- **墨色**（`{colors.ink}` — #171717）：标题、卡片标题、激活的导航链接、价格、FAQ 问题和引语。
- **纯黑**（`{colors.ink-black}` — #000000）：iOS 页面上的 "Anything. Anyone. Anywhere." 展示标题。
- **弱化墨色**（`{colors.ink-muted}` — #4d4d4d）：导航链接、卡片描述、胶囊标签、页脚链接、表头、FAQ 编号和推荐语角色。

## 字体

### 字体系列
Geist 承载标题、营销正文、表格和页脚；Geist Mono 仅出现在 Enterprise 部署流程的 "Publish" 步骤。Inter 设置首页的应用外壳控件：导航链接、按钮、胶囊、模板标题和默认正文。

### 层级

| Token | 字号 | 字重 | 行高 | 字距 | 用途 |
|---|---|---|---|---|---|
| `{typography.display-xl}` | 72px | 600 | 72px | −4.32px | iOS 页面标题 |
| `{typography.display}` | 64px | 450 | 64px | −3.84px | Enterprise 首屏标题 |
| `{typography.heading-xl}` | 56px | 450 | 56px | −3.36px | 营销区块标题、价格 |
| `{typography.heading-statement}` | 48px | 600 | 56px | −2.88px | "Prompt. Build. Publish."、收尾 CTA |
| `{typography.heading-lg}` | 32px | 600 | 40px |