---
name: "地热锂卤水提案演示"
name_en: "Geothermal Lithium Brine Deck"
colors:
  salt_flat_limestone: "#F6F5F0"
  deep_geothermal_teal: "#0D2B2E"
  mineral_brine_cyan: "#0E7C86"
  oxidized_copper: "#C86428"
  basalt_slate_ink: "#162022"
  evaporite_hairline: "#DCE2E0"
typography:
  editorial_serif_slide_headlines_mineral_chapter_titles: { family: "Fraunces", weights: [500, 600, 700] }
  executive_prose_diagram_labels_speaker_notes: { family: "Inter", weights: [400, 500, 600, 700] }
  telemetry_readouts_94_2_210_mg_l_3_840_t_01_10: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 桌面端采用居中视口锁定 16:9 舞台，四周保留 48px–56px 瑞士留白边距并配 44px 底部演示控制条；390x844 移动端切换为纵向堆叠幻灯片。"
radius: "利落的 4px–6px 工程面板圆角与 2px 表格式遥测徽章圆角。"
---

# 地热锂卤水提案演示 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **盐湖石灰岩** `#F6F5F0` — 技术、财务与化验页的明亮日光幻灯片画布底色
- **深地热矿脉青** `#0D2B2E` — 封面页、原理图高对比舞台与结尾融资页深色底色
- **矿脉卤水青** `#0E7C86` — 吸附流向矢量线、DLE 成本柱状条及选中态遥测节点
- **氧化铜橙** `#C86428` — 换热器高亮标记、高温遥测读数与视觉对比强调色
- **玄武岩墨灰** `#162022` — 主衬线标题与高对比度正文文字
- **蒸发岩细线** `#DCE2E0` — 1px 瑞士工程分割线与化验表格边框

## 字体排版
- **编辑级衬线幻灯片主标题与矿物章节标题** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **高管摘要正文、图表标注与演讲备注** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **遥测数值读数（`94.2%`、`210 mg/L`、`$3,840/t`、`01 / 10`）** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端采用居中视口锁定 16:9 舞台，四周保留 48px–56px 瑞士留白边距并配 44px 底部演示控制条；390x844 移动端切换为纵向堆叠幻灯片。
- 圆角：利落的 4px–6px 工程面板圆角与 2px 表格式遥测徽章圆角。

## 动效语言
- 利落的 220ms cubic-bezier(0.22, 1, 0.36, 1) 水平翻页过渡
- 点击检视闭环阶段时，SVG 虚线卤水循环管路呈现平滑脉动流向动画（遵循 prefers-reduced-motion 减弱动效偏好）

## 视觉与图像风格
100% 确定性矿物工程 SVG 工艺原理图、成本曲线图与化验数据表（零外部图片文件）。

## 品牌语气
矿物科学机构专著风——明亮的盐湖石灰岩底色、深邃地热青绿强调色、氧化铜热交换器高亮色，以及极致利落的瑞士网格数据表。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/geothermal-lithium-brine-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
