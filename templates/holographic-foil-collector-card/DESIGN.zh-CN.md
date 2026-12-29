---
name: "全息虹彩收藏卡"
name_en: "Holographic Foil Collector Card"
rounded: "full"
colors:
  pure_deep_obsidian: "#07080F"
  anodized_foil_slate: "#0F1220"
  engraved_titanium_reverse: "#131728"
  prism_cyan_caustic: "#38E8FF"
  orchid_diffraction_pink: "#E879F9"
  champagne_foil_gold: "#FDE68A"
  indigo_prism_depth: "#818CF8"
  aurora_emerald_sheen: "#34D399"
  optical_pearl_ink: "#F4F6FB"
  titanium_telemetry_mist: "#94A3B8"
typography:
  card_display_title_geometric_seal_label_pill_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  collector_metadata_controls_popover_drawer_ui: { family: "Inter", weights: [400, 500, 600] }
  edition_header_prismatica_edition_01_0042_serial_codes_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性画廊舞台，将一枚竖版 360px × 504px（5:7 比例）全息收藏卡与下方 20px 间距烫箔切换坞正中置于 #07080F 深黑曜石留白中；390x844 手机端缩放至 min(332px, calc(100vw - 32px)) 且 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "24px 倒角全息收藏卡身配 1px 棱镜菲涅尔边框；14px 凹嵌光学徽章与背面印章浮雕框；9999px 触感烫箔材质胶囊、翻卡触发器与右下角控制胶囊。"
---

# 全息虹彩收藏卡 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纯净深黑曜石** `#07080F` — 100dvh 均匀纯色画廊舞台画布
- **阳极氧化烫箔灰** `#0F1220` — 收藏卡深色金属黑曜基底材质
- **雕刻钛灰背板** `#131728` — 背面藏品铭牌与凹嵌序列印章腔体表面
- **棱镜青光焦散** `#38E8FF` — 主全息衍射焦散高亮光束
- **兰紫衍射虹带** `#E879F9` — 中倾角七彩棱镜干涉光带
- **香槟烫箔金** `#FDE68A` — 暖色镜面烫箔高光与背面雕刻印章提亮
- **靛蓝棱镜纵深** `#818CF8` — 深紫靛蓝折射边缘与菲涅尔边光晕染
- **极光翡翠微光** `#34D399` — 极光烫箔模式的次级光谱干涉强调色
- **光学珠白主墨** `#F4F6FB` — 卡片雕刻主标题、版本眉标与激活胶囊文字（对比度 >15:1）
- **钛雾遥测灰** `#94A3B8` — 次级工艺参数、衍射标注与未激活胶囊标签（对比度 >6.3:1）

## 字体排版
- **卡片展示标题、几何印章标注与胶囊标签** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **收藏元数据、Controls 弹层与代码抽屉界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **版本眉标（PRISMATICA · EDITION 01 · #0042）、序列编号与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，将一枚竖版 360px × 504px（5:7 比例）全息收藏卡与下方 20px 间距烫箔切换坞正中置于 #07080F 深黑曜石留白中；390x844 手机端缩放至 min(332px, calc(100vw - 32px)) 且 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯 CSS/SVG 多层棱镜衍射光学层、原创多面体几何 SVG 棱镜徽章、圆形雕刻序列印章 SVG、微雕扭索细纹底图与 Lucide 矢量图标——零外部图片、贴图或 CDN 链接。

## 形状与圆角
- 圆角规范：24px 倒角全息收藏卡身配 1px 棱镜菲涅尔边框；14px 凹嵌光学徽章与背面印章浮雕框；9999px 触感烫箔材质胶囊、翻卡触发器与右下角控制胶囊。（规范档位：`full`）

## 动效语言
- 3D 指针倾斜与焦散视差：60fps 平滑插值 rotateX/rotateY（最高 ±14 度），同步驱动棱镜衍射渐变、镜面光锥与内部几何徽章微视差。
- 180 度收藏卡翻转：680ms cubic-bezier(0.22, 1, 0.36, 1) 沿 Y 轴 3D 旋转，在 90 度中段微抬缩放（1.035）优雅揭示背面雕刻金属序列印章。
- 烫箔材质切换：320ms 平滑交叉渐变衍射光谱色标、镜面高光倾角与细微闪光脉冲，无缝切换 Prism、Opal、Liquid Chrome 与 Aurora。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，锁定 3D 倾斜平面展示，同时完整保留材质色板、悬停光晕与瞬时正反翻转。

## 品牌语气
光学全息精密感、深黑曜石影棚克制美学、棱镜金属流光与藏品级触感尊贵度。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/holographic-foil-collector-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
