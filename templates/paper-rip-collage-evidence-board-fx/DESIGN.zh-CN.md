---
name: "撕纸拼贴线索墙转场动效"
name_en: "Paper Rip Collage Evidence Board FX"
rounded: "full"
colors:
  warm_archival_cork: "#C4A47C"
  aged_newsprint_paper: "#F4ECD8"
  exposed_paper_pulp: "#FDFBF4"
  pressroom_charcoal_ink: "#1A1918"
  investigative_crimson_yarn: "#B91C1C"
  antique_brass_pin: "#C99A3B"
  highlighter_amber_wash: "#F2C94C"
  slate_archival_felt: "#171B22"
  aged_manila_folio: "#E4D4B5"
typography:
  torn_newspaper_clipping_headlines_and_masthead_banners: { family: "Playfair Display", weights: [700, 900] }
  bottom_floating_chrome_pills_customization_drawer_inputs_and_modal_tabs: { family: "Inter", weights: [400, 500, 600] }
  exhibit_captions_file_serial_tags_transcript_excerpts_timecode_and_code_snippets: { family: "IBM Plex Mono", weights: [400, 500, 700] }
spacing: "全视口 100vw x 100vh 零外边距拼贴舞台；剪报与证物卡片在中央 84% 安全区内错落叠放并保有呼吸感；底部悬浮舞台控制条距底边 16px。"
radius: "撕纸边缘严格保持零圆角（程序化多阶锯齿多边形顶点），即影相框采用利落的 2px 切角，底部控制条采用 9999px 全圆角胶囊按钮与 14px 圆角磨砂悬浮抽屉。"
---

# 撕纸拼贴线索墙转场动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖调档案软木板** `#C4A47C` — 暖软木纸张基底下带细腻斑驳有机纹理的主底板色
- **做旧新闻纸** `#F4ECD8` — 中央撕纸剪报与即影相框证物卡的柔和暖黄纸底色，配微毛边肌理
- **撕口原生纸浆** `#FDFBF4` — 每一处程序化撕纸锯齿边缘外露的白色纤维斜切边色
- **印厂碳墨黑** `#1A1918` — 高对比度报刊大标题、矢量示意图线条、涂黑保密条与等宽抄录文字色
- **调查绯红毛线** `#B91C1C` — 串联黄铜图钉的动态悬链红线、印章朱红墨迹与激活线索标注色
- **复古黄铜图钉** `#C99A3B` — 固定剪报与毛线锚点的金属径向渐变图钉帽色
- **琥珀荧光标记** `#F2C94C` — 扫过核心标题关键词的半透明斜头荧光笔涂抹色
- **深岩档案毛毡** `#171B22` — 适用于深邃悬疑氛围的可选高对比度深色毛毡线索板底色
- **陈旧牛皮档案袋** `#E4D4B5` — 可选暖调牛皮纸底板，搭配档案钴蓝棉线（#1D4ED8）

## 字体排版
- **撕纸报刊主标题与报头横幅** — Playfair Display（OFL），字重 700/900。请自托管字体文件。
- **底部悬浮控制胶囊、自定义抽屉输入项与弹窗标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **证物标注、档案编号标签、笔录摘录、时间码与代码片段** — IBM Plex Mono（OFL），字重 400/500/700。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100vw x 100vh 零外边距拼贴舞台；剪报与证物卡片在中央 84% 安全区内错落叠放并保有呼吸感；底部悬浮舞台控制条距底边 16px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创 HTML5 Canvas 2D 混合媒介绘制：离屏缓存的档案纸纤维噪点、软木/毛毡编织肌理、带外露白纸浆边的多顶点毛边撕纸轮廓、半透明斜贴美纹纸胶带、相框内带半调网点阴影的矢量港口/信号塔/金库示意图、黑墨保密涂改条、金属黄铜图钉与双层投影绞合毛线，零外部照片或扫描件。

## 形状与圆角
- 圆角规范：撕纸边缘严格保持零圆角（程序化多阶锯齿多边形顶点），即影相框采用利落的 2px 切角，底部控制条采用 9999px 全圆角胶囊按钮与 14px 圆角磨砂悬浮抽屉。（规范档位：`full`）

## 动效语言
- 由 renderCollageFrame(t) 中时间 t 严格驱动的 8.0 秒无缝确定性循环：t=0.0s 时肌理牛皮纸封面已沿锯齿对角撕裂线拉开一角露出中央主标题剪报，并在 t=1.10s 前完成带逼真卷边阴影的撕纸剥离。
- t=1.15s 至 t=2.85s 之间，三张证物卡片（[CLUE_ONE]、[CLUE_TWO]、[CLUE_THREE]）以富有定格动画触感的节奏错落拍落钉牢，伴随微妙阶梯微倾角与利落的黄铜图钉投影落位。
- 斜头琥珀荧光笔划痕横扫 [HEADLINE] 下方，红色橡胶印章（「已核验 // 档案 #408」）以阻尼冲击缩放盖印落纸。
- t=2.90s 至 t=5.20s 之间，多股质感绯红悬链毛线从中央图钉顺滑吐线伸展至各证物节点，收紧时带轻柔弹性晃动，并在下方剪报上投射柔和偏移阴影。
- t=5.20s 至 t=7.25s 之间，平滑的编辑部推拉镜头巡游互联线索群，随后一张崭新的毛边牛皮纸撕裂横扫画面，完成无缝 8.0s 循环。

## 品牌语气
充满物理触感的档案新闻美学，结合利落的报刊铅字排版、温润手工纸张质感与克制紧凑的调查悬疑张力。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/paper-rip-collage-evidence-board-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
