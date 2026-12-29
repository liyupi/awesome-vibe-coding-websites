---
name: "速度倾斜画廊胶片动效"
name_en: "Velocity Skew Gallery Reel FX"
rounded: "none"
colors:
  warm_alabaster: "#F5F2EC"
  runway_noir: "#0E0E10"
  vermilion_silk: "#C93B2B"
  champagne_stone: "#D9D2C5"
  graphite_mist: "#5E5B55"
  deep_espresso: "#1B1715"
typography:
  editorial_serif_masthead_and_plate_titles: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  series_subtitle_and_drawer_ui: { family: "Space Grotesk", weights: [400, 500, 600] }
  look_index_stamps_timecode_and_code_tabs: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "满屏 100vw × 100dvh 工作室视口（overflow: hidden），居中横向画册胶片带上下保留充裕留白（版画约占视口高度 48%，桌面端间距 36px，移动端 22px）；右下角悬浮胶囊内缩 16px。"
radius: "所有画册版画采用 0px 锐利相纸直角裁切；右下角控制胶囊为 9999px 圆角；展开态自定义与代码抽屉为 14px 磨砂卡片。"
---

# 速度倾斜画廊胶片动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **温润雪花石** `#F5F2EC` — 纯净美术馆画纸质感工作室舞台底色
- **秀场墨黑** `#0E0E10` — 高对比度衬线展示文字、锐利版画框线与深色画册底板
- **朱砂真丝** `#C93B2B` — 标志性秀场强调色条、聚光焦点圆点与焦点版画主色调
- **香槟石韵** `#D9D2C5` — 极细建筑参考线与克制版画边框线
- **石墨轻雾** `#5E5B55` — 精致版画元数据、面料索引编码与微缩标尺文字
- **深焙浓咖** `#1B1715` — 明暗对比版画内部的浓郁天鹅绒暗部层次

## 字体排版
- **编辑衬线刊头与版画标题** — Cormorant Garamond（OFL），字重 400/500/600/700。请自托管字体文件。
- **系列副标题与抽屉界面** — Space Grotesk（OFL），字重 400/500/600。请自托管字体文件。
- **编号印记、时间码与代码标签页** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：满屏 100vw × 100dvh 工作室视口（overflow: hidden），居中横向画册胶片带上下保留充裕留白（版画约占视口高度 48%，桌面端间距 36px，移动端 22px）；右下角悬浮胶囊内缩 16px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：六幅 100% 程序化绘制于 Canvas 2D 的高定时装编辑艺术版画（独石大衣、朱砂垂纱、镀铬廓形、墨黑构筑、象牙百褶、天鹅绒地平线），结合渐变垂褶、建筑光影块面与细腻纸纹粒子。零外部照片。

## 形状与圆角
- 圆角规范：所有画册版画采用 0px 锐利相纸直角裁切；右下角控制胶囊为 9999px 圆角；展开态自定义与代码抽屉为 14px 磨砂卡片。（规范档位：`none`）

## 动效语言
- t=0 首帧即处于优雅速度倾斜滑行态：横向胶片带在 1440px 下同屏展示 4–5 幅艺术版画（移动端 2–3 幅），带清晰约 -7deg 动态剪切倾角与版内视差，首幅版画切入中央聚光位。
- 通过 window.__vfRenderAt(t) 驱动确定性 6.0s 无缝循环：3 次流畅甩尾加速（倾角达 -12deg）与弹簧阻尼中央聚光驻留交替衔接，驻留时中心版画放大 1.05x、倾角回弹归零 0deg 并点亮朱砂真丝（#C93B2B）焦点标尺。
- 实时交互惯性物理：拖拽甩动带粘滞阻尼（摩擦系数 0.94）顺滑滑行，滚轮横向推进并实时联动倾角，点击侧边版画可弹簧吸附至视口正中。
- 遵循 prefers-reduced-motion，停驻于端庄居中的三版画聚光构图，零持续漂移，保留点击焦点、自定义与离线导出。

## 品牌语气
克制典雅的巴黎/米兰秀场画册格调——温润画纸质感、锐利衬线排版、严谨建筑几何比例，杜绝浮夸装饰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/velocity-skew-gallery-reel-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
