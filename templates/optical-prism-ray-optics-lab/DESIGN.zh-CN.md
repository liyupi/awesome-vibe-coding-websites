---
name: "光学棱镜光线实验室"
name_en: "Optical Prism Ray Optics Lab"
colors:
  anodized_breadboard_black: "#090B0F"
  milled_instrument_slate: "#131720"
  optical_glass_rim: "#7DD3FC"
  laser_white_core: "#F8FAFC"
  machined_brass_accent: "#D9A441"
  bench_hairline: "#222938"
typography:
  laboratory_title_preset_section_headers: { family: "Space Grotesk", weights: [500, 600, 700] }
  control_labels_tooltips_physics_explanations: { family: "Inter", weights: [400, 500, 600] }
  wavelengths_420_nm_refractive_index_n_1_785_incidence_deviation_angles_48_2: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "铺满视口的暗室实验台（左/中约 72% 宽度）+ 精悍 340px 右侧仪器机架，在 1440x900 桌面端干净贴合；在 390x844 移动端转为响应式上下画布 + 紧凑抽屉。"
radius: "精密 6px–8px 阳极氧化控件壳体与圆形旋转旋钮。"
---

# 光学棱镜光线实验室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **阳极氧化黑面包板** `#090B0F` — 主暗室光学实验台画布，最大化光谱射线对比度
- **精铣仪器板岩灰** `#131720` — 右侧检视面板、预设胶囊与遥测卡片
- **光学玻璃青边** `#7DD3FC` — 半透明青调石英玻璃棱镜轮廓与法线辅助线
- **激光纯白核心** `#F8FAFC` — 主入射白光束与锐利实验室数字
- **精加工黄铜点缀** `#D9A441` — 当前选中元件旋转环与校准刻度盘
- **实验台细线** `#222938` — 精密 1px 仪器分割线与面包板标尺标记

## 字体排版
- **实验室标题与预设区块标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **控件标签、悬停提示与物理解释** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **波长（`420 nm`）、折射率（`n = 1.785`）、入射角/偏向角（`δ = 48.2°`）** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：铺满视口的暗室实验台（左/中约 72% 宽度）+ 精悍 340px 右侧仪器机架，在 1440x900 桌面端干净贴合；在 390x844 移动端转为响应式上下画布 + 紧凑抽屉。
- 圆角：精密 6px–8px 阳极氧化控件壳体与圆形旋转旋钮。

## 动效语言
- 拖拽棱镜、反射镜或光源发射角时 60fps 瞬时重算全部光路
- 悬停或拖拽元件时浮现克制的交互式角度弧叠加层，标注入射角 θi、折射角 θt 与临界角 θc

## 视觉与图像风格
100% 实时 HiDPI HTML5 Canvas 发光光谱渲染（零外部图片）。

## 品牌语气
阳极氧化暗室精密实验室——哑光黑曜石光学面包板、精铣黄铜/铝合金元件旋环、发光加色光谱光束，以及锐利等宽角度遥测读数。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/optical-prism-ray-optics-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
