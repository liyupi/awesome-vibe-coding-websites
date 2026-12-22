---
name: "新闻杂志首页"
name_en: "News Magazine Homepage"
colors:
  paper: "#FAF8F2"
  panel: "#FFFFFF"
  line: "#D9D4C7"
  line_2: "#1E1B16"
  ink: "#1E1B16"
  soft_ink: "#5D594E"
  red: "#B3282D"
  red_deep: "#8E1F23"
  red_mist: "#F6E7E4"
  slate_ink: "#1A1210"
  good: "#3E7A52"
typography:
  display_the_nameplate_lead_headline_section_front_headlines_playfair_display_heavy_and_institutional: { family: "Playfair Display", weights: [700, 900] }
  article_serif_article_body_standfirsts_pull_quotes_pt_serif: { family: "PT Serif", weights: [400, 700] }
  sans_kickers_bylines_section_bars_captions_ui_inter: { family: "Inter", weights: [400, 500, 600] }
spacing: "8px 基准单位。容器最大宽 1280px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px；文章阅读栏最大宽 680px 并控制行长约 34ch。首页为 12 栏网格，栏间距 24px，以真实的 1px 细栏线边框分隔而非单纯留白——还原大报气质。各版块纵向间隔 40px。字号阶梯：报头 Playfair 900 clamp(44px, 7vw, 84px) 字距 -0.01em；头版大标题 Playfair 900 clamp(32px, 4.6vw, 56px) 行高 1.04；版块主卡标题 Playfair 700 24px；标题列表行 PT Serif 700 17px；导语 PT Serif 斜体 17px 柔和墨灰；文章正文 PT Serif 18px / 1.75；眉标 Inter 600 11px 大写风格、字距 0.18em 报刊红；署名 Inter 500 12.5px 柔和墨灰；图注 Inter 400 12.5px 柔和墨灰。按钮：高 44px，Inter 600 13.5px；主按钮报刊红底配白字。输入框：高 44px，纯白底，1px 细栏线边框，聚焦切换报刊红边框 + 2px 偏移外环。全局焦点环：2px 报刊红轮廓、偏移 3px。"
radius: "全站统一 2px——忠实于纸媒印刷而非应用界面。订阅框与事实资料框同样采用 2px。"
---

# 新闻杂志首页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **报纸暖白** `#FAF8F2` — 全站页面背景——温润的旧新闻纸色调。
- **卡片纯白** `#FFFFFF` — 周报订阅框与事实资料框。
- **细栏线** `#D9D4C7` — 1px 细线：版面网格、栏线与分隔线。
- **粗栏线** `#1E1B16` — 报头 2px 粗横线与各版块顶部压题线。
- **油墨黑** `#1E1B16` — 标题与正文主油墨色。
- **柔和墨灰** `#5D594E` — 导语、记者署名、图注与栏目眉标。
- **报刊红** `#B3282D` — 唯一强调色：眉标竖条、首字下沉、引言粗线、链接、主按钮与焦点环。
- **深报刊红** `#8E1F23` — 悬停与按压状态。
- **淡红雾** `#F6E7E4` — 版块标签底色与选中状态。
- **深褐墨** `#1A1210` — 红色填充表面上的深色文字。
- **订阅绿** `#3E7A52` — 周报订阅成功提示文案。

## 字体排版
- **展示字体：报头名牌、头版大标题、版块头条——厚重且具权威感的 Playfair Display** — Playfair Display（OFL），字重 700/900。请自托管字体文件。
- **正文衬线：文章正文、导语、摘录引言——PT Serif** — PT Serif（OFL），字重 400/700。请自托管字体文件。
- **无衬线界面：眉标、署名、版块导航栏、图注与界面控件——Inter** — Inter（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。容器最大宽 1280px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px；文章阅读栏最大宽 680px 并控制行长约 34ch。首页为 12 栏网格，栏间距 24px，以真实的 1px 细栏线边框分隔而非单纯留白——还原大报气质。各版块纵向间隔 40px。字号阶梯：报头 Playfair 900 clamp(44px, 7vw, 84px) 字距 -0.01em；头版大标题 Playfair 900 clamp(32px, 4.6vw, 56px) 行高 1.04；版块主卡标题 Playfair 700 24px；标题列表行 PT Serif 700 17px；导语 PT Serif 斜体 17px 柔和墨灰；文章正文 PT Serif 18px / 1.75；眉标 Inter 600 11px 大写风格、字距 0.18em 报刊红；署名 Inter 500 12.5px 柔和墨灰；图注 Inter 400 12.5px 柔和墨灰。按钮：高 44px，Inter 600 13.5px；主按钮报刊红底配白字。输入框：高 44px，纯白底，1px 细栏线边框，聚焦切换报刊红边框 + 2px 偏移外环。全局焦点环：2px 报刊红轮廓、偏移 3px。
- 圆角：全站统一 2px——忠实于纸媒印刷而非应用界面。订阅框与事实资料框同样采用 2px。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1)。纸张应沉稳落定，绝不弹跳。
- 显现：报道区块进入视口时在 450ms 内轻升 8px 显现（Motion whileInView，仅一次）；首页按网格行错峰 60ms。
- 头版主图：初始从 scale 1.02 用 1400ms 缓缓落定至 1.0，随后静止。
- 标题行悬停：PT Serif 标题行左侧的报刊红索引竖条在 140ms 内向右轻移 4px，文字墨色保持不变——下划线仅通过 .link-draw 应用于链接。
- SlimBar 精简吸顶条：触发时用 200ms 从 translateY -100% 滑入至 0；报头回到视口后再次隐藏。
- 订阅提交：用 240ms 交叉淡入为订阅绿成功提示（原内容 220ms 淡出）。
- 文章页：文章头信息轻升 8px 落定；首字下沉与摘录引言随各自段落显现；事实资料框轻滑 6px 入位。
- prefers-reduced-motion: reduce——取消显现、主图落定与红条位移，一切保持静止。在 index.css 中使用 CSS @media 并在组件中配合 Motion 的 useReducedMotion。

## 视觉与图像风格
六张为本模板统一定制的纪实编辑摄影：自然环境光下的虚构城市抓拍——河岸晨市、市政厅楼梯间、铅字印刷厂压印机、昏暗小剧场观众（面孔模糊不可辨）、暮色商业主街、图书馆阅览室。无可读文字、无商标、无任何可识别人物（人群面孔保持模糊）。照片采用 object-fit: cover、2px 圆角、1px 细栏线描边；图注用 Inter 12.5px 柔和墨灰并附示例署名「纪事报摄影部（虚构）」。图标仅使用 lucide-react，描边宽度 1.75。favicon 为手绘 SVG。

## 品牌语气
传统周报的克制与冷幽默：平实陈述、温和机智、绝不做标题党。用标题本身承载报刊声线。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/news-magazine-homepage · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
