---
version: alpha
name: Uber-Inspired-design-analysis
description: 对 Uber 设计语言的解读——一个出行与配送超级应用品牌，其 Web 界面是黑白二重奏，以定制几何展示无衬线字体为框架，每个交互元素都采用标志性的胶囊形状（圆角 999px），仅以乘客、司机和城市物件的编辑风格 4:3 插画作装饰。

colors:
  primary: "#000000"
  on-primary: "#ffffff"
  ink: "#000000"
  body: "#5e5e5e"
  mute: "#afafaf"
  hairline-mid: "#4b4b4b"
  canvas: "#ffffff"
  canvas-soft: "#efefef"
  canvas-softer: "#f3f3f3"
  surface-pressed: "#e2e2e2"
  link: "#0000ee"
  on-dark: "#ffffff"
  black-elevated: "#282828"

typography:
  display-xxl:
    fontFamily: UberMove, UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 52px
    fontWeight: 700
    lineHeight: 64px
  display-xl:
    fontFamily: UberMove, UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
  display-lg:
    fontFamily: UberMove, UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 32px
    fontWeight: 700
    lineHeight: 40px
  display-md:
    fontFamily: UberMove, UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
  display-sm:
    fontFamily: UberMove, UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
  body-lg:
    fontFamily: UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 18px
    fontWeight: 500
    lineHeight: 24px
  body-md:
    fontFamily: UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
  body-md-strong:
    fontFamily: UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 16px
    fontWeight: 500
    lineHeight: 20px
  body-sm:
    fontFamily: UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
  body-sm-strong:
    fontFamily: UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 14px
    fontWeight: 500
    lineHeight: 16px
  caption:
    fontFamily: UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 12px
    fontWeight: 400
    lineHeight: 20px
  button-large:
    fontFamily: UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 18px
    fontWeight: 500
    lineHeight: 24px
  button-md:
    fontFamily: UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 16px
    fontWeight: 500
    lineHeight: 20px

rounded:
  none: 0px
  md: 8px
  lg: 12px
  xl: 16px
  pill: 999px
  pill-tab: 36px
  full: 9999px

spacing:
  xxs: 4px
  xs: 6px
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
    typography: "{typography.body-md-strong}"
    padding: "{spacing.lg} {spacing.3xl}"
  nav-link:
    textColor: "{colors.ink}"
    typography: "{typography.body-md-strong}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: "{spacing.md} {spacing.md}"
  button-secondary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: "{spacing.md} {spacing.md}"
  button-subtle:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: "{spacing.md} {spacing.lg}"
  button-floating:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: "{spacing.md}"
  button-large-rounded:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-large}"
    rounded: "{rounded.xl}"
    padding: "{spacing.lg} {spacing.xl}"
  button-tab-translucent:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md-strong}"
    rounded: "{rounded.pill-tab}"
  text-input:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: "{spacing.lg}"
  text-input-on-soft:
    backgroundColor: "{colors.canvas-softer}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: "{spacing.lg}"
  card-content:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: "{spacing.2xl}"
  card-elevated:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: "{spacing.2xl}"
  card-soft-tinted:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: "{spacing.2xl}"
  promo-card-illustrated:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-md}"
    rounded: "{rounded.xl}"
    padding: "{spacing.2xl}"
  promo-card-on-dark:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-md}"
    rounded: "{rounded.xl}"
    padding: "{spacing.2xl}"
  request-form-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: "{spacing.lg}"
  request-form-input-row:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: "{spacing.lg}"
  category-button:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-strong}"
    rounded: "{rounded.pill}"
    padding: "{spacing.sm} {spacing.lg}"
  faq-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md-strong}"
    padding: "{spacing.lg} 0"
  app-download-pill:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md-strong}"
    rounded: "{rounded.pill}"
    padding: "{spacing.md} {spacing.xl}"
  hero-band-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-xxl}"
    padding: "{spacing.3xl} {spacing.3xl}"
  hero-band-dark:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-xxl}"
    padding: "{spacing.3xl} {spacing.3xl}"
  showcase-image-card:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-xxl}"
    rounded: "{rounded.xl}"
    padding: "{spacing.3xl}"
  link-blue:
    textColor: "{colors.link}"
    typography: "{typography.body-md}"
  link-on-dark:
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
  link-mute:
    textColor: "{colors.hairline-mid}"
    typography: "{typography.body-md}"
  link-mute-soft:
    textColor: "{colors.mute}"
    typography: "{typography.body-md}"
  icon-button-circular:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
  footer:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
    padding: "{spacing.3xl} {spacing.3xl}"

  # ─── 示例（示意）——自动派生；解析下方所有 TO_FILL 标记 ───
  ex-pricing-tier:
    description: "默认定价层级卡片。沿用 card-content 外观，使用 canvas-soft 表面和淡边框。"
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    borderColor: "{colors.surface-pressed}"
    rounded: "{rounded.xl}"
    padding: "{spacing.2xl}"
  ex-pricing-tier-featured:
    description: "推荐层级——极性翻转为墨黑底白字。"
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.xl}"
    padding: "{spacing.2xl}"
  ex-product-selector:
    description: "方案选择器——改造为品牌的 Ride / Eats / Reserve 层级选择器。框架内使用 category-button 胶囊。"
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.none}"
    padding: "{spacing.2xl}"
  ex-cart-drawer:
    description: "订阅摘要——按附加项列出条目（并非字面意义的电商购物车）。"
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xl}"
    padding: "{spacing.2xl}"
    item-divider: "{colors.surface-pressed}"
  ex-app-shell-row:
    description: "侧边栏导航行。激活态使用品牌主色作为左边缘指示条。"
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.md}"
    padding: "{spacing.md} {spacing.lg}"
  ex-data-table-cell:
    description: "默认数据表 th + td 外观。表头使用 body-sm-strong 500 字重；正文使用 body-sm。"
    headerBackground: "{colors.canvas-soft}"
    headerTypography: "{typography.body-sm-strong}"
    bodyTypography: "{typography.body-sm}"
    cellPadding: "{spacing.md} {spacing.lg}"
    rowBorder: "{colors.surface-pressed}"
  ex-auth-form-card:
    description: "登录 / 注册卡片。沿用 card-content 外观，内部使用 text-input 基础组件。"
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.xl}"
    padding: "{spacing.2xl}"
  ex-modal-card:
    description: "模态对话框表面——与 card-content 相同外观，带 Level 2 投影。"
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xl}"
    padding: "{spacing.2xl}"
  ex-empty-state-card:
    description: "空状态插画框架。canvas-soft 表面，留白充裕。"
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.xl}"
    padding: "{spacing.3xl}"
    captionTypography: "{typography.body-md}"
  ex-toast:
    description: "Toast 通知表面——平角 card-content 外观，带 Level 2 投影。"
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xl}"
    padding: "{spacing.md} {spacing.lg}"
    typography: "{typography.body-sm}"

---


## 概述

Uber 是一个出行与配送超级应用——打车、外卖、货运，覆盖整个城市物流层——其品牌 Web 界面通过克制来传达这种规模：没有第三种颜色，没有强调色板，没有与标题争抢的插画。页面在结构上是黑白二重奏：黑色 `{colors.primary}` 是转化锚点（每个 CTA 胶囊、每个导航登录按钮、页脚填充），`{colors.canvas}` 白色承载其余一切。唯一一致的装饰是一组编辑风格 4:3 插画——乘客、司机、停车场、公路上的汽车——为营销提供根基，同时不将强调色渗入系统。

字体是第二个决定性声音。两个定制字体承载每个页面：`UberMove` 字重 700 用于标题（32–52 px 展示字号，紧凑的 1.22–1.25 行高，从不加字距），`UberMoveText` 字重 400 / 500 用于正文、按钮和链接。这种搭配读起来有工程级质感——无斜体、无装饰字重、无字距花饰。标题使用句首大写；眉标仅在作为区块眉标时使用全大写（"WHY BECOME"）；按钮使用句首大写。

唯一的形状签名是胶囊。每个交互元素圆角为 `{rounded.pill}` 999 px——主 CTA、次 CTA、灰色微胶囊、白色浮动胶囊、分类标签、应用下载徽章。卡片和表面圆角为 `{rounded.xl}` 16 px；更大的"Go Get 2026"年度展示卡使用相同的 16 px 形状，只是尺寸更大。首屏叫车表单上的标签切换使用异形 `{rounded.pill-tab}` 36 px——勉强算胶囊，刻意比标准 999 px 胶囊更紧。

**关键特征：**
- 双色 CTA 层级：黑色 `{colors.primary}` 胶囊用于主要转化目标；白色 `{colors.canvas}` 胶囊（有时带柔和投影）用于次要；灰色 `{colors.canvas-soft}` 胶囊用于三级或标签变体。
- 胶囊是唯一的签名形状——`{rounded.pill}` 999 px 应用于每个交互元素，标签切换（`{rounded.pill-tab}` 36 px）和更大的产品卡片（`{rounded.xl}` 16 px）除外。
- 每个标题都是句首大写，使用 `{typography.display-xl}` / `{typography.display-xxl}` 字重 700；无全大写展示标题。
- 乘客 / 司机 / 汽车的编辑风格 4:3 插画是唯一一致的装饰系统；无渐变、无氛围背景、无不是卡片高度暗示的阴影。
- 标志性的交替色带节奏：白色功能卡 → 黑色促销卡（白字白 CTA）→ 白色功能卡 → 黑色页脚。黑色色带并非仅限首屏；它们作为促销标注出现在页面中部。
- 首屏上标志性的叫车表单卡：上车点输入 + 目的地输入 + 日期/时间标签 + 黑色"查看价格"胶囊，全部堆叠在一个 `{rounded.xl}` 带阴影卡片内。

## 颜色

### 品牌与强调色
- **墨黑**（`{colors.primary}` — `#000000`）：品牌唯一的转化色。每个主 CTA 胶囊、页脚填充、每个深色促销色带、每个导航登录按钮。系统没有次要强调色。
- **按压表面**（`{colors.surface-pressed}` — `#e2e2e2`）：白色胶囊的按压态填充——仅在激活 / 按压态使用的柔和灰色。
- **抬升黑**（`{colors.black-elevated}` — `#282828`）：近黑色，用于半透明白色标签切换胶囊的悬停态。作为系统色记录，因为它出现在反复出现的品牌控件上。

### 表面
- **画布**（`{colors.canvas}` — `#ffffff`）：默认页面背景。
- **柔和画布**（`{colors.canvas-soft}` — `#efefef`）：分类标签、叫车卡内表单输入行和微胶囊按钮的柔和灰色填充。
- **更柔画布**（`{colors.canvas-softer}` — `#f3f3f3`）：略浅的灰色，用作白色表面上的嵌套输入填充。

### 文本
- **墨色**（`{colors.ink}` — `#000000`）：浅色表面上每个标题和正文段落。
- **正文**（`{colors.body}` — `#5e5e5e`）：次要文本——说明文字、副标题、辅助文案。
- **中线灰**（`{colors.hairline-mid}` — `#4b4b4b`）：中灰色，用于页脚列内的弱化链接文本和面包屑式导航。
- **弱化**（`{colors.mute}` — `#afaf