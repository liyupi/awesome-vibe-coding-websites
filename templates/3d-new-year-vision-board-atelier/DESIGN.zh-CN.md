---
name: "3D 新年愿景板工坊"
name_en: "3D New Year Vision Board Atelier"
rounded: "full"
colors:
  sunlit_plaster: "#EFE7D8"
  woven_belgian_linen: "#E3D4BA"
  honeyed_white_oak: "#9E6E44"
  cotton_letterpress: "#FAF6EE"
  deep_espresso_ink: "#231B15"
  walnut_secondary: "#5E4F42"
  venetian_crimson: "#A83232"
  burnished_brass: "#C79A43"
  botanical_sage: "#4B755D"
  terracotta_clay: "#C86741"
  archival_indigo: "#3B536E"
typography:
  atelier_masthead_board_motto_strip_embossed_goal_titles_wallpaper_headlines: { family: "Fraunces", weights: [400, 500, 600, 700] }
  toolbar_controls_card_descriptions_inspector_inputs_modal_settings: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  polaroid_captions_progress_ring_percentages_checklist_telemetry_export_dimensions: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "全视口 3D 画室舞台（h-[100dvh] w-screen overflow-hidden），沐浴日光的 3D 画板占据约 78% 视野并在外围保留柔和呼吸边距（桌面端 16px、移动端 10px），上下浮动毛玻璃棉纸 HUD 纤巧贴边，绝不遮挡主画板。"
radius: "触感文具几何比例：3D 目标卡与拍立得采用 2px–4px 锐利纸边，浮动玻璃 HUD 外壳采用 14px 柔和圆角，检查器输入框采用 8px 圆角，镜头视角、支柱与音效控件使用 9999px 全圆胶囊。"
---

# 3D 新年愿景板工坊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **日光灰泥白** `#EFE7D8` — 3D 实木愿景板后方的温暖画室墙面背景
- **比利时织纹亚麻** `#E3D4BA` — 主程序化软木与亚麻钉贴画板表面
- **蜜色白橡木** `#9E6E44` — 斜切 3D 硬木画框、木质置物条与暖调桌面器物
- **凸版棉纸白** `#FAF6EE` — 压纹目标卡、拍立得边框与浮动工坊 HUD 面板
- **深焙浓咖墨** `#231B15` — 主高对比度衬线标题、正文与档案印记
- **胡桃次级棕** `#5E4F42` — 图注、进度标签、元信息与次级界面文案（满足 WCAG AA）
- **威尼斯火漆红** `#A83232` — 立体火漆优先级贴章、重点丝带与桌面火漆印章摆件
- **锻磨黄铜金** `#C79A43` — 3D 旋压金属图钉、包角五金、镌刻铭牌与财务支柱进度环
- **植物鼠尾草绿** `#4B755D` — 健康支柱进度环、鼠尾草便签纸色与和纸胶带点缀
- **赤陶暖泥橘** `#C86741` — 创作支柱进度环、日光陶器笔筒与拍立得地平线暖调
- **档案靛青蓝** `#3B536E` — 事业支柱进度环、编号印戳与清朗编辑对比色

## 字体排版
- **工坊刊头、画板主旨丝带、压纹目标卡标题、壁纸主标题** — Fraunces（OFL），字重 400/500/600/700。请自托管字体文件。
- **工具栏控件、卡片说明、属性检查器表单、弹窗设置项** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **拍立得题注、进度环百分比、清单遥测数据、壁纸导出尺寸** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 3D 画室舞台（h-[100dvh] w-screen overflow-hidden），沐浴日光的 3D 画板占据约 78% 视野并在外围保留柔和呼吸边距（桌面端 16px、移动端 10px），上下浮动毛玻璃棉纸 HUD 纤巧贴边，绝不遮挡主画板。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码定制的 Three.js 3D 与 HTML5 Canvas 视觉艺术：程序化比利时织纹亚麻与天然软木 PBR 漫反射/凹凸/粗糙度贴图、蜜色白橡木木纹画框、旋压黄铜图钉与包角件、立体深红/鎏金火漆印章、高 DPI Canvas 渲染压纹棉纸目标卡、6 幅原创程序化绘制拍立得愿景插画（海岸晨光画室、高山登顶步道、日光陶器层架、植物阅读角、建筑中庭光影、星夜营火），以及纯离线 4K 桌面与手机壁纸 Canvas 合成器。零外部图库图片、零远程 HDRI、零第三方素材。

## 形状与圆角
- 圆角规范：触感文具几何比例：3D 目标卡与拍立得采用 2px–4px 锐利纸边，浮动玻璃 HUD 外壳采用 14px 柔和圆角，检查器输入框采用 8px 圆角，镜头视角、支柱与音效控件使用 9999px 全圆胶囊。（规范档位：`full`）

## 动效语言
- 顺滑阻尼 Three.js 镜头轨道旋转、缩放，以及镜头预设（书案全景、正视平拍、聚焦所选钉贴）之间 650ms cubic-out 缓动切换。
- 真实物理拖拽反馈：拾取 3D 卡片时平滑抬升 +0.08 单位离开画板平面、随拖拽速度微微倾斜、同步抬起黄铜图钉，松手后伴随轻柔阻尼回弹落回亚麻表面。
- 鲜活日光氛围：温暖定向百叶窗光影条纹以 14 秒呼吸周期在亚麻画板上缓缓轻移（遵循 prefers-reduced-motion）。
- 勾选子里程碑或拖动滑块时，事业/健康/财务/创作 HUD 中的 SVG 圆形进度环通过 stroke-dashoffset 平滑过渡。
- 完整遵循 prefers-reduced-motion，关闭日光摇曳动画并将镜头与界面切换直接定格至目标态。

## 品牌语气
温暖、沐浴日光、沉静克制的手作编辑美学——天然白橡木、织纹亚麻、棉纸凸版卡纸、旋压黄铜与细腻工艺感，杜绝臃肿后台仪表盘与暗黑霓虹套路。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-new-year-vision-board-atelier · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
