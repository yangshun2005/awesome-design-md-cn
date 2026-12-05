---
version: alpha
name: ClickHouse-design-analysis
description: 以近纯黑画布为基底、电光黄为品牌电压的高性能数据库界面。自信的无衬线白色字体、黄色 CTA、黄色文字的数据数字，将品牌声音贯穿每个页面。代码块和产品 UI 片段直接嵌入深色卡片。黄黑配色（黄色仅少量用作强调）是系统的标志——无需氛围装饰即可传达品牌识别。

colors:
  primary: "#faff69"
  primary-active: "#e6eb52"
  primary-disabled: "#3a3a1f"
  ink: "#ffffff"
  body: "#cccccc"
  body-strong: "#e6e6e6"
  muted: "#888888"
  muted-soft: "#5a5a5a"
  hairline: "#2a2a2a"
  hairline-strong: "#3a3a3a"
  canvas: "#0a0a0a"
  surface-soft: "#121212"
  surface-card: "#1a1a1a"
  surface-elevated: "#242424"
  surface-yellow-band: "#faff69"
  on-primary: "#0a0a0a"
  on-dark: "#ffffff"
  on-yellow: "#0a0a0a"
  accent-emerald: "#22c55e"
  accent-rose: "#ef4444"
  accent-blue: "#3b82f6"
  success: "#22c55e"
  warning: "#f59e0b"
  error: "#ef4444"

typography:
  display-xl:
    fontFamily: "Inter, sans-serif"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -2.5px
  display-lg:
    fontFamily: "Inter, sans-serif"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -2px
  display-md:
    fontFamily: "Inter, sans-serif"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -1.5px
  display-sm:
    fontFamily: "Inter, sans-serif"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -1px
  title-lg:
    fontFamily: "Inter, sans-serif"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: -0.3px
  title-md:
    fontFamily: "Inter, sans-serif"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0
  title-sm:
    fontFamily: "Inter, sans-serif"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0
  stat-display:
    fontFamily: "Inter, sans-serif"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -1.5px
  body-md:
    fontFamily: "Inter, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0
  body-sm:
    fontFamily: "Inter, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0
  caption:
    fontFamily: "Inter, sans-serif"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0
  caption-uppercase:
    fontFamily: "Inter, sans-serif"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 1.5px
  code:
    fontFamily: "JetBrains Mono, ui-monospace, monospace"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0
  button:
    fontFamily: "Inter, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: 0
  nav-link:
    fontFamily: "Inter, sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0

rounded:
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  pill: 9999px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 48px
  section: 96px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 12px 20px
    height: 40px
  button-primary-active:
    backgroundColor: "{colors.primary-active}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
  button-primary-disabled:
    backgroundColor: "{colors.primary-disabled}"
    textColor: "{colors.muted}"
    rounded: "{rounded.md}"
  button-secondary:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 12px 20px
    height: 40px
  button-text-link:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    typography: "{typography.button}"
  button-icon-circular:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.full}"
    size: 36px
  text-link:
    backgroundColor: transparent
    textColor: "{colors.primary}"
    typography: "{typography.body-md}"
  top-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.on-dark}"
    typography: "{typography.nav-link}"
    height: 64px
  hero-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-xl}"
    padding: 96px
  hero-stat-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.primary}"
    typography: "{typography.stat-display}"
  feature-card-yellow:
    backgroundColor: "{colors.surface-yellow-band}"
    textColor: "{colors.on-yellow}"
    typography: "{typography.title-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  feature-card-dark:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.title-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  code-window-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.code}"
    rounded: "{rounded.lg}"
    padding: 24px
  product-mockup-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.title-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  pricing-tier-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.title-lg}"
    rounded: "{rounded.lg}"
    padding: 32px
  pricing-tier-card-featured:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.title-lg}"
    rounded: "{rounded.lg}"
    padding: 32px
  stat-callout:
    backgroundColor: transparent
    textColor: "{colors.primary}"
    typography: "{typography.stat-display}"
  cta-band-yellow:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.display-md}"
    rounded: "{rounded.lg}"
    padding: 64px
  text-input:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 10px 14px
    height: 40px
  text-input-focused:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.md}"
  category-tab:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.md}"
    padding: 8px 14px
  category-tab-active:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.md}"
  badge-pill:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.caption}"
    rounded: "{rounded.pill}"
    padding: 4px 12px
  badge-yellow:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption-uppercase}"
    rounded: "{rounded.pill}"
    padding: 4px 12px
  events-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.title-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  customer-logo-strip:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.muted}"
    typography: "{typography.body-md}"
    padding: 32px
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.muted}"
    typography: "{typography.body-sm}"
    padding: 64px
---

## 概述

ClickHouse 的营销界面是数据库 / 数据平台品类中对比度最高的界面。基础氛围是**近纯黑画布**（`{colors.canvas}` — #0a0a0a），以**电光黄**（`{colors.primary}` — #faff69）作为唯一的品牌电压。黄色承担所有主 CTA、所有数据标注数字、所有"GET STARTED"徽章——在单个元素上用量克制，但在通栏黄色 CTA 卡片上大量使用。自信的 700 字重无衬线白色字体支撑编辑正文。

黄黑配色是 ClickHouse 一眼可辨的原因。Snowflake 用冷蓝渐变，Databricks 用红 + 石板灰，而 ClickHouse 全力押注一种电光黄，由它完成全部品牌工作。代码块、终端输出和产品 UI 片段直接嵌入每个页面的深色 `{colors.surface-card}`（#1a1a1a）卡片中。

字体声音使用**Inter** 的自信字重——700 用于展示标题（负字距 -1 至 -2.5px），600 用于副标题和按钮，400 用于正文。系统没有展示衬线的对位声音；一切都是单一几何人文无衬线，通过缩放和字重建立层级。

**关键特征：**
- 近纯黑画布（`{colors.canvas}` — #0a0a0a）配白色字体。系统没有浅色模式营销界面。
- 电光黄主色（`{colors.primary}` — #faff69）。用于主 CTA、大型数据标注数字（"2.8k+"、"74k+"）和通栏黄色 CTA 带。
- Inter 700 用于展示，600 用于副标题 + 按钮，400 用于正文。无衬线对位。
- 深色表面卡片（`{colors.surface-card}` — #1a1a1a）用于功能卡片、代码窗口和产品原型。卡片仅比画布略亮——色块对比很微妙。
- 代码块在 `{colors.surface-card}` 内以 JetBrains Mono 渲染。SQL 语法高亮使用柔和的蓝 / 黄 / 灰。
- 数据数字用黄色 + 无衬线 700 + 超大字号承载可信度时刻（"779+"、"2.8k+"、"47k+" 社区 / 贡献者 / 星标数）。
- 圆角是分层的：`{rounded.md}`（8px）用于按钮，`{rounded.lg}`（12px）用于内容卡片。除标签徽章外不用胶囊形。
- 主要编辑带之间的节律为 `{spacing.section}`（96px）。

## 颜色

### 品牌与强调
- **主色（电光黄）**（`{colors.primary}` — #faff69）：标志性品牌色。所有主 CTA 背景、大型数据标注数字、通栏黄色 CTA 卡片。黄色即品牌。
- **主色激活**（`{colors.primary-active}` — #e6eb52）：按下 / 悬停加深变体。
- **主色禁用**（`{colors.primary-disabled}` — #3a3a1f）：深色画布上的去饱和暗黄。

### 表面
- **画布**（`{colors.canvas}` — #0a0a0a）：默认页面底色。近纯黑。
- **柔和表面**（`{colors.surface-soft}` — #121212）：分区分隔、极柔和的带状底色。
- **卡片表面**（`{colors.surface-card}` — #1a1a1a）：功能卡片、代码窗口、产品原型、定价层级卡片。
- **抬升表面**（`{colors.surface-elevated}` — #242424）：大深色卡片内的嵌套卡片。
- **黄色带表面**（`{colors.surface-yellow-band}` — #faff69）：黄色 CTA 卡片 / 带填充——与主色同色值。
- **细线**（`{colors.hairline}` — #2a2a2a）：卡片上的 1px 边框。
- **强细线**（`{colors.hairline-strong}` — #3a3a3a）：输入下划线和强调处更重的分隔线。

### 文本
- **墨色 / 深色上**（`{colors.on-dark}` — #ffffff）：所有标题和主文本。
- **正文**（`{colors.body}` — #cccccc）：默认正文颜色。
- **强正文**（`{colors.body-strong}` — #e6e6e6）：强调段落。
- **弱化**（`{colors.muted}` — #888888）：页脚链接、说明文字、面包屑。
- **柔和弱化**（`{colors.muted-soft}` — #5a5a5a）：三级文本——细则。
- **主色上 / 黄色上**（`{colors.on-primary}` / `{colors.on-yellow}` — #0a0a0a）：黄色 CTA 和黄色 CTA 带上的黑色文本。高对比的黄 + 黑组合是品牌行动信号。

### 语义 / 强调
- **强调翠绿**（`{colors.accent-emerald}` — #22c55e）：成功状态、产品 UI 中的"活跃"状态指示。
- **强调玫瑰**（`{colors.accent-rose}` — #ef4444）：错误状态、"宕机"指示。
- **强调蓝**（`{colors.accent-blue}` — #3b82f6）：信息状态、代码语法高亮。

## 字体排印

### 字体系列
系统全部使用 **Inter**——展示、正文、导航、按钮、说明文字。**JetBrains Mono** 处理代码块。回退栈为 `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`。

单一家族方案是刻意的：Inter 的 700 + 600 + 400 字重覆盖整个层级，无需衬线或展示对位声音。Inter 在自信粗体下的几何人文特征赋予 ClickHouse 精确、工程化的感觉，与数据库性能优先的定位相匹配。

### 层级

| Token | 字号 | 字重 | 行高 | 字距 | 用途 |
|---|---|---|---|---|---|
| `{typography.display-xl}` | 72px | 700 | 1.05 | -2.5px | 首页 h1（"The leading database for AI"） |
| `{typography.display-lg}` | 56px | 700 | 1.1 | -2px | 分区标题 |
| `{typography.display-md}` | 40px | 700 | 1.15 | -1.5px | 子分区标题、CTA 带标题 |
| `{typography.display-sm}` | 32px | 700 | 1.2 | -1px | 卡片标题、定价层级价格 |
| `{typography.title-lg}` | 24px | 700 | 1.3 | -0.3px | 定价方案名称、较大功能标题 |
| `{typography.title-md}` | 18px | 600 | 1.4 | 0 | 卡片标题、引言段落 |
| `{typography.title-sm}` | 16px | 600 | 1.4 | 0 | 小卡片标题、列表标签 |
| `{typography.stat-display}` | 56px | 700 | 1.0 | -1.5px | 数据标注（"779+"、"47k+"）——始终为黄色 |
| `{typography.body-md}` | 16px | 400 | 1.55 | 0 | 默认正文 |
| `{typography.body-sm}` | 14px | 400 | 1.55 | 0 | 页脚正文、细则 |
| `{typography.caption}` | 13px | 500 | 1.4 | 0 | 徽章标签、说明文字 |
| `{typography.caption-uppercase}` | 12px | 600 | 1.4 |