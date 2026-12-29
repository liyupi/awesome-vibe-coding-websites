---
name: "工作室客户新年致谢微站"
name_en: "Client New Year Thank You Microsite"
rounded: "full"
colors:
  cotton_rag_paper: "#F7F3EA"
  archival_vellum: "#EFE9DC"
  botanical_pine: "#163028"
  burnished_copper: "#B55E34"
  editorial_charcoal: "#191C1A"
  muted_graphite: "#525A55"
  hairline_linen: "#D5CDBE"
typography:
  editorial_headlines_personalized_greetings_pull_quotes_and_voucher_titles: { family: "Newsreader", weights: [400, 500, 600] }
  body_prose_navigation_links_milestone_breakdowns_and_modal_form_labels: { family: "Inter", weights: [400, 500, 600] }
  quarterly_indices_q1_q4_kpi_telemetry_figures_url_hash_preview_and_voucher_serial_numbers: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "沉静瑞士编辑专刊网格：居中容器 max-w-6xl（1152px），移动端 24px / 桌面端 48px 水平内边距，88px 至 120px 章节垂直节奏，辅以 1px #D5CDBE 极细分割线与宽裕卡片内边距（28px–40px）。"
radius: "雅致印刷文具几何形态：编辑画框、里程碑卡片与按钮采用 4px 微圆角；9999px 全圆角严格限定于客户切换胶囊、专业筛选标签与顶栏音效开关。"
---

# 工作室客户新年致谢微站 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **棉浆典藏纸** `#F7F3EA` — 带极微纤维肌理的主暖调档案纸页面画布
- **暖调羊皮纸** `#EFE9DC` — 抬升层里程碑画框、客户切换栏、签名信笺与礼券卡纸表面
- **植物深松绿** `#163028` — 沉静典雅的工作室传承绿，用于首屏烫铜纪念卡、主行动按钮、手写墨迹与礼券印章
- **复古暖铜褐** `#B55E34` — 温润活版赤陶铜强调色，用于 Q1–Q4 章节眉标、烫铜边框、指标下划线与激活态高亮
- **编辑炭墨** `#191C1A` — 暖纸上的高对比主衬线标题与正文文字（满足 WCAG AAA 对比度）
- **静谧石墨** `#525A55` — 次级说明文字、里程碑元数据与克制工作室注脚（暖纸上满足 WCAG AA 对比度）
- **细线亚麻** `#D5CDBE` — 1px 精细建筑分割线、票券虚线撕口与柔和卡片边框

## 字体排版
- **编辑大标题、个性化问候语、引言与礼券主标题** — Newsreader（OFL），字重 400/500/600。请自托管字体文件。
- **正文叙述、导航链接、里程碑拆解与弹窗表单标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **季度索引（Q1–Q4）、核心指标遥测数字、URL 哈希预览与礼券编码** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：沉静瑞士编辑专刊网格：居中容器 max-w-6xl（1152px），移动端 24px / 桌面端 48px 水平内边距，88px 至 120px 章节垂直节奏，辅以 1px #D5CDBE 极细分割线与宽裕卡片内边距（28px–40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：零外部图库照片。全站视觉水准由出版级内联 SVG 编辑图版奠定：首屏罗盘玫瑰烫铜纪念卡配 Q1–Q4 协作势能折线、四张季度里程碑定制架构/界面遥测图版、每位团队成员专属的细线墨绘工作室印章与原创多笔画手写体 SVG 签名，以及内置离线可扫二维码的活版印刷优先冲刺礼券。

## 形状与圆角
- 圆角规范：雅致印刷文具几何形态：编辑画框、里程碑卡片与按钮采用 4px 微圆角；9999px 全圆角严格限定于客户切换胶囊、专业筛选标签与顶栏音效开关。（规范档位：`full`）

## 动效语言
- 首屏深松绿烫铜纪念卡随指针轻盈微倾（最大 ±3.5deg）并滑过温润铜箔光泽。
- 切换客户档案或输入自定义 #client= 名称时，个性化标题、核心数据与礼券抬头在 220ms 内顺滑切换，并伴随轻柔棉纸触感 Web Audio 反馈。
- 团队成员手写体 SVG 签名默认 100% 清晰可见且不阻塞首屏渲染；鼠标悬停卡片或点击重播手写签名时流畅重演 stroke-dashoffset 落笔书写轨迹。
- 打开优先冲刺礼券领取弹窗时以 240ms cubic-bezier(0.22, 1, 0.36, 1) 优雅浮起；确认领取后铜箔 CLAIMED 印章以清脆弹簧阻尼盖印，并奏响温润泛音。
- 在 prefers-reduced-motion 环境下，所有动效自动降级为利落的即时状态切换。

## 品牌语气
温润活版印刷编辑格调、克制沉稳的工作室手作质感、真挚自然的人文谢意与摒弃套话的精准表达。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/client-new-year-thank-you-microsite · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
