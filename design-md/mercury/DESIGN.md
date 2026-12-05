---
version: alpha
name: Mercury 分析
description: 对 Mercury 设计语言的分析——这是一个金融科技系统，在首页深邃的墨紫色夜世界与产品和定价页浅淡的近白色日世界之间切换，由一颗自信的靛蓝色操作胶囊、柔和的半透明次级胶囊、圆角柔和的卡片，以及一套以异常轻盈字重呈现的安静定制无衬线字体串联起来。

colors:
  primary: "#5266eb"
  on-primary: "#ffffff"
  periwinkle: "#9cb4e8"
  canvas: "#fbfcfd"
  surface: "#ffffff"
  surface-tint: "#fbfbff"
  lavender: "#edecfb"
  night: "#171721"
  night-raised: "#1e1e2a"
  ink: "#28253b"
  ink-secondary: "#554e7b"
  on-dark: "#ededf3"
  fog: "#c3c3cc"
  slate: "#70707d"

typography:
  display:
    fontFamily: arcadiaDisplay
    fontSize: 52px
    fontWeight: 480
    lineHeight: 1.1
    letterSpacing: 0
  stat:
    fontFamily: arcadiaDisplay
    fontSize: 60px
    fontWeight: 480
    lineHeight: 1.1
    letterSpacing: 0
  heading-1:
    fontFamily: arcadiaDisplay
    fontSize: 42px
    fontWeight: 480
    lineHeight: 1.15
    letterSpacing: 0.42px
  heading-2:
    fontFamily: arcadiaDisplay
    fontSize: 28px
    fontWeight: 480
    lineHeight: 1.2
    letterSpacing: 0.42px
  lead:
    fontFamily: arcadiaDisplay
    fontSize: 24px
    fontWeight: 480
    lineHeight: 1.2
    letterSpacing: 0.48px
  body-lg:
    fontFamily: arcadia
    fontSize: 18px
    fontWeight: 360
    lineHeight: 1.35
    letterSpacing: 0
  body:
    fontFamily: arcadia
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  ui:
    fontFamily: arcadia
    fontSize: 16px
    fontWeight: 420
    lineHeight: 1
    letterSpacing: 0
  ui-sm:
    fontFamily: arcadia
    fontSize: 14px
    fontWeight: 420
    lineHeight: 1
    letterSpacing: 0.07px
  eyebrow:
    fontFamily: arcadia
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: 0.28px
  legal:
    fontFamily: arcadia
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.24px

rounded:
  none: 0px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 32px
  pill: 40px
  full: 9999px

spacing:
  xs: 8px
  sm: 12px
  md: 16px
  lg: 20px
  xl: 24px
  xxl: 32px
  huge: 40px
  section: 80px
  section-lg: 128px

components:
  # ─── 品牌原生组件（提取） ───
  nav-bar:
    backgroundColor: "{colors.night}"
    textColor: "{colors.on-dark}"
    typography: "{typography.ui}"
    rounded: "{rounded.none}"
    padding: "16px 32px"
    height: 72px

  nav-link:
    textColor: "{colors.on-dark}"
    typography: "{typography.ui}"
    rounded: "{rounded.pill}"
    padding: "0px 20px"
    height: 40px

  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.xl}"
    padding: "0px 20px"
    height: 40px

  button-glass-dark:
    backgroundColor: "rgba(175, 178, 206, 0.2)"
    textColor: "{colors.on-dark}"
    typography: "{typography.ui}"
    rounded: "{rounded.pill}"
    padding: "0px 20px"
    height: 40px

  button-tint-dark:
    backgroundColor: "rgba(156, 180, 232, 0.2)"
    textColor: "{colors.on-dark}"
    typography: "{typography.ui}"
    rounded: "{rounded.pill}"
    padding: "0px 20px"
    height: 40px

  button-tint-light:
    backgroundColor: "rgba(82, 102, 235, 0.1)"
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.pill}"
    padding: "0px 20px"
    height: 40px

  button-outline-light:
    backgroundColor: "rgba(112, 115, 147, 0.1)"
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.pill}"
    padding: "0px 20px"
    height: 40px

  button-small:
    backgroundColor: "rgba(82, 102, 235, 0.1)"
    textColor: "{colors.ink}"
    typography: "{typography.ui-sm}"
    rounded: "{rounded.pill}"
    padding: "0px 16px"
    height: 32px

  button-icon-round:
    textColor: "{colors.on-dark}"
    rounded: "{rounded.full}"

  text-input:
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.xl}"
    padding: "0px 0px 0px 20px"
    height: 46px

  email-capture:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"

  feature-card-dark:
    backgroundColor: "{colors.night-raised}"
    textColor: "{colors.on-dark}"
    typography: "{typography.heading-2}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"

  feature-card-light:
    backgroundColor: "{colors.lavender}"
    textColor: "{colors.ink}"
    typography: "{typography.heading-2}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"

  pricing-card:
    backgroundColor: "{colors.surface-tint}"
    textColor: "{colors.ink}"
    typography: "{typography.heading-2}"
    rounded: "{rounded.md}"

  pricing-tier-column:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"

  toggle-switch:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.ink-secondary}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"

  accordion-row:
    textColor: "{colors.ink}"
    typography: "{typography.ui-sm}"
    rounded: "{rounded.none}"
    padding: "10px 0px"

  eyebrow-label:
    textColor: "{colors.ink-secondary}"
    typography: "{typography.eyebrow}"
    rounded: "{rounded.none}"

  stat-block:
    textColor: "{colors.on-dark}"
    typography: "{typography.stat}"
    rounded: "{rounded.none}"

  quote-block:
    textColor: "{colors.ink}"
    typography: "{typography.lead}"
    rounded: "{rounded.none}"

  logo-strip:
    textColor: "{colors.on-dark}"
    rounded: "{rounded.none}"

  site-footer:
    backgroundColor: "{colors.night}"
    textColor: "{colors.on-dark}"
    typography: "{typography.legal}"
    rounded: "{rounded.none}"

  # ─── 示例（示意性，套件镜像） ───

  ex-pricing-tier:
    description: "默认定价层级卡片。复用 feature-card 外壳，搭配品牌画布柔色表面。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.fog}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"
  ex-pricing-tier-featured:
    description: "精选/高亮层级——极性翻转表面（浅色模式下深色填充 + 浅色文字，深色模式下浅色填充 + 深色文字）。"
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"
  ex-product-selector:
    description: "包含内容摘要卡片——为 SaaS / B2B 垂直领域重新设计（并非字面意义上的产品画廊）。"
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  ex-cart-drawer:
    description: "订阅摘要——为 SaaS / B2B 重新设计（按附加项列出条目，并非字面意义上的购物车）。"
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
    item-divider: "{colors.fog}"
  ex-app-shell-row:
    description: "App Shell 示例中的侧边栏导航行。激活状态使用品牌主色作为指示器。"
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs} {spacing.sm}"
  ex-data-table-cell:
    description: "默认数据表格 th + td 外壳。表头使用等宽大写 eyebrow 字体；正文使用 body-sm。"
    headerBackground: "{colors.surface}"
    headerTypography: "{typography.eyebrow}"
    bodyTypography: "{typography.body}"
    cellPadding: "{spacing.sm} {spacing.md}"
    rowBorder: "{colors.fog}"
  ex-auth-form-card:
    description: "登录 / 注册卡片。复用 feature-card 外壳，内部包含 text-input 基础组件。"
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"
  ex-modal-card:
    description: "模态对话框表面——与 feature-card 相同外壳，带抬升阴影。"
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"
  ex-empty-state-card:
    description: "空状态插图框架。"
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.huge}"
    captionTypography: "{typography.body}"
  ex-toast:
    description: "Toast 通知表面——feature-card 形状 + 中等阴影。"
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm} {spacing.md}"
    typography: "{typography.body}"

---


## 概述

Mercury 给人的感觉像一家恰好是软件公司的私人银行：安静、精确、略带夜行气质。首页沉浸在深邃的墨紫色夜晚中（`{colors.night}` — #171721）。标题是淡薰衣草白（`{colors.on-dark}`），卡片比背景亮一档（`{colors.night-raised}`），产品图像从黑暗中柔和发光。切换到产品和定价页，整个系统翻转为白昼：近白色画布（`{colors.canvas}`）、深梅墨色文字（`{colors.ink}`）和淡薰衣草功能卡片（`{colors.lavender}`）。导航栏和页脚在每个页面都保持夜色，因此每个浅色页面都被深色包裹。

一种颜色在两个世界中承载操作：Mercury 靛蓝（`{colors.primary}` — #5266eb）。它填充导航和主视觉中的"开户"胶囊、年付定价开关，以及套餐名称中的品牌强调色。其他所有可点击元素都更柔和：半透明次级胶囊，以薰衣草灰、长春花蓝或 10% 靛蓝淡染着色，全部采用宽大的 40px 胶囊圆角。效果是平静而自信——一颗饱和按钮，周围一切都在低语。

字体是 Mercury 自有的定制家族：标题用 arcadiaDisplay，正文用 arcadia，以异常轻盈的可变字重呈现（正文 360，UI 420，标题 480）。页面上没有任何东西是通常意义上的粗体。标题靠尺寸和一丝额外字距获得存在感，而非字重。

**关键特征：**
- 两个原生表面世界：深色首页（`{colors.night}` / `{colors.night-raised}`）和浅色产品页（`{colors.canvas}` / `{colors.lavender}`），均由夜色导航和页脚框定。
- 单一饱和操作色 `{colors.primary}`，用于 `{rounded.xl}` 胶囊。
- 次级操作采用半透明胶囊（`{rounded.pill}`），而非描边或灰色按钮。
- 定制 arcadia / arcadiaDisplay 字体，轻盈可变字重（360–480）。
- 柔和圆角卡片（`{rounded.md}`），宽裕的 `{spacing.xxl}` 内边距，无阴影。
- 页面节奏：夜色导航 → 深色或浅色主视觉 → 交替卡片网格 → 居中引言 → 收尾 CTA → 夜色页脚。

## 颜色

> 分析的源页面：首页、定价页和商业银行业务产品页。

### 品牌与强调色
- **Mercury 靛蓝**（`{colors.primary}` — #5266eb）："开户"胶囊、年付定价开关、套餐名称中的品牌强调色（"Plus"、"Pro"），以及浅色世界次级胶囊背后的 10% 淡染。
- **On Primary**（`{colors.on-primary}` — #ffffff）：靛蓝上的标签。
- **长春花蓝**（`{colors.periwinkle}` — #9cb4e8）：以 20% 不透明度用作深色区块上"联系销售"胶囊的填充。

### 表面
- **画布**（`{colors.canvas}` — #fbfcfd）：产品和定价页的浅色页面背景。
- **表面**（`{colors.surface}` — #ffffff）：定价卡片内的层级列，以及邮箱采集字段。
- **表面淡染**（`{colors.surface-tint}` — #fbfbff）：定价对比卡片外层，比白色略冷一丝。
- **薰衣草**（`{colors.lavender}` — #edecfb）：浅色页面上的功能和产品卡片。
- **夜色**（`{colors.night}` — #171721）：导航栏、首页画布，以及每个页面的页脚。
- **夜色抬升**（`{colors.night-raised}` — #1e1e2a）：深色首页上的功能和聚焦卡片。

### 文字
- **墨色**（`{colors.ink}` — #28253b）：浅色页面上的标题和正文。
- **次级墨色**（`{colors.ink-secondary}` — #554e7b）：浅色页面上的描述、说明和 eyebrow。
- **On Dark**（`{colors.on-dark}` — #ededf3）：夜色表面上的标题和主要文字。
- **雾色**（`{colors.fog}` — #c3c3cc）：夜色表面上的次级文字、导航 eyebrow，以及浅色页面手风琴行之间的 1px 分隔线。
- **石板色**（`{colors.slate}` — #70707d）：深色首页列表行之间的 1px 分隔线。

## 字体

### 字体家族
- **arcadiaDisplay**：Mercury 的定制展示字体，用于标题、统计数字和大段引言，字重 480，卡片尺寸下带轻微正字距。
- **arcadia**：配套正文字体，用于正文（360–400）、UI 标签和按钮（420），以及小号大写 eyebrow（500）。

### 层级

| Token | 家族 | 尺寸 | 字重 | 行高 | 字距 | 用途 |
|---|---|---|---|---|---|---|
| `{typography.stat}` | arcadiaDisplay | 60px | 480 | 1.1 | 0 | 大号统计数字（"300K+"） |
| `{typography.display}` | arcadiaDisplay | 52px | 480 | 1.1 | 0 | 主视觉标题 |
| `{typography.heading-1}` | arcadiaDisplay | 42px | 480 | 1.15 | 0.42px | 区块标题 |
| `{typography.heading-2}` | arcadiaDisplay | 28px | 480 | 1.2 | 0.42px | 卡片标题、套餐名称 |
| `{typography.lead}` | arcadiaDisplay | 24px | 480 | 1.2 | 0.48px | 引导语、引用 |
| `{typography.body-lg}` | arcadia | 18px | 360 | 1.35 | 0 | 卡片描述、介绍文案 |
| `{typography.body}` | arcadia | 16px | 400 | 1.4 | 0 | 默认正文 |
| `{typography.ui}` | arcadia | 16px | 420 | 1 | 0 | 按钮、导航、输入框 |
| `{typography.ui-sm}` | arcadia | 14px | 420 | 1 | 0.07px | 小胶囊、手风琴标签 |
| `{typography.eyebrow}` | arcadia | 14px | 500 | 1 | 0.28px | 大写 eyebrow（"COMPARE PLANS"） |
| `{typography.legal}` | arcadia | 12px | 400 | 1.4 |