---
name: "开发者生态报告演示文稿"
name_en: "Developer Ecosystem Report Deck"
colors:
  swiss_bone: "#F5F4EF"
  jet_ink: "#111214"
  slate_caption: "#555962"
  signal_vermilion: "#E54826"
  grid_cobalt: "#2155CD"
  hairline_rule: "#D8D6CE"
typography:
  monumental_swiss_cover_title_slide_headlines: { family: "Space Grotesk", weights: [600, 700] }
  key_takeaways_annotations_speaker_notes: { family: "Inter", weights: [400, 500, 600] }
  slide_indices_01_10_percentages_ms_latencies_salary_bands: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 桌面端严格居中呈现 16:9 宽屏瑞士制图画布且零纵向裁切；390x844 移动端自适应为流畅纵向堆叠；支持无瑕的 @media print 横向一页一帧分页打印。"
radius: "图表与卡片采用锐利的 2px-4px 瑞士网格圆角，悬浮演示 HUD 采用 8px 圆角。"
---

# 开发者生态报告演示文稿 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瑞士骨白** `#F5F4EF` — 温润典藏专著浅色幻灯片画布
- **曜石墨黑** `#111214` — 粗体无衬线主标题、坐标轴及深色对比页底色
- **板岩注灰** `#555962` — 调研方法说明、脚注及图表副标题
- **信号朱红** `#E54826` — 主高亮数据系列、激活态标签与演示进度细线
- **网格钴蓝** `#2155CD` — 次级对比数据系列与 AI 工作流指标
- **细线标尺** `#D8D6CE` — 精密的 1px 瑞士排版网格线

## 字体排版
- **宏大瑞士风封面标题与单页主标题** — Space Grotesk（OFL），字重 600/700。请自托管字体文件。
- **核心洞察、批注说明与演讲者备注** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **页码索引（01 / 10）、百分比、毫秒延迟与薪酬区间** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端严格居中呈现 16:9 宽屏瑞士制图画布且零纵向裁切；390x844 移动端自适应为流畅纵向堆叠；支持无瑕的 @media print 横向一页一帧分页打印。
- 圆角：图表与卡片采用锐利的 2px-4px 瑞士网格圆角，悬浮演示 HUD 采用 8px 圆角。

## 动效语言
- 利落的 260ms 水平位移/交叉淡入翻页过渡，遵循 prefers-reduced-motion
- 在第 04、05、06 与 08 页切换群体筛选器时，SVG 柱宽、散点与曲线呈现丝滑动态过渡

## 视觉与图像风格
100% 锐利精准的纯代码瑞士风数据可视化：带精密网格遥测感的几何排版封面视觉、交互式 SVG 横向分组采用率条形图、延迟分布散点/曲线图与清爽矩阵表格。零外部摄影图或图表 CDN。

## 品牌语气
理性剖析、犀利克制、权威可信且极具编辑感——犹如一本标志性的工程研究专刊。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/developer-ecosystem-report-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
