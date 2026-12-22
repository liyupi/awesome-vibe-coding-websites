---
name: "寻路算法可视化器"
name_en: "Pathfinding Algorithms Visualizer"
colors:
  drafting_paper: "#FAFAF7"
  ink_slate: "#1F2430"
  frontier_teal: "#2BB3A3"
  visited_lavender: "#B9A7FF"
  route_orange: "#FF7A1A"
typography:
  display_title_section_headings: { family: "Plus Jakarta Sans", weights: [600, 700] }
  explanatory_prose_controls: { family: "Inter", weights: [400, 500, 600] }
  pseudocode_coordinates_counters: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "利落顶部工作台导航 + 紧凑工具栏 + 响应式 12 列工作区，将交互式方格/六边形画布与实时指标及行高亮伪代码并列呈现。"
radius: "12px 利落制图卡片配 1px 12% 透明度墨色细线；画笔与算法选择器采用触感良好的胶囊按钮。"
---

# 寻路算法可视化器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **制图纸白** `#FAFAF7` — 页面主背景表面
- **石板墨黑** `#1F2430` — 主排版文字、描边与墙体格
- **前沿青绿** `#2BB3A3` — 活跃开放集（open-set）前沿节点
- **已访薰衣草紫** `#B9A7FF` — 已闭合探索集（closed-set）热力图节点
- **路径发光橙** `#FF7A1A` — 最终最短路径发光轨迹与主操作强调色

## 字体排版
- **展示标题与区块标题** — Plus Jakarta Sans（OFL），字重 600/700。请自托管字体文件。
- **说明文字与控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **伪代码、坐标与计数器** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：利落顶部工作台导航 + 紧凑工具栏 + 响应式 12 列工作区，将交互式方格/六边形画布与实时指标及行高亮伪代码并列呈现。
- 圆角：12px 利落制图卡片配 1px 12% 透明度墨色细线；画笔与算法选择器采用触感良好的胶囊按钮。

## 动效语言
- 平滑的逐帧扩展波纹，呈现前沿青绿格转为已访薰衣草紫格，并最终勾勒发光橙色最短路径。
- 拖拽起终点标点或绘制墙体、泥地与水域时即时重新求解。
- 伪代码块内与当前算法步进严格同步的实时行高亮。

## 视觉与图像风格
100% 程序化生成的 SVG 与 Canvas 交互式网格、六边形瓦片、程序化迷宫及纯代码绘制城市道路网。

## 品牌语气
明晰、富有触感的学术手账风格——洁净的制图清晰感与精准的数学表达。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/pathfinding-algorithms-visualizer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
