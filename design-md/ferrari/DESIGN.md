---
version: alpha
name: Ferrari-design-analysis
description: 一个豪华汽车品牌，其营销页面呈现电影化编辑风格。基础画布为**近黑色**（`#181818`），承载纯白色展示字体；白色画布带仅出现在特定编辑场景中（认证二手车列表、价格表）。唯一的品牌电压是**Rosso Corsa**（`#da291c`）——标志性的法拉利赛车红——少量用于主 CTA、Cavallino 标志和一级方程式赛车位置高亮。字体使用 **FerrariSans**，字重适中（展示 500，正文 400）——绝不浮夸。间距遵循明确的 8px 令牌阶梯（`xxxs` 4px 至 `super` 128px）；全程保持宽松的编辑节奏。品牌最强的视觉签名是**全出血电影感主视觉照片**，以汽车摄影、车型细节或赛道涂装填满视口顶部——下方跟随更紧凑的编辑正文布局。

colors:
  primary: "#da291c"
  primary-active: "#b01e0a"
  primary-hover: "#9d2211"
  ink: "#ffffff"
  body: "#969696"
  body-strong: "#ffffff"
  body-on-light: "#181818"
  muted: "#666666"
  muted-soft: "#8f8f8f"
  hairline: "#303030"
  hairline-on-light: "#d2d2d2"
  hairline-soft: "#ebebeb"
  canvas: "#181818"
  canvas-elevated: "#303030"
  canvas-light: "#ffffff"
  surface-card: "#303030"
  surface-soft-light: "#f7f7f7"
  surface-strong-light: "#ebebeb"
  on-primary: "#ffffff"
  on-dark: "#ffffff"
  on-light: "#181818"
  accent-yellow-hypersail: "#fff200"
  accent-yellow: "#f6e500"
  semantic-info: "#4c98b9"
  semantic-success: "#03904a"
  semantic-warning: "#f13a2c"

typography:
  display-mega:
    fontFamily: "'FerrariSans', -apple-system, system-ui, sans-serif"
    fontSize: 80px
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: -1.6px
  display-xl:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 56px
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: -1.12px
  display-lg:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 36px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: -0.36px
  display-md:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 26px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0.195px
  title-md:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0
  title-sm:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0.08px
  body-md:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  caption-uppercase:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 1.1px
    textTransform: uppercase
  button:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: 1.4px
    textTransform: uppercase
  nav-link:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0.65px
    textTransform: uppercase
  number-display:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 80px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -1.6px

rounded:
  none: 0px
  xs: 2px
  sm: 4px
  md: 6px
  lg: 8px
  xl: 12px
  full: 9999px

spacing:
  xxxs: 4px
  xxs: 8px
  xs: 16px
  sm: 24px
  md: 32px
  lg: 48px
  xl: 64px
  xxl: 96px
  super: 128px

components:
  top-nav-on-dark:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.nav-link}"
    height: 64px
  top-nav-on-light:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.body-on-light}"
    typography: "{typography.nav-link}"
    height: 64px
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 14px 32px
    height: 48px
  button-primary-active:
    backgroundColor: "{colors.primary-active}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.none}"
  button-outline-on-dark:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 13px 31px
    height: 48px
  button-outline-on-light:
    backgroundColor: transparent
    textColor: "{colors.body-on-light}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 13px 31px
    height: 48px
  button-tertiary-text:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.button}"
  hero-band-cinema:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-mega}"
    padding: 0
  hero-band-light:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.body-on-light}"
    typography: "{typography.display-xl}"
    padding: 96px
  feature-card-photo:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.title-md}"
    rounded: "{rounded.none}"
    padding: 0
  feature-card-light:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.body-on-light}"
    typography: "{typography.title-md}"
    rounded: "{rounded.none}"
    padding: 32px
  livery-band:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.ink}"
    typography: "{typography.display-lg}"
    padding: 96px
  preowned-listing-card:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.body-on-light}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 24px
  spec-cell:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.number-display}"
    padding: 24px 0
  race-position-cell:
    backgroundColor: transparent
    textColor: "{colors.primary}"
    typography: "{typography.number-display}"
  race-calendar-row:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    padding: 16px 0
  driver-card:
    backgroundColor: "{colors.canvas-elevated}"
    textColor: "{colors.ink}"
    typography: "{typography.title-md}"
    rounded: "{rounded.none}"
    padding: 24px
  text-input-on-dark:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 14px 16px
    height: 48px
  text-input-on-light:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.body-on-light}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 14px 16px
    height: 48px
  badge-pill:
    backgroundColor: "{colors.canvas-elevated}"
    textColor: "{colors.ink}"
    typography: "{typography.caption-uppercase}"
    rounded: "{rounded.full}"
    padding: 4px 12px
  cta-band-dark:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-lg}"
    padding: 96px
  newsletter-input-band:
    backgroundColor: "{colors.canvas-elevated}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 32px
  footer-dark:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    padding: 64px 48px
  footer-link:
    backgroundColor: transparent
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
---

## 概述

法拉利营销网站呈现电影化编辑风格——更接近豪华杂志跨页，而非典型汽车 OEM 网站。基础画布为**近黑色**（`{colors.canvas}` — #181818），承载纯白色展示字体；白色画布带仅出现在特定编辑场景中（认证二手车列表、价格表、经销商页面）。唯一的品牌电压是 **Rosso Corsa**（`{colors.primary}` — #da291c），标志性的法拉利赛车红，少量用于主 CTA、Cavallino 标志和一级方程式赛车位置高亮。

字体以 **FerrariSans** 作为唯一无衬线字族，字重适中——展示 500，正文 400。CTA 标签使用大写并带有宽松字距（1.1-1.4px）。品牌从不使用粗体展示文案。

品牌最强的视觉签名是**全出血电影感主视觉照片**——页面顶部图像展示汽车摄影、车型细节或赛道涂装，没有任何界面元素与之竞争。标题浮动在照片底部或位于下方紧凑带中。间距遵循明确的 8px 令牌阶梯：`xxxs` 4 / `xxs` 8 / `xs` 16 / `sm` 24 / `md` 32 / `lg` 48 / `xl` 64 / `xxl` 96 / `super` 128。

**关键特征：**
- 单一强调色：`{colors.primary}`（Rosso Corsa #da291c）用于主 CTA、Cavallino、F1 赛车位置高亮。少量使用。
- 近黑色画布（#181818）——绝非纯黑。白色画布带仅用于编辑场景。
- 单一无衬线字族：所有文本角色均使用 FerrariSans。
- 展示字重保持 500——绝不加粗。
- CTA 标签使用大写，字距 1.4px。
- 每个 CTA、卡片和色带均使用锐利 `{rounded.none}`（0px）圆角——豪华汽车般的精准。
- 全出血电影感主视觉摄影即页面装饰。
- 明确的 8px 间距令牌阶梯，带命名尺度（xxxs 至 super）。
- 细线 + 摄影深度——无投影层级。

## 颜色

### 品牌与强调色
- **Rosso Corsa**（`{colors.primary}` — #da291c）：标志性的法拉利赛车红。主 CTA 填充、Cavallino 标志、F1 车手位置高亮。少量使用。
- **Rosso Corsa Active**（`{colors.primary-active}` — #b01e0a）：按下状态。
- **Rosso Corsa Hover-darker**（`{colors.primary-hover}` — #9d2211）：为完整性记录；根据无悬停策略，预览 HTML 中不使用。
- **Hypersail Yellow**（`{colors.accent-yellow-hypersail}` — #fff200）+ **Yellow**（`{colors.accent-yellow}` — #f6e500）：子品牌强调色，保留给 Hypersail 帆船项目及全局焦点环颜色。不属于主汽车调色板。

### 表面
- **Canvas**（`{colors.canvas}` — #181818）：近黑色页面底色——绝非纯黑，略带暖意。
- **Canvas Elevated**（`{colors.canvas-elevated}` — #303030）：深色画布上的卡片和面板。
- **Canvas Light**（`{colors.canvas-light}` — #ffffff）：白色编辑带（认证二手车列表、价格）。
- **Surface Card**（`{colors.surface-card}` — #303030）：与 canvas-elevated 相同——车手卡片、涂装照片板。
- **Surface Soft Light**（`{colors.surface-soft-light}` — #f7f7f7）：浅色编辑交替带。
- **Surface Strong Light**（`{colors.surface-strong-light}` — #ebebeb）：浅色画布分隔线、徽章。

### 细线
- **Hairline**（`{colors.hairline}` — #303030）：深色上的 1px 分隔线——与 `{colors.canvas-elevated}` 相同十六进制值。
- **Hairline On Light**（`{colors.hairline-on-light}` — #d2d2d2）：浅色带上的 1px 分隔线。
- **Hairline Soft**（`{colors.hairline-soft}` — #ebebeb）：更浅的分隔线。

### 文本
- **Ink**（`{colors.ink}` — #ffffff）：深色上的展示、正文强调。
- **Body**（`{colors.body}` — #969696）：深色上的默认正文。
- **Body Strong**（`{colors.body-strong}` — #ffffff）：与 ink 相同。
- **Body On Light**（`{colors.body-on-light}` — #181818）：浅色带上的默认文本。
- **Muted**（`{colors.muted}` — #666666）：深色上的副标题、说明文字。
- **Muted Soft**（`{colors.muted-soft}` — #8f8f8f）：禁用链接文本。
- **On Primary**（`{colors.on-primary}` — #ffffff）：Rosso Corsa 上的白色文本。

### 语义色
- **Info**（`{colors.semantic-info}` — #4c98b9）：信息徽章、标注背景。
- **Success**（`{colors.semantic-success}` — #03904a）：确认。
- **Warning**（`{colors.semantic-warning}` — #f13a2c）：验证警告。

## 排版

### 字族
**FerrariSans** 是每个文本角色使用的授权单一无衬线字族。回退：`-apple-system, system-ui, sans-serif`。无展示/正文字族拆分。

### 层级

| 令牌 | 字号 | 字重 | 行高 | 字距 | 用途 |
|---|---|---|---|---|---|
| `{typography.display-mega}` | 80px | 500 | 1.05 | -1.6px | 首页主视觉 h1 |
| `{typography.display-xl}` | 56px | 500 | 1.1 | -1.12px | 次级主视觉 |
| `{typography.display-lg}` | 36px | 500 | 1.2 | -0.36px | 区块标题、涂装带 |
| `{typography.display-md}` | 26px | 500 | 1.5 | 0.195px | 子区块标题 |
| `{typography.title-md}` | 18px | 700 | 1.2 | 0 | 组件标题 |
| `{typography.title-sm}` | 16px | 500 | 1.4 | 0.08px | 列表标签 |
| `{typography.body-md}` | 14px | 400 | 1.5 | 0 | 默认正文 |
| `{typography.body-sm}` | 13px | 400 | 1.5 | 0 | 页脚正文 |
| `{typography.caption}` | 12px | 400 | 1.4 | 0 | 照片说明 |
| `{typography.caption-uppercase}` | 11px | 600 | 1.4 | 1.1px | 区块标签、徽章 |
| `{typography.button}` | 14px | 700 | 1.0 | 1.4px（大写） | CTA 胶囊标签 |
| `{typography.nav-link}` | 13px | 600 | 1.4 | 0.65px（大写） | 顶部导航菜单项 |
| `{typography.number-display}` | 80px | 700 | 1.0 | -1.6px | 赛车位置高