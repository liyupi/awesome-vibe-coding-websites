---
name: "年度报告数据故事"
name_en: "Annual Report Data Story"
colors:
  paper: "#F4EFE6"
  paper_deep: "#EAE3D6"
  ink: "#14171F"
  slate: "#5A5E66"
  stone: "#A9A294"
  hairline: "#D3CBBC"
  cobalt: "#1A3FE0"
typography:
  display_big_numerals_headlines_chart_values_at_28px_and_above: { family: "Bodoni Moda Variable", weights: [500] }
  long_read_letter_lede_takeaway_sentences_pull_quote_in_italic: { family: "Newsreader Variable", weights: [400, 500] }
  interface_rail_labels_axis_text_tables_and_buttons_always_with_tabular_nums: { family: "IBM Plex Sans", weights: [400, 500, 600] }
spacing: "封面之后的所有章节位于主内容栏，1024px 及以上左侧留出 200px 导览边距，内边距 48px；低于 1024px 时左边距为 0，内边距 16px。章节上下内边距在桌面端为 144px，移动端为 88px。分隔线统一为 1px 细线灰。"
radius: "全站锐利直角：图片、图表、柱体与面板均为 0px，仅按钮使用 2px 圆角。"
---

# 年度报告数据故事 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纸白（Paper）** `#F4EFE6` — 页面背景色，以及照片和钴蓝底上的反白文字色
- **深纸灰（Paper Deep）** `#EAE3D6` — 交替数据面板与环形图章节背景
- **墨黑（Ink）** `#14171F` — 正文、大数字、主图表折线与柱体
- **岩灰（Slate）** `#5A5E66` — 次级文本、坐标轴标签与环形图第三扇区
- **暖石灰（Stone）** `#A9A294` — 底层虚影折线、上年柱体、环形图第四扇区及地图陆地点阵
- **细线灰（Hairline）** `#D3CBBC` — 1px 分隔线、图表网格线与左侧导览轨道
- **钴蓝（Cobalt）** `#1A3FE0` — 唯一强调色：激活折线、高亮柱体与扇区、地图标记点、按钮以及收尾下载章节

## 字体排版
- **展示标题：大号数字、章节标题、28px 及以上的图表数值** — Bodoni Moda Variable（OFL），字重 500。请自托管字体文件。
- **长文阅读：致信正文、导语、核心结论句、斜体引语** — Newsreader Variable（OFL），字重 400/500。请自托管字体文件。
- **界面信息：导览栏、标签、坐标轴文字、表格与按钮，全程启用 tabular-nums** — IBM Plex Sans（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：封面之后的所有章节位于主内容栏，1024px 及以上左侧留出 200px 导览边距，内边距 48px；低于 1024px 时左边距为 0，内边距 16px。章节上下内边距在桌面端为 144px，移动端为 88px。分隔线统一为 1px 细线灰。
- 圆角：全站锐利直角：图片、图表、柱体与面板均为 0px，仅按钮使用 2px 圆角。

## 动效语言
- 默认缓动曲线 power3.out，时长 0.5 至 1.2s。文字以向上 24px 伴随淡入登场，绝无回弹效果。除折线图步进、视差与导览进度条随双向滚动联动外，其余触发器均仅播放一次。
- 数字递增（Count-up）：当面板顶部抵达视口 65% 处时，以 1.6s power2.out 从 0 递增至最终值。每个数字在单一网格单元格内叠加于一份不可见的终值副本之上，确保跳动过程中宽度恒定不抖动。
- 减弱动态效果：所有数字直接显示终值，折线图完整绘出并高亮最后一年，柱状图与环形图保持完成态，地图点阵与标记静止呈现无脉冲，关闭视差与平滑滚动。滚动经过折线图注释时仍切换高亮态但无过渡动画，导览栏仍正常更新。

## 视觉与图像风格
三张同一场蓝调时刻拍摄的纪实风格摄影，搭配一张风格统一的肖像照——深邃蓝调阴影、温暖钠灯光晕与细腻胶片颗粒。画面全部直角裁切且不叠加任何滤镜。所有图表、点阵地图、手写签名与图标均以代码编写内联 SVG 呈现。

## 品牌语气
平实、精准、略带克制的冷峻感，宛如资深商业编辑的手笔。短句行文、采用真实计量单位、剔除公关套话，读来绝不似监管合规申报文件。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/annual-report-data-story · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
