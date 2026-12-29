---
name: "青花瓷蓝白艺术画廊"
name_en: "Porcelain Blue-and-White Gallery"
rounded: "full"
colors:
  translucent_bone_china: "#FAFBFD"
  kiln_cobalt_glaze: "#1D4ED8"
  deep_sapphire_ink: "#1E3A8A"
  hairline_celadon_border: "#E2E8F0"
  glaze_mist_porcelain: "#F1F5FA"
  azure_wash: "#60A5FA"
  slate_ceramic_ink: "#334155"
  pale_celadon_trim: "#CBD5E1"
typography:
  exhibition_capitals_kiln_marks: { family: "Cinzel", weights: [400, 500, 600, 700] }
  gallery_display_curatorial_italics: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  archival_essays_glaze_notes: { family: "Lora", weights: [400, 500, 600] }
spacing: "在 max-w-[1280px] 居中容器内构建静谧沉思的博物馆展陈节律，配疏朗素白留白、1px 极细影青展框、28px–40px 展柜内边距以及 76px–104px 桌面端纵向节律（390px 移动端 48px）。"
radius: "克制细腻的细瓷几何语言：利落 2px 博物馆展板配精致内联 SVG 青花如意云纹角饰、柔润 12px 釉雾展台内槽，以及 9999px 圆形青花印章徽章。"
---

# 青花瓷蓝白艺术画廊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **透亮骨瓷白** `#FAFBFD` — 主莹润瓷白画布，赋予展厅通透留白与清冽骨瓷质感
- **窑变钴蓝釉** `#1D4ED8` — 标志性矿物钴料笔意、缠枝云纹边框、主按钮填充与激活态窑温标识
- **深蓝宝石墨** `#1E3A8A` — 高对比古典衬线展示标题、方印窑款与高温发色深青阴影（在 #FAFBFD 上达 WCAG AAA）
- **极细影青边** `#E2E8F0` — 精致博物馆展柜细线、建筑卡片描边与烧成曲线网格线
- **釉雾瓷白** `#F1F5FA` — 抬升展厅展台表面、检视仪内嵌画台与收尾展览尾注区
- **淡青花水韵** `#60A5FA` — 稀释青花分水渲染、釉面反光高光与退火冷却曲线点缀
- **青灰陶瓷墨** `#334155` — 沉静典雅的美术馆展签正文与技术烧成注记（在 #FAFBFD 上达 WCAG AAA）
- **浅影青细边** `#CBD5E1` — 外层博物馆双线框、柔和滑杆轨道与档案元数据分隔线

## 字体排版
- **展陈大写与窑款印章体** — Cinzel（OFL），字重 400/500/600/700。请自托管字体文件。
- **画廊展示与策展斜体衬线体** — Cormorant Garamond（OFL），字重 400/500/600/700。请自托管字体文件。
- **典藏图录与釉色随笔正文体** — Lora（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1280px] 居中容器内构建静谧沉思的博物馆展陈节律，配疏朗素白留白、1px 极细影青展框、28px–40px 展柜内边距以及 76px–104px 桌面端纵向节律（390px 移动端 48px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的青花陶艺画廊视觉：精巧定制内联 SVG 青花莲纹、缠枝牡丹与云卷纹饰边、4 幅带外釉与胎壁剖面透视及实时釉光的博物馆级青花瓷器 SVG 插画、交互式 SVG 18 小时还原焰烧成曲线，以及 3 幅青花设计语法图解——零外部照片或付费位图生成。

## 形状与圆角
- 圆角规范：克制细腻的细瓷几何语言：利落 2px 博物馆展板配精致内联 SVG 青花如意云纹角饰、柔润 12px 釉雾展台内槽，以及 9999px 圆形青花印章徽章。（规范档位：`full`）

## 动效语言
- 沉静画廊过渡（400ms cubic-bezier(0.22, 1, 0.36, 1)），驱动器型剪影叠化、钴料发色深浅晕染与窑炉烧成曲线形变。
- 访客拖动釉面流光角度或峰值窑温时，半透明镜面釉光在内联 SVG 瓷器肩部丝滑游移，在 prefers-reduced-motion 下静谧凝驻。
- 开启瓷韵清鸣音频后，交互伴随按不同器型烧成玻化度精准定音的纯正 Web Audio 瓷碗清鸣谐音。
- 所有区块在首屏绘制即完整可见（严禁依赖 opacity: 0 或 clip-path IntersectionObserver 隐藏陷阱），并严格尊重 prefers-reduced-motion。

## 品牌语气
清雅、典藏、克制且富有胎釉材质厚度——立足高岭土胎体透光度、还原焰窑温、矿物钴料发色配比与疏朗展厅留白，严禁出现任何公历年份或历史朝代纪年。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/porcelain-blue-and-white-gallery · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
