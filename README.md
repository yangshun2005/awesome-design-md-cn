

> **[中文化] awesome-design-md**
>
> 此项目是 [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) 的中文翻译版本。
> - 原项目 Stars: 134144
> - 主语言: 
> - 许可证: MIT
> - 翻译日期: 2026-12-05
> - 原始 README: [README_en.md](README_en.md)
>
> 说明：下方 README 正文为**原项目文档的中文翻译**，力求忠于原文；本页顶部的「中文快速上手」为**面向中文用户的补充导读**（非原文内容），目的是让你不用读完整篇 README 就能先把项目跑起来。
>
> 如有翻译不准确之处，欢迎提 Issue 或 PR。

---


## 🚀 中文快速上手（补充导读，非原文）

### 这是什么 / 解决什么问题

这是一个 DESIGN.md 文档合集仓库：DESIGN.md 是一份纯文本（Markdown）的设计系统说明文件，AI 编码代理读取后能生成风格一致的 UI。仓库收录了从真实网站提取、可直接使用的 DESIGN.md 文件（README 徽章显示共 134 份），解决的是「让 AI 生成的前端界面视觉风格统一、有设计深度」的问题。用法是把 DESIGN.md 复制进你的项目，然后让 AI 代理照着它生成页面。

### 快速上手（最短路径）

1. 在下方 Collection 列表中找到目标网站条目，例如 Anthropic 对应 `design-md/anthropic/DESIGN.md`。
2. 打开该文件（部分条目链接指向 `getdesign.md` 站点而非仓库内文件，以条目实际链接为准）。
3. 把 DESIGN.md 复制到你自己的项目根目录。
4. 对你的 AI 编码代理说「build me a page that looks like this」（README 原文示例指令）。
5. 仓库本身没有安装或启动命令——原文未提供明确命令，请参考下方 README 正文。

### 环境要求

- 操作系统：原文未说明（文件为纯 Markdown，理论上不限平台）。
- 硬件：原文未说明。
- 依赖：无需 Figma 导出、无需 JSON schema、无需特殊工具（README 明确说明）。
- 版本要求：原文未说明。
- 需要一个能读取项目文件的 AI 编码代理或 Google Stitch（README 提到这两类读取方）。
- 国内网络环境提示：原文未提及镜像源或加速方案。

### 常见坑与注意事项

- 部分条目的链接指向外部站点 `getdesign.md`（如 Claude、Cursor、Ollama 等），而非仓库内 `design-md/` 目录，取文件时注意区分。
- 仓库只是文档合集，不含可执行代码，不要期待安装包或 CLI。
- 效果依赖所用 AI 代理是否读取并遵循项目根目录的 DESIGN.md，原文未说明对其他工具的支持情况。
- 原文提到可申请特定网站的 DESIGN.md（含私有定制），但未说明费用与交付细节。

---



---

<a href="https://github.com/VoltAgent/voltagent">
     <img width="1500"  alt="claude-skills" src="https://cdn.voltagent.dev/awesome-repo/logo.json.svg" />
</a>


<br/>
<br/>

<div align="center">
    <strong>由开发者导向网站 DESIGN.md 分析精选合集。</strong>
    <br />
    <br />

</div>

<div align="center">

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![DESIGN.md Count](https://img.shields.io/badge/DESIGN.md%20count-134-10b981?style=classic)
[![Last Update](https://img.shields.io/github/last-commit/VoltAgent/awesome-design-md?label=Last%20update&style=classic)](https://github.com/VoltAgent/awesome-design-md)
[![Discord](https://img.shields.io/discord/1361559153780195478.svg?label=&logo=discord&logoColor=ffffff&color=7389D8&labelColor=6A7EC2)](https://s.voltagent.dev/discord)
[![Official MCP Servers](https://img.shields.io/badge/Official-MCP%20Servers-c2410c?style=classic&logo=github&logoColor=white&labelColor=24292f)](https://github.com/VoltAgent/official-mcp-servers)

</div>
</div>

# Awesome DESIGN.md

把 DESIGN.md 复制到你的项目里，告诉你的 AI agent“给我构建一个看起来像这样的页面”，即可生成与设计语言视觉一致的高质量 UI。

基于真实的设计深度构建——包含分析出的模式、token 和规则——用于高质量 UI 生成，而非表面化输出。


## 什么是 DESIGN.md？

DESIGN.md 是一份纯文本设计系统文档，AI agent 读取它来生成一致的 UI。

它就是一个 markdown 文件。无需 Figma 导出，无需 JSON schema，无需特殊工具。把它放到项目根目录，任何 AI 编码 agent 或 Google Stitch 都能立即理解你的 UI 应该长什么样。Markdown 是 LLM 最擅长读取的格式，因此无需解析或配置。

| 文件 | 谁读取 | 定义什么 |
|------|-------------|-----------------|
| `AGENTS.md` | 编码 agent | 如何构建项目 |
| `DESIGN.md` | 设计 agent | 项目应该看起来和感觉如何 |

**本仓库提供可直接使用的 DESIGN.md 文件**，提取自真实网站。

## 请求 DESIGN.md

你可以[请求 DESIGN.md](https://getdesign.md/request) 针对特定网站，包括仅交付给你的私密请求。

<br/>

<a href="https://getdesign.md/website-starter-kit">
<img src="https://cdn.voltagent.dev/awesome-repo/website-starter-kit-banner-dark-0315e5f9c1.png" alt="launchkit"  /><br/>
</a>

<br/>


<div align="center">

<table>
<tr>
<td align="center" width="100%">

<h4>👉 与使用 AI 编码 agent 和网页构建器交付 UI 的开发者、设计师和 vibecoder 一起展示你的产品。</h4>

<sub>GitHub 全球排名 #150。一个被开发者、设计师和 vibecoder 使用的社区资源。</sub>

<a href="https://sponsors.voltagent.dev/#awesome-design-md"><img src="https://img.shields.io/badge/📩_Become_a_Sponsor-Contact_Us-blue?style=for-the-badge&logoColor=white" alt="Become a Sponsor" /></a>


</td>
</tr>
</table>

</div>






## 合集

### AI 与 LLM 平台

- [**Anthropic**](design-md/anthropic/DESIGN.md) - AI 安全实验室。温暖象牙纸色，无衬线引导句接入衬线句子，燕麦色调药丸
- [**Character.AI**](design-md/character/DESIGN.md) - AI 伴侣聊天。安静的锌灰色外壳，单个近黑色药丸 CTA，浮动注册卡片
- [**Claude**](https://getdesign.md/claude/design-md) - Anthropic 的 AI 助手。温暖赤陶色强调，干净的编辑式布局
- [**Cohere**](https://getdesign.md/cohere/design-md) - 企业 AI 平台。鲜艳渐变，数据丰富的仪表盘美学
- [**DeepSeek**](design-md/deepseek/DESIGN.md) - 开放权重 LLM 实验室。淡蓝天空中的玻璃提示框，纤细 Montserrat 标题
- [**ElevenLabs**](https://getdesign.md/elevenlabs/design-md) - AI 语音平台。深色电影感 UI，音频波形美学
- [**Gemini**](design-md/gemini/DESIGN.md) - Google 的 AI 助手。温暖米白聊天外壳，浮动提示药丸，柔和天蓝光晕
- [**Hugging Face**](design-md/huggingface/DESIGN.md) - AI 模型中心。开发者密集的白色中心，黑色药丸按钮，IBM Plex Mono 仓库名
- [**Jobright**](https://getdesign.md/jobright/design-md) - AI 求职平台。春薄荷绿，黑色药丸按钮，压缩 Titillium 标题
- [**LangChain**](design-md/langchain/DESIGN.md) - Agent 工程平台。近黑色画布被冰蓝色点亮，超轻标题，等宽 UI 语调
- [**Midjourney**](design-md/midjourney/DESIGN.md) - AI 图像生成。午夜靛蓝落地页使用 JetBrains Mono，玻璃药丸按钮，近白色应用外壳
- [**Minimax**](https://getdesign.md/minimax/design-md) - AI 模型提供商。大胆深色界面配霓虹强调
- [**Mistral AI**](https://getdesign.md/mistral.ai/design-md) - 开放权重 LLM 提供商。法式极简主义，紫色调
- [**Ollama**](https://getdesign.md/ollama/design-md) - 本地运行 LLM。终端优先，单色简洁
- [**OpenAI**](design-md/openai/DESIGN.md) - AI 研究与产品。编辑式近单色舞台，纸白上的黑墨，全出血图像
- [**OpenCode AI**](https://getdesign.md/opencode.ai/design-md) - AI 编码平台。开发者为中心的深色主题
- [**Perplexity**](design-md/perplexity/DESIGN.md) - AI 答案引擎。近白色应用外壳，青蓝色墨色而非黑色，半透明色调填充
- [**Replicate**](https://getdesign.md/replicate/design-md) - 通过 API 运行 ML 模型。干净白色画布，代码优先
- [**Runway**](https://getdesign.md/runwayml/design-md) - AI 创意工具平台，具有编辑式电影节美学——电影感深色 hero，纸白阅读带，单一专有无衬线字体，纯黑色药丸 CTA。
- [**Together AI**](https://getdesign.md/together.ai/design-md) - 开源 AI 基础设施。技术性蓝图风格设计
- [**v0**](design-md/v0/DESIGN.md) - AI 应用构建器。近单色米白画布，单个提示框，紧凑字距 Geist 标题
- [**VoltAgent**](https://getdesign.md/voltagent/design-md) - AI agent 框架。虚空黑画布，翡翠强调，终端原生
- [**xAI**](https://getdesign.md/x.ai/design-md) - Elon Musk 的 AI 实验室。鲜明单色，未来主义极简

### 开发者工具与 IDE

- [**Bitbucket**](design-md/bitbucket/DESIGN.md) - Git 代码托管。一种饱和 Atlassian 蓝，Charlie Display 标题，药丸 CTA，斜角色带
- [**Cursor**](https://getdesign.md/cursor/design-md) - AI 优先代码编辑器。流畅深色界面，渐变强调
- [**Expo**](https://getdesign.md/expo/design-md) - React Native 平台。深色主题，紧凑字距，代码为中心
- [**GitHub**](design-md/github/DESIGN.md) - 代码托管平台。方格纸网格框架，浅色与纯黑主题，Mona Sans 标题
- [**GitLab**](design-md/gitlab/DESIGN.md) - DevSecOps 平台。方角石墨与纸白色带，GitLab Sans，渐变强调
- [**Jenkins**](design-md/jenkins/DESIGN.md) - 开源自动化服务器。文档优先白色页面，炭灰顶栏，天蓝页脚
- [**Lovable**](https://getdesign.md/lovable/design-md) - AI 全栈构建器。俏皮渐变，友好开发者美学
- [**Nuxt**](design-md/nuxt/DESIGN.md) - Vue 框架。深色原生中性色，Outfit 展示字体，单一薄荷绿强调
- [**Raycast**](https://getdesign.md/raycast/design-md) - 生产力启动器。流畅深色镀铬，鲜艳渐变强调
- [**Replit**](design-md/replit/DESIGN.md) - AI 应用构建器与 IDE。温暖奶油画布，发光提示框，橙色操作，桃色便当瓷砖
- [**Retool**](design-md/retool/DESIGN.md) - 内部工具构建器。温暖炭灰与骨白，浅色 Saans 标题，骨白药丸按钮，发丝网格
- [**Storybook**](design-md/storybook/DESIGN.md) - UI 组件工坊。午夜海军蓝首页配粉色和蓝色光晕，明亮白色目录页
- [**Superhuman**](https://getdesign.md/superhuman/design-md) - 快速邮件客户端。高级深色 UI，键盘优先，紫色光晕
- [**Svelte**](design-md/svelte/DESIGN.md) - Web 框架。编辑式近白纸色，DM Serif Display 标题，手册式阅读页
- [**Tailwind CSS**](design-md/tailwindcss/DESIGN.md) - 实用优先 CSS 框架。带淡线的白色制图纸，巨大紧凑 Inter 标题
- [**Vercel**](https://getdesign.md/vercel/design-md) - 前端部署平台。黑白精准，Geist 字体
- [**Vite**](design-md/vite/DESIGN.md) - 前端构建工具。深色发丝线单元格，颗粒感电紫纹理
- [**Warp**](https://getdesign.md/warp/design-md) - 现代终端。深色类 IDE 界面，基于块的命令 UI

### 后端、数据库与 DevOps

- [**Algolia**](design-md/algolia/DESIGN.md) - 搜索与发现 API。午夜海军蓝色带，紧凑字距 Sora 标题，电蓝渐变 CTA
- [**CircleCI**](design-md/circleci/DESIGN.md) - CI/CD 平台。冷灰色带配深海军蓝面板，浅色 Inter 标题
- [**ClickHouse**](https://getdesign.md/clickhouse/design-md) - 快速分析数据库。黄色强调，技术文档风格
- [**Composio**](https://getdesign.md/composio/design-md) - 工具集成平台。现代深色配彩色集成图标
- [**Databricks**](design-md/databricks/DESIGN.md) - 数据与 AI 平台。白色与暖石色带，深海军蓝绿色区块，DM Sans 与 DM Mono
- [**Docker**](design-md/docker/DESIGN.md) - 容器平台。温暖米白配近黑色和电蓝色带，GT Planar 字体
- [**HashiCorp**](https://getdesign.md/hashicorp/design-md) - 基础设施自动化。企业级干净，黑白
- [**Mixpanel**](design-md/mixpanel/DESIGN.md) - 产品分析。淡色发丝线页面，Garnett 字体，棱镜紫到珊瑚光晕
- [**MongoDB**](https://getdesign.md/mongodb/design-md) - 文档数据库。绿叶品牌，开发者文档聚焦
- [**Netlify**](design-md/netlify/DESIGN.md) - Web 部署平台。大圆角白色舞台，紧凑 Systemia 标题，电青色药丸
- [**Oracle**](https://getdesign.md/oracle/design-md) - 企业云与数据库软件。暖中性阶梯，仅炭灰操作，红色保留给字标
- [**PlanetScale**](design-md/planetscale/DESIGN.md) - 无服务器数据库。纯文本手册外观，单一 16px 等宽字号，ASCII 图表
- [**PostHog**](https://getdesign.md/posthog/design-md) - 产品分析。俏皮刺猬品牌，开发者友好深色 UI
- [**Prisma**](design-md/prisma/DESIGN.md) - TypeScript ORM 与数据库。纸纹上的柔和白色卡片，近黑色药丸，Sora 展示字体
- [**Sanity**](https://getdesign.md/sanity/design-md) - 无头内容平台，具有深色优先的编辑式营销界面——112px 展示字体，IBM Plex Mono 技术眉题，单一珊瑚红强调保留给最高优先级 CTA。
- [**Sentry**](https://getdesign.md/sentry/design-md) - 错误监控。深色仪表盘，数据密集，粉紫强调
- [**Snowflake**](design-md/snowflake/DESIGN.md) - 数据云。白色与冷灰色带，一种天蓝操作色，厚重 Texta 展示字体
- [**Supabase**](https://getdesign.md/supabase/design-md) - 开源 Firebase 替代品。深色翡翠主题，代码优先

### 生产力与 SaaS

- [**Arc**](design-md/arc/DESIGN.md) - Web 浏览器。单页告别信，手写签名带，柔和 Exposure 衬线
- [**Basecamp**](design-md/basecamp/DESIGN.md) - 项目管理。旋转柔和画布上的文档式页面，黄色马克笔高亮
- [**Cal.com**](https://getdesign.md/cal/design-md) - 开源日程安排。干净中性 UI，开发者导向简洁
- [**Gamma**](design-md/gamma/DESIGN.md) - AI 演示。星空海军蓝夜晚到明亮天空渐变，圆润 ES Build 展示字体
- [**GitBook**](design-md/gitbook/DESIGN.md) - 文档平台。纸白页面，温暖近黑色药丸，热橙标题高亮
- [**Intercom**](https://getdesign.md/intercom/design-md) - 客户消息。友好蓝色调，对话式 UI 模式
- [**Linear**](https://getdesign.md/linear.app/design-md) - 面向工程师的项目管理。超极简，精准，紫色强调
- [**Loom**](design-md/loom/DESIGN.md) - 异步视频消息。清爽白纸，自信钴蓝，枕状圆润表面
- [**Mintlify**](https://getdesign.md/mintlify/design-md) - 文档平台。干净，绿色强调，阅读优化
- [**monday.com**](design-md/monday/DESIGN.md) - 工作 OS。厚重 Poppins 展示字体，电靛蓝 CTA，多状态强调色板
- [**Notion**](https://getdesign.md/notion/design-md) - 一体化工作空间。温暖极简主义，衬线标题，柔和表面
- [**Resend**](https://getdesign.md/resend/design-md) - 面向开发者的邮件 API。极简深色主题，等宽强调
- [**SAP**](https://getdesign.md/sap/design-md) - 企业业务软件。白色画布，扁平蓝色带，应用框架镀铬
- [**Todoist**](design-md/todoist/DESIGN.md) - 任务管理器。温暖米白页面，Graphik 标题，单一触感红色操作
- [**Zapier**](https://getdesign.md/zapier/design-md) - 自动化平台。温暖橙色，友好插画驱动

### 设计与创意工具

- [**Airtable**](https://getdesign.md/airtable/design-md) - 电子表格-数据库混合体。多彩，友好，结构化数据美学
- [**Clay**](https://getdesign.md/clay/design-md) - 创意机构。有机形状，柔和渐变，艺术指导布局
- [**Dribbble**](design-md/dribbble/DESIGN.md) - 设计师展示与招聘。画廊优先白色页面，Mona Sans，近黑色药丸，粉色强调
- [**Figma**](https://getdesign.md/figma/design-md) - 协作设计工具。鲜艳多色，俏皮而专业
- [**Framer**](https://getdesign.md/framer/design-md) - 网站构建器。大胆黑蓝，动效优先，设计导向
- [**Miro**](https://getdesign.md/miro/design-md) - 视觉协作。明亮黄色强调，无限画布美学
- [**Sketch**](design-md/sketch/DESIGN.md) - Mac 设计工具。Reckless 衬线配 Inter，柔和灰色画布，光泽黑色药丸配柔和光晕
- [**Webflow**](https://getdesign.md/webflow/design-md) - 可视化网页构建器。蓝色强调，精致营销网站美学

### 金融科技与加密

- [**Binance**](https://getdesign.md/binance/design-md) - 加密交易所。单色上的大胆 Binance 黄，交易大厅紧迫感
- [**Chase**](design-md/chase/DESIGN.md) - 消费银行。饱和 Chase