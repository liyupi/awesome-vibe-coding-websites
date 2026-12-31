---
name: "3D 植物玻璃微景观塑形工坊"
name_en: "3D Botanical Glass Terrarium Sculptor"
rounded: "full"
colors:
  archival_linen: "#F4EFE6"
  warm_parchment_plinth: "#E7DEC9"
  frosted_vellum_glass: "#FAF7F1"
  conservatory_emerald: "#1F5E43"
  burnished_brass: "#B67A34"
  sunlit_chartreuse: "#65AA4B"
  dewdrop_mist_teal: "#2E8B8B"
  forest_espresso_ink: "#1E241E"
typography:
  atelier_headings_vessel_titles_keepsake_print_serif: { family: "Fraunces", weights: [500, 600, 700] }
  tactile_studio_controls_species_cards_microclimate_notes: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  humidity_percentages_dew_point_solar_hour_specimen_metrics: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100vw x 100dvh 暖纸 WebGL 工作室舞台，桌面端 HUD 留 16px 安全边距（移动端 12px）。确保桌面端至少 68% 的视口保持无遮挡且玻璃微景观在开放画布中视觉居中；顶部为 54px 工坊栏，左下为 272px 基质分层与微气候卡片，右侧为 316px 可折叠三标签工坊塑形抽屉。"
radius: "12px 磨砂硫酸纸玻璃工坊卡片，8px 触觉物种面板按钮与内嵌标签页，9999px 悬浮镜头胶囊与微气候状态徽章。"
---

# 3D 植物玻璃微景观塑形工坊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **典藏棉纸白** `#F4EFE6` — 阳光暖纸工作室背景与纪念图版卡纸底色
- **暖羊皮展台** `#E7DEC9` — 柔和制图桌面渐变、微妙地平投影面与内凹滑轨底色
- **磨砂硫酸纸玻璃** `#FAF7F1` — 半透明磨砂玻璃 HUD 面板与分栏工坊塑形抽屉（86% 不透明度配柔和暖古铜描边）
- **温室翠蕨绿** `#1F5E43` — 主视觉植物强调色，覆盖弧形蕨叶、深邃苔藓群落与主操作按钮
- **焊锡拉丝黄铜** `#B67A34` — 次级视觉强调色，覆盖多面体器皿焊锡铜棱、器口金属环、激活黄铜标识与触觉滑块刻度
- **晨光嫩叶绿** `#65AA4B` — 逆光幼蕨羽片叶尖、受光垫状苔藓高光与平衡生态状态指示
- **凝露薄雾青** `#2E8B8B` — 主动喷雾按钮、凝露湿度仪表与 3D 土壤种植选中光环
- **深林浓墨** `#1E241E` — 主高对比度排印文字与典藏标本标签（在暖纸与硫酸纸玻璃上超过 WCAG AA 对比度）

## 字体排版
- **工坊标题、器皿题名与纪念图版衬线体** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **触觉工坊控件、物种卡片与微气候说明** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **湿度百分比、露点温度、日照时辰与标本计量** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100vw x 100dvh 暖纸 WebGL 工作室舞台，桌面端 HUD 留 16px 安全边距（移动端 12px）。确保桌面端至少 68% 的视口保持无遮挡且玻璃微景观在开放画布中视觉居中；顶部为 54px 工坊栏，左下为 272px 基质分层与微气候卡片，右侧为 316px 可折叠三标签工坊塑形抽屉。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 Three.js 3D 植物、矿物与黄铜玻璃几何体、自定义 GLSL Fresnel + Voronoi 凝露玻璃着色器、运行时生成的 HTML5 CanvasTexture PBR 贴图（深色腐殖土颗粒、水苔纤维带、风化沉木树皮沟壑、天鹅绒苔藓微绒、板岩层理、柔雾与浮尘粒子精灵）、内联 SVG 植物棱镜徽标与 Lucide 图标。零外部图片、HDRI 或远程资源。

## 形状与圆角
- 圆角规范：12px 磨砂硫酸纸玻璃工坊卡片，8px 触觉物种面板按钮与内嵌标签页，9999px 悬浮镜头胶囊与微气候状态徽章。（规范档位：`full`）

## 动效语言
- 阻尼平滑 OrbitControls 环绕旋转，配合 4 组建筑视角间的柔和缓动过渡（0.85s cubic ease-out，工坊 3/4、冠层微距、基质侧剖、顶视平面）。
- 每次在腐殖土表面种下新 3D 植物或山石时触发触觉弹性弹出动画（0.38s overshoot ease），喷雾时伴随柔和微风蕨叶轻颤。
- 按下喷雾后，半透明细雾粒子云在玻璃罩内翻涌升腾并于 2.6 秒内轻柔沉降，实时提升玻璃着色器内壁凝露水珠密度。
- 实时连续太阳弧线扫掠，联动方向性日照投影角度、天光色温（晨雾至金色黄昏与温室暮灯）、玻璃窗面高光以及空气中缓慢漂浮的暖阳浮尘。

## 品牌语气
宁静、富有触感、建筑感、画册编辑气质、植物学严谨克制、从容不迫，杜绝营销浮夸与占位凑字。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-botanical-glass-terrarium-sculptor · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
