---
name: "AI Agent 创业公司落地页"
name_en: "AI Agent Startup Landing Page"
colors:
  void: "#07090D"
  panel: "#0D1218"
  raised: "#121922"
  line: "#1E2833"
  line_strong: "#2B3846"
  text: "#E8EEF5"
  muted: "#8A97A8"
  faint: "#566375"
  signal: "#2EE6D6"
  signal_deep: "#14A99C"
  done: "#8B7CFF"
  done_deep: "#5B4BDB"
  amber: "#F5B84B"
typography:
  display_h1_h2_step_titles_tier_names_card_titles_the_wordmark: { family: "Space Grotesk", weights: [500, 600] }
  text_body_leads_nav_buttons_faq_form_fields: { family: "Inter", weights: [400, 500, 600] }
  mono_eyebrows_node_labels_task_ids_and_chips_metric_values_prices_billing_lines_footnotes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "8px 基础网格。容器最大宽度 1200px，左右内边距移动端 20px / 桌面端（>=640px）32px。区块上下内边距桌面端 128px，768px 以下 88px。卡片内边距 28–32px，网格间距 12–20px，页眉高 64px。"
radius: "卡片与面板 14px，CTA 面板 20px，按钮与输入框 10px，集成磁贴 12px，字母徽章与图标底块 10px，任务卡片 10px，状态标签、胶囊与计费切换器 999px。"
---

# AI Agent 创业公司落地页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **虚空黑 Void** `#07090D` — 页面背景、输入框背景、Signal 按钮文字。
- **面板黑 Panel** `#0D1218` — 节点核心、卡片基底（玻璃质感配方中使用 rgba(13,18,24,0.72)）、切换开关轨道。
- **浮层灰 Raised** `#121922` — 图标底块、字母徽章、切换开关滑块、眉标胶囊填充、悬停底色。
- **细线灰 Line** `#1E2833` — 1px 边框、分割线、基础连线描边、进度轨道。
- **强线灰 Line Strong** `#2B3846` — 节点描边、按钮轮廓、输入框边框、徽标连线。
- **亮白 Text** `#E8EEF5` — 标题、正文强调文字、指标数值、价格数字。
- **雾灰 Muted** `#8A97A8` — 正文、导语、导航链接、节点标签、排队中状态标签。
- **淡灰 Faint** `#566375` — 等宽元信息、任务 ID、脚注、页脚列标题。
- **信号青 Signal** `#2EE6D6` — 唯一电光强调色：激活路径及发光效果、运行中状态标签、主按钮、眉标、勾选图标、进度轨填充、高亮节点、迷你折线图、焦点环。
- **深信号青 Signal Deep** `#14A99C` — 主按钮悬停与按下状态；连线发光渐变终点色。
- **完成紫 Done** `#8B7CFF` — 用于已完成状态的第二色相：已完成状态标签、任务完成圆点、审核节点徽章、「省 20%」标签、主标题渐变终点色。
- **深完成紫 Done Deep** `#5B4BDB` — 首屏节点图后方的次级光晕（rgba(139,124,255,0.11)）及紫色元素按下状态。
- **琥珀黄 Amber** `#F5B84B` — 仅用于「待审核（review）」任务状态及表单校验提示。

## 字体排版
- **展示字体：H1、H2、步骤标题、套餐名、卡片标题、文字标识** — Space Grotesk（OFL），字重 500/600。请自托管字体文件。
- **正文字体：正文、导语、导航、按钮、常见问题、表单字段** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **等宽字体：眉标、节点标签、任务 ID 与状态标签、指标数值、价格、计费说明、脚注** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：8px 基础网格。容器最大宽度 1200px，左右内边距移动端 20px / 桌面端（>=640px）32px。区块上下内边距桌面端 128px，768px 以下 88px。卡片内边距 28–32px，网格间距 12–20px，页眉高 64px。
- 圆角：卡片与面板 14px，CTA 面板 20px，按钮与输入框 10px，集成磁贴 12px，字母徽章与图标底块 10px，任务卡片 10px，状态标签、胶囊与计费切换器 999px。

## 动效语言
- 性能准则：HTML 元素仅对 transform 和 opacity 做动画（节点图内另加 SVG stroke-opacity、transform 与路径 d）；目标 60fps；绝不直接对布局属性或 box-shadow 做动画（改用伪元素不透明度）。
- Lenis 平滑滚动（duration 1.1，默认缓动）通过 GSAP ticker 与 ScrollTrigger 同步；减弱动效模式下不创建。
- 首屏节点图循环基于 requestAnimationFrame 与 getPointAtLength 驱动，离开视口或在后台标签页时自动暂停。
- 吸顶式「规划/执行/审核」区块：ScrollTrigger pin、scrub 0.6、吸附到步骤标签；节点坐标补间移动且每帧重算连线路径。
- 入场动画：上移 24px 淡入，0.7s power3.out，交错 0.08s，每个元素仅触发一次。
- 进入视口时触发计数滚动与迷你折线描边；切换计费周期时价格数字补间过渡；集成墙每 6 秒执行一次 CSS 关键帧对角扫光。
- prefers-reduced-motion：禁用 Lenis、禁用吸顶（改为纵向堆叠步骤卡片配静态节点图）、首屏节点图静态停驻四张任务卡、关闭循环与脉冲动画、数值直接呈现终态。

## 视觉与图像风格
不使用任何照片或位图。所有视觉元素均由代码绘制：节点图、发光滤镜、点阵网格、径向光晕、迷你折线图、CTA 装饰节点图、图形标识与 favicon，配合 Lucide 图标表现智能体角色、功能项与界面符号。集成磁贴采用虚构工具的双字母徽章，绝不使用真实品牌 Logo。

## 品牌语气
冷静、精准、具工程感。短促的陈述句、确切的数字与任务名称，无夸大口号，无感叹号。整体界面如同一座仪表精良的控制室：近黑底色、纤细线条、等宽标签与一抹电光青强调色。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ai-agent-startup-landing-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
