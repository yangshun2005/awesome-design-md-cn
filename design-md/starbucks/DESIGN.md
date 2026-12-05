# 受 Starbucks 启发的设计系统

## 1. 视觉主题与氛围

Starbucks 的设计系统是一个**温暖、自信的零售旗舰**，将门店围裙的绿色穿在每一个表面上。画布在暖中性奶油色（`#f2f0eb`）和陶瓷米白（`#edebe9`）之间交替——这些颜色呼应实际门店材质：纸巾、咖啡馆墙面、木质饰面——而标志性的 **Starbucks Green**（`#006241`）则在主视觉带、CTA 和 Rewards 体验上锚定品牌时刻。绿色有四种校准色调（Starbucks、Accent、House、Uplift），每种映射到特定的表面角色，金色（`#cba258`）仅出现在 Rewards 等级仪式周围——不作为通用强调色。

字体承载了大部分品牌声音。专有的 **SoDoSans** 字体（Starbucks 定制）几乎出现在每个表面上，带有紧凑的 `-0.16px` 字间距——读起来自信友好，而非时尚杂志的冷峻。不寻常之处：Rewards 页面在特定标题时刻切换到温暖的衬线体（`"Lander Tall", "Iowan Old Style", Georgia`），微妙地呼应咖啡馆黑板的怀旧感。Careers 页面则使用手写体（`"Kalam", "Comic Sans MS", cursive`）用于个人杯名点缀。三种字体，三种语境——系统对每种字体的出现时机有严格纪律。

表面通过圆角几何呼吸。每个按钮都是 50px 全胶囊形。卡片采用 12px 圆角矩形。"Frap" 浮动 CTA——一个 56px 的 Green Accent（`#00754A`）圆形下单按钮——是产品的标志性深度手法：它浮动在右下角，带有分层阴影堆叠（`0 0 6px rgba(0,0,0,0.24)` 基础 + `0 8px 12px rgba(0,0,0,0.14)` 环境光），按下时通过 `scale(0.95)` 压缩。其他高度处理克制——卡片阴影保持在低语般的 `0.14/0.24` alpha，全局导航获得安静的三层阴影堆叠。整个系统感觉像干净的咖啡馆标识：易读、温暖、从不喧哗。

**关键特征：**
- 四级绿色品牌系统（Starbucks / Accent / House / Uplift），每种映射到不同的表面角色——而非单一的"品牌绿"
- 金色仅保留给 Rewards 等级时刻；从不作为通用强调色
- 暖中性画布（`#f2f0eb` / `#edebe9`）而非冷白色——呼应咖啡馆材质
- 专有定制字体（SoDoSans）配紧凑 `-0.16px` 字间距作为通用声音
- 语境特定的字体切换：衬线体（Lander Tall）用于 Rewards，手写体（Kalam）用于 Careers 杯名
- 全胶囊按钮（`50px` 圆角）通用，`scale(0.95)` 按下是标志性微交互
- 浮动 "Frap" 圆形 CTA（`56px`，Green Accent 填充，分层阴影堆叠）——产品的标志性高度元素
- 礼品卡表面设计为**拍摄的实体产品**——每张卡都是独特的插画照片而非生成的图形
- 12px 卡片圆角 + 低语般柔和的阴影让内容卡片保持扁平加一丝浮起
- 基于 rem 的间距比例锚定在 1.6rem（约 16px）= `--space-3`，步进到 6.4rem（约 64px）

**色块页面节奏：** 奶油色主视觉 → 白色内容区 → 深绿色（`#1E3932`）特色带配白色文字 → 奶油色功能区 → 深绿色（`#1E3932`）页脚配金色/白色文字——明亮主体周围的浓缩咖啡色书挡。

## 2. 调色板与角色

**分析的源页面：** 首页、Rewards、礼品卡、产品详情（Pink Energy Drink）、产品营养（Cold Brew）。

### 主色

- **Starbucks Green**（`#006241`）：历史品牌绿。用于 h1 标题、Rewards 页面的主区块标题，以及需要单一主导色时的主品牌信号。
- **Green Accent**（`#00754A`）：稍亮、更发光的绿色。主填充 CTA 颜色（"Explore our afternoon menu"、"See the spring menu"）以及浮动 Frap 圆形按钮的填充。
- **House Green**（`#1E3932`）：深近黑品牌绿。页脚表面、特色带背景、Rewards 等级深色表面，以及 Rewards 上"Free coffee is just the beginning"主视觉带。
- **Green Uplift**（`#2b5148`）：次要中深绿色，少量用于装饰强调和深色渐变时刻。
- **Green Light**（`#d4e9e2`）：浅薄荷洗色，用于表单有效状态着色和浅绿色功能表面。

### 次要与强调色

- **Gold**（`#cba258`）：几乎专用于 Rewards 等级仪式——金级标注、合作徽章（SkyMiles、Bonvoy）和高级感强调。从不作为通用品牌色。
- **Gold Light**（`#dfc49d`）：更柔和的金色，用于金级区块的背景洗色。
- **Gold Lightest**（`#faf6ee`）：奶油金色页面表面洗色，用于 Rewards 页面合作区块下方——将金色强调色拉回暖中性系统。

### 表面与背景

- **White**（`#ffffff`）：主卡片和模态表面。也是礼品卡磁贴的卡片填充。
- **Neutral Cool**（`#f9f9f9`）：微冷灰表面，用于下拉菜单（"Account"下拉）、表单卡片包裹和安静的功能容器。
- **Neutral Warm**（`#f2f0eb`）：暖奶油色**主页面画布**，用于 Rewards 功能区和主视觉带。
- **Ceramic**（`#edebe9`）：稍暖/深的奶油色，用于区域分隔、柔和页面区块洗色和 Rewards 合作带。
- **Black**（`#000000`）：深墨色，保留给页面顶部深色 CTA 条（"Join now"）和高对比度顶部导航登录按钮。

### 中性色与文字

- **Text Black**（`rgba(0, 0, 0, 0.87)`）：浅色表面上的主标题和正文文字颜色。非纯黑——87% 不透明度的黑色，读起来更暖。
- **Text Black Soft**（`rgba(0, 0, 0, 0.58)`）：浅色表面上的次要/元数据文字。
- **Text White**（`rgba(255, 255, 255, 1)`）：深绿色表面上的主标题/正文文字。
- **Text White Soft**（`rgba(255, 255, 255, 0.70)`）：深绿色表面上的次要文字——页脚链接描述、说明文字。
- **Rewards Green**（`#33433d`）：专用柔和石板绿，仅用于 Rewards 页面文字块——比 Text Black 稍"灰"的阅读色，在不使用完整 Starbucks Green 的情况下发出"奖励表面"信号。

### 语义与强调色

- **Red**（`#c82014`）：错误和破坏性状态（表单无效、破坏性操作）。
- **Yellow**（`#fbbc05`）：警告状态、遗留品牌触感。
- **Green Light**（`#d4e9e2` 33% 不透明度 = `hsl(160 32% 87% / 33%)`）：表单有效字段着色背景。
- **Red Tint**（`hsl(4 82% 43% / 5%)`）：表单无效字段着色。

### 黑/白 Alpha 阶梯

两个并行的半透明比例，用于叠加层和次要文字：
- `rgba(0,0,0,0.06)` 到 `rgba(0,0,0,0.90)`，10% 步进——用于浅色表面上的深色叠加
- `rgba(255,255,255,0.10)` 到 `rgba(255,255,255,0.90)`，10% 步进——用于深色表面上的浅色叠加

### 渐变系统

未观察到结构性渐变令牌。表面层级全程为纯色块——系统依赖其五级奶油/绿色表面调色板而非渐变。

## 3. 排版规则

### 字体系列

- **主字体：** `SoDoSans, "Helvetica Neue", Helvetica, Arial, sans-serif`——Starbucks 专有企业字体，几乎用于每个表面
- **加载回退：** `"Helvetica Neue", Helvetica, Arial, sans-serif`——SoDoSans 加载前用户看到的字体
- **Rewards 衬线体：** `"Lander Tall", "Iowan Old Style", Georgia, serif`——用于特定 Rewards 页面标题时刻，营造温暖编辑感
- **Careers 手写体：** `"Kalam", "Comic Sans MS", cursive`——专用于 Careers 页面"杯名"装饰点缀，呼应 Starbucks 杯上的手写名字

`:root` 未显式激活 OpenType 样式集。

### 层级

| 角色 | 尺寸 | 字重 | 行高 | 字间距 | 备注 |
|------|------|--------|-------------|----------------|-------|
| Display (text-10) | 5.0rem / 80px | 400–600 | 1.2 | -0.16px | 最大 Rewards/主视觉展示 |
| Jumbo (text-9) | 3.6rem / 58px | 400–600 | 1.2 | -0.16px | 次要主视觉标题 |
| Hero Large (text-8) | 2.8rem / 45px | 400–600 | 1.2–1.5 | -0.16px | 落地页区块标题 |
| H1 | 24px | 600 | 36px | -0.16px | Starbucks Green 主标题 |
| H2 | 24px | 400 | 36px | -0.16px | Text Black 常规字重区块标题 |
| Body Large | 19px | 400–600 | 33.25px（约 1.75） | -0.16px | 主视觉介绍文案、特色带正文 |
| Body (text-3) | 1.6rem / 16px | 400 | 1.5 (24px) | -0.01em | 默认正文 |
| Small (text-2) | 1.4rem / 约 14px | 400–600 | 1.5 | -0.01em | 按钮标签、元数据、表单标签 |
| Micro (text-1) | 1.3rem / 约 13px | 400 | 1.5 | -0.01em | 活动浮动标签状态、说明微文案 |
| Button Label | 14–16px | 400–600 | 1.2 | -0.01em | 所有胶囊按钮标签 |

**字间距令牌：**
- `letterSpacingNormal`：`-0.01em`（默认——紧凑、有特色）
- `letterSpacingLoose`：`0.1em`（强调大写）
- `letterSpacingLooser`：`0.15em`（大写风格标签、极端强调）

**行高令牌：**
- `lineHeightNormal`：`1.5`（正文）
- `lineHeightCompact`：`1.2`（展示/按钮）

### 原则

- **紧凑负字间距（`-0.01em`）** 几乎普遍应用——整个产品读起来略微压缩，这赋予 SoDoSans 自信的存在感而不觉拥挤。
- **字重变化承载层级，而非尺寸变化。** H1 和 H2 共享相同的 24px/36px 尺寸；只有字重（600 vs 400）和颜色（Starbucks Green vs Text Black）区分它们。
- **尺寸令牌使用 rem，锚定 `1rem = 10px`**（通过 `font-size: 62.5%` 根技巧）。所以 `1.6rem` = 16px，`2.4rem` = 24px，等等。比例是语义化的（textSize-1 到 textSize-10），而非任意像素值。
- **语境特定字体切换**——Rewards 用衬线体，Careers 用手写体——是刻意且局部的。绝不在同一表面与主无衬线体混用。
- **正文从不使用纯黑**——它位于 `rgba(0,0,0,0.87)` 以匹配暖中性画布温度。

### 字体替代说明

SoDoSans 是 Starbucks 专有字体（从 House Industries 授权，非公开可用）。合理的开源替代：
- **Inter**（Google Fonts）——类似的人文几何比例，宽字重范围
- **Manrope**——稍圆，类似的自信感
- **Nunito Sans**——更暖，适合"咖啡馆"品牌替代

如替代，验证紧凑的 `-0.01em` / `-0.16px` 字间距仍读起来良好；某些开源字体需要 `-0.005em`。

Lander Tall（Rewards 衬线体）是定制的——开源替代：**Iowan Old Style**（已在回退中）、**Lora** 或 **Source Serif Pro**。Kalam（Careers 手写体）可直接在 Google Fonts 获取。

## 4. 组件样式

### 按钮

**1. 主填充——"Explore our afternoon menu / Sign up for free"**
- 背景：`#00754A`（Green Accent）
- 文字：`#ffffff`
- 边框：`1px solid #00754A`
- 圆角：`50px`（全胶囊）
- 内边距：`7px 16px`
- 字体：SoDoSans，16px，字重 600，字间距 `-0.01em`
- 活动状态：通过 `--buttonActiveScale` 应用 `transform: scale(0.95)`
- 过渡：`all 0.2s ease`

**2. 主描边——"Give them a try / Start an order"**
- 背景：透明
- 文字：`#00754A`（Green Accent）
- 边框：`1px solid #00754A`
- 圆角/内边距/活动/过渡与主填充相同

**3. 黑色填充——"Join now"**
- 背景：`#000000`
- 文字：`#ffffff`
- 边框：`1px solid #000000`
- 圆角：`50px`，内边距：`7px 16px`
- 字体：14px，字重 600
- 用于页面顶部加入条和类似转化时刻

**4. 深色描边——"Sign in"**
- 背景：透明
- 文字：`rgba(0, 0, 0, 0.87)`（Text Black）
- 边框：`1px solid rgba(0, 0, 0, 0.87)`
- 圆角：`50px`，内边距：`7px 16px`
- 字体：14px，字重 600

**5. 绿上绿反转——"See the spring menu"**
- 背景：`#ffffff`
- 文字：`#00754A`
- 边框：`1px solid #ffffff`
- 当按钮后方表面是深绿 House Green 带时使用——白色按钮配绿色文字，而非绿底上的填充绿色胶囊

**6. 深色上描边——"Learn more / Order now"**
- 背景：透明
- 文字：`#ffffff`
- 边框：`1px solid #ffffff`
- 用于深绿色特色带上，与白色填充 CTA 配对的次要操作

**7. 同意同意（深绿变体）**
- 背景：`rgb(0, 130, 72)`（cookie 同意模块中使用的特定变体绿）
- 文字：`#ffffff`
- 无边框，`50px` 圆角，`7px 16px` 内边距，14px / 字重 400
- 比 Green Accent 稍亮——保留给同意横幅的同意操作

**8. Frap——浮动圆形下单按钮**
- 背景：`#00754A`（Green Accent）
- 图标：`#ffffff`
- 尺寸：`5.6rem / 56px`（标准），`4rem / 40px`（迷你变体）
- 圆角：`50%`（全圆）
- 固定右下角，`-0.8rem` 触摸偏移以增加点击舒适度
- 阴影堆叠：基础 `0 0 6px rgba(0,0,0,0.24)` + 环境 `0 8px 12px rgba(0,0,0,0.14)`
- 活动状态：环境阴影淡出至 `0 8px 12px rgba(0,0,0,0)`
- 这是产品的标志性高度元素——它浮动在每个滚动表面之上

**9. 全宽反馈标签——"Provide feedback"**
- 背景：`#00754A`
- 文字：`#ffffff`
- 圆角：`12px 12px 0px 0px`（仅顶部圆角）
- 内边距：`8px 16px`
- 字体：14px，字重 400
- 固定于右下内侧，附着于视口边缘

### 卡片与容器

**内容卡片（默认）**
- 背景：`#ffffff`（`--cardBackgroundColor`）
- 圆角：`12px`（`--cardBorderRadius`）
- 阴影：`0px