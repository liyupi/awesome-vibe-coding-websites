---
name: "海底光缆网络演示文稿"
name_en: "Subsea Fiber Cable Network Deck"
colors:
  abyssal_trench_navy: "#07111C"
  hydrographic_paper: "#F4F6F8"
  bioluminescent_cyan: "#0EA5E9"
  repeater_signal_coral: "#F0523A"
  slate_grid_ink: "#0F1B2A"
  trench_isobar_line: "#1C324A"
typography:
  monumental_slide_headlines_corridor_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  concise_thesis_body_copy_executive_bullets_speaker_notes: { family: "Inter", weights: [400, 500, 600] }
  optical_telemetry_480_tbps_52_4_ms_4_820_m_depth_slide_index_01_09: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "在 1440x900 视口中居中呈现视口锁定的 16:9 演示画布，搭配宽裕的瑞士安全边距（48px–64px）与纤细的 44px 演示控制栏；390x844 移动端平滑降级为清晰纵向滚动视图。"
radius: "锐利建筑感 2px–6px 工程面板与 1px 利落遥测徽标。"
---

# 海底光缆网络演示文稿 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深渊海沟蓝** `#07111C` — 深色主视觉页、外部影院黑边及水深海图画布
- **水文图纸白** `#F4F6F8` — 交替出现的瑞士日间工程与财务分析页
- **生物荧光青** `#0EA5E9` — 活跃光缆主干矢量、实时时延高亮与进度条滑块
- **中继信号珊瑚红** `#F0523A` — 海底分支单元、抗故障韧性标记与关键提示标注
- **板岩网格墨** `#0F1B2A` — 浅色页高对比度排版文字与精密表格边框
- **海沟等压线** `#1C324A` — 细微的 1px 水文等深线与工程网格细线

## 字体排版
- **宏大幻灯片主标题与走廊标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **精炼论点正文、高管要点与演讲者备注** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **光学遥测数值（`480 Tbps`、`52.4 ms`、`4,820 m 水深`、页码索引 `01 / 09`）** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：在 1440x900 视口中居中呈现视口锁定的 16:9 演示画布，搭配宽裕的瑞士安全边距（48px–64px）与纤细的 44px 演示控制栏；390x844 移动端平滑降级为清晰纵向滚动视图。
- 圆角：锐利建筑感 2px–6px 工程面板与 1px 利落遥测徽标。

## 动效语言
- 利落的水平幻灯片交叉位移切换（`240ms cubic-bezier(0.22, 1, 0.36, 1)`）
- 沿 SVG 海底干线路由流动的细腻光脉冲动效，以及交互式同心光缆结构层高亮反馈

## 视觉与图像风格
100% 确定性水文测绘 SVG 水深图、工程光缆横截面与财务图表（零外部图片文件）。

## 品牌语气
水文测绘瑞士工程专著风——深渊板岩海军蓝画布与清爽海图白分析页交替排布，点缀海洋青色光脉冲束与朱红中继器标记。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/subsea-fiber-cable-network-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
