---
name: "北欧斯堪的纳维亚家具工坊"
name_en: "Scandinavian Nordic Furniture Atelier"
rounded: "full"
colors:
  pale_birch_paper: "#F7F5F0"
  warm_oat_linen: "#EAE5DC"
  chalk_drafting_sheet: "#FDFCFA"
  muted_fjord_slate: "#4A5D6A"
  deep_spruce_charcoal: "#1D211F"
  stone_moss_muted: "#5A625E"
  soap_white_oak: "#D6BE9B"
  kiln_smoked_ash: "#8E7F70"
  oiled_heartwood_walnut: "#5C4332"
  hairline_birch_rule: "#D9D2C5"
typography:
  calm_humanist_architectural_display: { family: "Manrope", weights: [300, 400, 500, 600] }
  warm_serene_editorial_body: { family: "Source Sans 3", weights: [400, 500, 600] }
  millimeter_dimensions_craft_specs: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "在 max-w-[1320px] 居中画廊布局中保有充裕的斯堪的纳维亚留白，32px–48px 建筑展板内边距、1px 静谧细线分隔，以及从容舒缓的 88px–112px 桌面端区块间距（390px 移动端 56px）。"
radius: "克制剪裁的北欧几何：利落的 2px–4px 建筑蓝图框（rounded-[4px]）、温雅 8px 亚麻卡片（rounded-lg），以及柔润圆形木料/Boucle 织物色卡（rounded-full）。"
---

# 北欧斯堪的纳维亚家具工坊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **浅白桦纸白** `#F7F5F0` — 主静谧日光画廊背景，营造充裕北欧呼吸留白
- **暖燕麦亚麻** `#EAE5DC` — 温润天然亚麻底面，用于配置器规格盘、展品衬底与页脚色带
- **粉白制图纸** `#FDFCFA` — 建筑 SVG 家具立面图框内明净素雅的图纸底色
- **静谧峡湾石板** `#4A5D6A` — 北欧海岸石板蓝强调色，用于毫米标注线、蓝图刻度、选中描边与克制链接
- **深云杉炭黑** `#1D211F` — 高对比度主展示标题、正文排版与主按钮底色（在 #F7F5F0 上达 WCAG AAA）
- **岩苔浅墨** `#5A625E` — 次级建筑规格参数、木材产地说明与展厅时段（在 #F7F5F0 上达 WCAG AA）
- **皂洗白橡木** `#D6BE9B` — 丹麦皂洗白橡木交互色卡与 SVG 立面木纹填充
- **窑熏白蜡木** `#8E7F70` — 高温烟熏北欧白蜡木交互色卡与 SVG 立面木纹填充
- **油润心材胡桃** `#5C4332` — 手工涂油深色胡桃木交互色卡与 SVG 立面木纹填充
- **白桦细丝线** `#D9D2C5` — 轻如耳语的 1px 建筑分割线、立面边框与画廊表格细线

## 字体排版
- **沉静人文建筑展示体** — Manrope（OFL），字重 300/400/500/600。请自托管字体文件。
- **温润静谧编辑正文** — Source Sans 3（OFL），字重 400/500/600。请自托管字体文件。
- **毫米尺寸与工艺规格等宽体** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1320px] 居中画廊布局中保有充裕的斯堪的纳维亚留白，32px–48px 建筑展板内边距、1px 静谧细线分隔，以及从容舒缓的 88px–112px 桌面端区块间距（390px 移动端 56px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的建筑视觉作品：三款家具的参数化内联 SVG 正交立面图（正面与侧面视图，带 #4A5D6A 细腻毫米尺寸线、动态木纹渐变填充与编织 SVG Boucle 织物肌理）、六幅微缩系列立面图版，以及三幅榫卯剖面技术图版——零外部照片、图库链接或付费位图生成。

## 形状与圆角
- 圆角规范：克制剪裁的北欧几何：利落的 2px–4px 建筑蓝图框（rounded-[4px]）、温雅 8px 亚麻卡片（rounded-lg），以及柔润圆形木料/Boucle 织物色卡（rounded-full）。（规范档位：`full`）

## 动效语言
- 从容自然的缓变过渡（320ms–420ms cubic-bezier(0.25, 0.1, 0.25, 1)）：木纹填色、Boucle 坐垫色调与毫米尺寸读数丝滑交叉淡变，杜绝浮夸弹跳。
- 立面视图切换（正立面 / 侧剖面 / 蓝图网格）流畅利落，各断点下 SVG 线稿始终保持锐利清晰。
- 所有区块在首屏绘制即完整可见（严禁依赖 opacity: 0 或 clip-path 的 IntersectionObserver 隐藏陷阱），并严格尊重 prefers-reduced-motion。

## 品牌语气
宁静、克制、诚实且富有材质触感——精确的毫米公差、北欧实木纹理说明、未漂白羊毛克重与从容不迫的建筑手作精神，杜绝浮夸营销与公历年份。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/scandinavian-nordic-furniture-atelier · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
