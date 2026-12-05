---
version: "DESIGN.md Pro"
name: monday.com 风格
analyzedBy: getdesign.md
license: "getdesign.md License — https://getdesign.md/license"
# 第三方分析，与 monday.com 无关联。复制或分享本文件时请保留 analyzedBy 和 license 行。
description: 对 monday.com 设计语言的风格化解读——明亮、以状态驱动的 Work OS 美学：粗重的 Poppins 展示字体与紧凑的负字距，搭配电光靛蓝主 CTA、多状态强调色板（进行中橙、受阻粉、完成绿、在线黄、营销紫），以及铺陈在纯白画布上的大量柔和粉彩标注卡片。

colors:
  primary: "#6161ff"
  primary-pressed: "#5555df"
  primary-deep: "#595ad4"
  primary-blue: "#0073ea"
  status-working: "#fdab3d"
  status-stuck: "#ff7575"
  status-live: "#ffcc00"
  status-marketing: "#9d50dd"
  status-accent-purple: "#9450fd"
  status-done: "#2a5c4e"
  pastel-lavender: "#dbdbff"
  pastel-mist: "#f0f3ff"
  pastel-sky: "#92c2f4"
  pastel-cyan: "#3ac9ff"
  pastel-pink: "#fcd0f8"
  chip-mist: "#edf1fc"
  canvas: "#ffffff"
  canvas-soft: "#f0f3ff"
  surface: "#ffffff"
  surface-ink: "#323338"
  ink: "#323338"
  ink-soft: "#333333"
  body: "#535768"
  mute: "#808080"
  hairline: "#dddfeb"
  hairline-soft: "#cacbcd"
  on-primary: "#ffffff"
  on-ink: "#ffffff"
  link: "#5034ff"
  error: "#ff7575"

typography:
  display-xl:
    fontFamily: Poppins
    fontSize: 64px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -1.28px
  display-lg:
    fontFamily: Poppins
    fontSize: 56px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -1.12px
  display-md:
    fontFamily: Poppins
    fontSize: 48px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: -0.96px
  heading-lg:
    fontFamily: Poppins
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: -0.72px
  heading-md:
    fontFamily: Poppins
    fontSize: 32px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: -0.64px
  heading-sm:
    fontFamily: Poppins
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: -0.48px
  subhead:
    fontFamily: Poppins
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: -0.2px
  body-lg:
    fontFamily: Poppins
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: -0.18px
  body-md:
    fontFamily: Poppins
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: -0.16px
  body-sm:
    fontFamily: Poppins
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: -0.21px
  caption:
    fontFamily: Poppins
    fontSize: 13px
    fontWeight: 300
    lineHeight: 1.4
    letterSpacing: -0.195px
  micro:
    fontFamily: Poppins
    fontSize: 12px
    fontWeight: 300
    lineHeight: 1.15
    letterSpacing: -0.12px
  button-md:
    fontFamily: Poppins
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: -0.16px
  button-sm:
    fontFamily: Poppins
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: -0.21px

rounded:
  none: 0
  xs: 3px
  sm: 4px
  md: 6px
  lg: 8px
  xl: 12px
  xxl: 16px
  xxxl: 24px
  pill: 40px
  full: 9999px

spacing:
  hairline: 2px
  xxxs: 4px
  xxs: 6px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 20px
  xl: 24px
  xxl: 28px
  xxxl: 32px
  huge: 40px

components:
  button-primary:
    description: 电光靛蓝胶囊 CTA，用于全站所有主要操作（Get started、Try for free、Start free）。
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: "8px 16px"

  button-primary-pressed:
    description: 更深的靛蓝按压填充；像素级确认的激活态。
    backgroundColor: "{colors.primary-pressed}"
    textColor: "{colors.on-primary}"

  button-outline:
    description: 胶囊形描边按钮——透明填充、靛蓝文字 + 靛蓝细线，全圆角胶囊。
    backgroundColor: "transparent"
    textColor: "{colors.primary}"
    borderColor: "{colors.primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: "8px 16px"

  button-chip-white:
    description: 带细线边框的小号白色胶囊 chip——用于次级导航控件、页脚切换和内联工具操作。
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.md}"
    padding: "8px 8px 6px"

  button-chip-mist:
    description: 淡薰衣草填充 chip——用作营销卡片内的低调内联操作。
    backgroundColor: "{colors.chip-mist}"
    textColor: "{colors.ink-soft}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.lg}"
    padding: "8px"

  button-pill-sky:
    description: 粉彩天蓝填充胶囊——用于标注条和分类切换器内。
    backgroundColor: "{colors.pastel-sky}"
    textColor: "{colors.ink-soft}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.xxxl}"
    padding: "8px 16px"

  button-icon-circular:
    description: 描边圆形图标按钮——用于轮播箭头和标签关闭。
    backgroundColor: "transparent"
    textColor: "{colors.ink-soft}"
    borderColor: "{colors.surface-ink}"
    rounded: "{rounded.full}"
    padding: "4px"
    size: 40

  nav-bar:
    description: 吸顶顶部导航条——白色表面，细线底边，墨色文字。
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-md}"
    padding: "12px 24px"

  hero-callout-pill:
    description: 柔和着色超大胶囊，在营销 hero 行内印上状态关键词（如 "Done"、"Working on it"）。
    backgroundColor: "{colors.pastel-lavender}"
    textColor: "{colors.ink}"
    typography: "{typography.heading-md}"
    rounded: "{rounded.xxxl}"
    padding: "16px 24px"

  feature-card:
    description: 白色营销功能卡片——圆角、细线描边、柔和投影。首页、企业版和 PMO 页面的标准内容卡片。
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.xxxl}"
    padding: "24px"

  feature-card-elevated:
    description: 通过弥散蓝调阴影浮离画布的功能卡片——用于定价摘要卡和 hero 插图嵌入。
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xxxl}"
    padding: "24px"
    shadow: "0 2px 48px rgba(205, 208, 223, 0.4)"

  feature-card-pastel:
    description: 粉彩填充营销卡片——形状同 feature-card，但填充一种粉彩 hero 色调。
    backgroundColor: "{colors.pastel-mist}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xxxl}"
    padding: "24px"

  feature-card-ink:
    description: 反色 "Bring AI into your work" 面板——深墨表面，白色文字，靛蓝 CTA。
    backgroundColor: "{colors.surface-ink}"
    textColor: "{colors.on-ink}"
    rounded: "{rounded.xxxl}"
    padding: "32px"

  badge-outline:
    description: 细线描边中性徽章——用于定价行和功能列表的小标签。
    backgroundColor: "transparent"
    textColor: "{colors.ink-soft}"
    borderColor: "{colors.hairline-soft}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: "4px 8px"

  text-input:
    description: 联系 / 报价表单文本域式输入框——白色表面，墨色文字，宽裕内边距。直角是有意为之——dembrandt 提取时输入框无圆角。
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink-soft}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: "24px 40px 24px 24px"

  pricing-tier-card:
    description: 默认定价档位——白色表面、细线描边、大圆角，内含纵向功能列表。
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.xxxl}"
    padding: "24px"

  pricing-tier-card-featured:
    description: 精选 "Pro" 档位——形状同 pricing-tier-card，但通过弥散蓝调阴影浮起，并标记靛蓝主 CTA。
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xxxl}"
    padding: "24px"
    shadow: "0 2px 48px rgba(205, 208, 223, 0.4)"

  footer:
    description: 站点页脚——安静白色表面，细线分隔，正文级密集链接网格。
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-sm}"
    padding: "40px 24px"


  # ─── 示例（示意） ───
  ex-pricing-tier:
    description: "默认定价档位卡片。复用 feature-card 外观，搭配品牌 canvas-soft 表面。"
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xl}"
  ex-pricing-tier-featured:
    description: "精选/高亮档位——极性翻转表面（浅色模式深填充 + 浅文字，深色模式浅填充 + 深文字）。"
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xl}"
  ex-product-selector:
    description: "What's Included 摘要卡——为 SaaS / B2B 垂直领域重新设计（并非字面意义的产品图库）。"
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.none}"
    padding: "{spacing.md}"
  ex-cart-drawer:
    description: "订阅摘要——为 SaaS / B2B 重新设计（按附加项列条目，并非字面意义的购物车）。"
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.xl}"
    padding: "{spacing.md}"
    item-divider: "{colors.hairline}"
  ex-app-shell-row:
    description: "App Shell 示例内的侧边栏导航行。激活态使用品牌主色作为指示器。"
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm} {spacing.md}"
  ex-data-table-cell:
    description: "默认数据表 th + td 外观。表头使用等宽大写眉题字体；正文使用 body-sm。"
    headerBackground: "{colors.canvas-soft}"
    headerTypography: "{typography.caption}"
    bodyTypography: "{typography.body-sm}"
    cellPadding: "{spacing.sm} {spacing.md}"
    rowBorder: "{colors.hairline}"
  ex-auth-form-card:
    description: "登录 / 注册卡片。复用 feature-card 外观，内含 text-input 基础组件。"
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xl}"
  ex-modal-card:
    description: "模态对话框表面——外观同 feature-card，带抬升阴影。"
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xl}"
  ex-empty-state-card:
    description: "空状态插图框。"
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xl}"
    captionTypography: "{typography.body-md}"
  ex-toast:
    description: "Toast 通知表面——feature-card 形状 + 中等阴影。"
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.xl}"
    padding: "{spacing.sm} {spacing.md}"
    typography: "{typography.body-sm}"

---


## 概述

monday.com 围绕其产品最具辨识度的视觉理念构建营销界面：一个 Work OS，其状态单元格以饱和的具名颜色点亮（进行中橙、受阻粉、完成绿、在线黄）。营销画布借用这种能量但不强加——页面坐落在纯白画布上，正文保持沉稳的 `{colors.body}`，饱和 chip 以照片片段、胶囊标签和粉彩衬垫的分节断点形式出现。粗重的 Poppins 展示字体配以激进的负字距（`{typography.display-xl}` 处为 `-1.28px`），锚定每个区块；其余一切保持克制，让这些紧凑标题有落地的空间。

CTA 系统专一：单一电光靛蓝胶囊（`{colors.primary}`、`{rounded.pill}`）承载所有主要操作——"Get started"、"Try for free"、"Start free"、"Get a quote"。次级操作是同靛蓝的描边胶囊变体，或细线边框的白色 chip。没有第二种强调按钮色；饱和状态色仅存在于示意卡片和产品截图中，绝不出现在控件上。

**关键特征：**
- 单一主 CTA 令牌：`{colors.primary}` 电光靛蓝，始终为 `{rounded.pill}` 胶囊——绝不为扁平矩形。
- 多状态强调色板（`{colors.status-working}`、`{colors.status-stuck}`、`{colors.status-live}`、`{colors.status-marketing}`、`{colors.status-done}`）仅出现在示意内容单元格 / 粉彩衬垫条上，绝不出现在界面外壳上。
- 柔和粉彩表面族（`{colors.pastel-lavender}`、`{colors.pastel-mist}`、`{colors.pastel-sky}`、`{colors.pastel-cyan}`、`{colors.pastel-pink}`）衬垫 hero 标注和区块过渡。
- 粗重 Poppins 展示层级，激进负字距低至 `{typography.display-xl}` 的 `-1.28px`。
- 表面为扁平白色，配单条细线边框（`{colors.hairline}`），最重要的卡片另加弥散蓝调高海拔阴影。
- 8 px 基础间距节奏；区块以 `40px` 外边距和 `24px` 内槽呼吸。
- 正文色彩节奏：白色画布 → 粉彩标注带 → 深墨 CTA 面板（`{components.feature-card-ink}`）→ 白色画布，在长页面上重复。

## 颜色

> 来源页面：monday.com 首页、/w/enterprise、/w/departments/pmo、/pricing、support.monday.com/hc/en-us。五个页面的令牌一致。

### 品牌与强调

- **电光靛蓝**（`{colors.primary}`）：主 CTA 填充，用于首页、企业版、PMO 和定价页的每个 "Get started" / "Try for free" 胶囊。
- **靛蓝按压态**（`{colors.primary-pressed}`）：主胶囊的激活态填充。
- **深靛蓝**（`{colors.primary-deep}`）：用于营销插图和部分组合中字标的饱和靛蓝。
-