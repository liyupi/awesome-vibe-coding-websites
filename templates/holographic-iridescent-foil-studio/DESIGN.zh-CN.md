---
name: "全息虹彩烫金光学工作室"
name_en: "Holographic Iridescent Foil Studio"
rounded: "full"
colors:
  pearl_alabaster: "#F8F9FC"
  obsidian_diffraction: "#0C0E16"
  cool_quartz_tray: "#ECEFF6"
  spectral_cyan: "#38BDF8"
  iridescent_magenta: "#F472B6"
  chromatic_gold: "#FACC15"
  interference_violet: "#A855F7"
  ink_carbon: "#0F172A"
  optical_slate: "#475569"
typography:
  sculptural_optical_display: { family: "Syne", weights: [600, 700, 800] }
  clean_studio_ui_body: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  wavelength_angle_micron_telemetry: { family: "JetBrains Mono", weights: [400, 500, 700] }
spacing: "在 max-w-[1320px] 内构建画廊比例 12 列网格，黑曜石标本板内边距 24px–32px，配发丝级棱镜光谱分隔线，桌面端区块节奏 72px–96px（390px 移动端 48px）。"
radius: "精密模切几何倒角：黑曜石标本框 20px–24px（rounded-[22px]）、内部光学视窗 12px，搭配利落的 9999px 胶囊控件。"
---

# 全息虹彩烫金光学工作室 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **珍珠雪花白** `#F8F9FC` — 明净通透的画廊主背景底色，为深邃衍射标本板提供利落的留白反差
- **黑曜石衍射黑** `#0C0E16` — 高对比度标本卡片、光学倾角预览舱与页脚尾注板，令虹彩光谱清晰绽放
- **冷石英托盘灰** `#ECEFF6` — 次级凹陷式工作室框体、细线轨道与浅底上的触控面板承托
- **光谱棱镜青** `#38BDF8` — 短波长全息焦散主光带与当前入射角遥测高亮色
- **虹彩品红光** `#F472B6` — 棱镜与石油虹彩箔面倾斜时跃动的中段光谱衍射闪光
- **焦散鎏金黄** `#FACC15` — 暖色镜面高光丝带与收藏封签徽章的压印反光带
- **干涉深紫光** `#A855F7` — 黑曜石全息光栅在大倾角折射边缘呈现的深邃干涉色
- **墨碳黑** `#0F172A` — #F8F9FC 浅底上的主展示标题、标本序号与高对比度主文字（WCAG AAA）
- **光学石板灰** `#475569` — #F8F9FC 浅底上清晰易读的次级段落、微米参数与表单标签（WCAG AA）

## 字体排版
- **雕塑感光学展示体** — Syne（OFL），字重 600/700/800。请自托管字体文件。
- **清爽工作室界面与正文体** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **波长、角度与微米遥测等宽体** — JetBrains Mono（OFL），字重 400/500/700。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1320px] 内构建画廊比例 12 列网格，黑曜石标本板内边距 24px–32px，配发丝级棱镜光谱分隔线，桌面端区块节奏 72px–96px（390px 移动端 48px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的全息光学视觉：实时 HTML5 Canvas 虹彩焦散干涉着色器、锐利内联 SVG 几何衍射光栅（同心微环、六角透镜阵列、斜向棱镜网、星芒扭索纹封签）、黑曜石镜面标本板以及像素级精准的本地 Canvas 2x PNG 导出——零外部图片或付费位图生成。

## 形状与圆角
- 圆角规范：精密模切几何倒角：黑曜石标本框 20px–24px（rounded-[22px]）、内部光学视窗 12px，搭配利落的 9999px 胶囊控件。（规范档位：`full`）

## 动效语言
- 随指针实时响应的 3D 光学倾转与虹彩焦散流光：鼠标滑过首屏标本卡或基材库面板时，通过 requestAnimationFrame 更新 --foil-x、--foil-y 与 --foil-angle 实现丝滑光谱色散。
- 定制器内的实时光照倾角滑杆（-45° 至 +45°）与画布直接拖拽倾转持续扫过压印箔面的干涉彩带。
- 利落的 180ms cubic-bezier(0.22, 1, 0.36, 1) 按钮按压反馈与零布局抖动的光学配方交叉淡入。
- 所有区块在首屏绘制即完整可见（严禁依赖 opacity: 0 或 clip-path 隐藏陷阱），在 prefers-reduced-motion 下关闭持续倾转与自动扫光，同时保留丰富立体的静态全息光学质感。

## 品牌语气
精密、通透、画廊感且富有触感——以纳米波长、箔膜微米厚度、光栅线密度与光照入射角精准表达，杜绝空洞营销词，严禁出现任何公历年份。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/holographic-iridescent-foil-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
