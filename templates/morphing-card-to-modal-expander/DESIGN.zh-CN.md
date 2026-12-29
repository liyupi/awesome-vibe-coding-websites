---
name: "共享元素卡片变形弹窗组件"
name_en: "Morphing Card to Modal Expander"
rounded: "full"
colors:
  frosted_daylight_canvas: "#F6F7F9"
  crisp_paper_card_surface: "#FFFFFF"
  hairline_graphite_border: "#E3E6EC"
  primary_charcoal_ink: "#111827"
  muted_slate_ink: "#5B6474"
  daylight_cobalt_accent: "#2563EB"
  warm_amber_lumina: "#D97706"
  calm_sage_emerald: "#059669"
typography:
  card_modal_titles: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  body_copy_tabs_controls: { family: "Inter", weights: [400, 500, 600] }
  module_ids_metrics_tsx_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全视口零外框弹性居中（min-h-screen w-full bg-[#F6F7F9] overflow-x-hidden flex items-center justify-center p-4 sm:p-8）。3 卡展示条宽度为 max-w-[920px] w-full，采用均衡三列网格（grid-cols-1 md:grid-cols-3 gap-5），每张卡片内留 16px 内边距包裹精致的 16:10 矢量画幅头图。展开后的详情弹窗居中呈现在 max-w-[640px] w-full，内部支持 max-h-[86vh] 顺滑滚动并保持 24px 舒展内容韵律；在 390x844 移动端卡片干净竖排且零水平溢出，弹窗宽度自适应为 calc(100vw - 24px)。"
radius: "20px 卡片圆角随形变平滑过渡为 24px 弹窗圆角；内部插画框与指标小卡采用 12px 圆角；分类徽标、分段标签指示胶囊与右下角 Controls/Code 浮条采用 9999px 全圆胶囊；Controls 弹层与 Code 抽屉采用 16px 圆角。"
---

# 共享元素卡片变形弹窗组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **雾白日光画布** `#F6F7F9` — 纯净统一的明亮浅色工作室展台背景
- **净白纸感卡片面** `#FFFFFF` — 展示卡片、展开后的详情弹窗与浮动工作室胶囊底色
- **细线石墨描边** `#E3E6EC` — 勾勒卡片、分段控件与参数分隔线的 1px 精密描边
- **主体炭黑墨色** `#111827` — 卡片标题、弹窗主标题与核心规格数值文字
- **柔和板岩灰墨** `#5B6474` — 卡片简介、眉标、标签页标题与技术注释文字
- **日光钴蓝强调** `#2563EB` — 默认 [ACCENT_COLOR]，同时作为第 1 张卡片（暮影声学吸音板）的建筑几何主题色
- **暖珀微光强调** `#D97706` — 第 2 张卡片（索利斯悬臂台灯）的光学同心环插画与徽标点缀色
- **静谧鼠尾草绿** `#059669` — 第 3 张卡片（科拉磁吸桌垫）的等高轮廓矢量图与完成度指示色

## 字体排版
- **卡片与弹窗标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **正文、标签页与控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **模块编号、指标与 TSX 代码** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全视口零外框弹性居中（min-h-screen w-full bg-[#F6F7F9] overflow-x-hidden flex items-center justify-center p-4 sm:p-8）。3 卡展示条宽度为 max-w-[920px] w-full，采用均衡三列网格（grid-cols-1 md:grid-cols-3 gap-5），每张卡片内留 16px 内边距包裹精致的 16:10 矢量画幅头图。展开后的详情弹窗居中呈现在 max-w-[640px] w-full，内部支持 max-h-[86vh] 顺滑滚动并保持 24px 舒展内容韵律；在 390x844 移动端卡片干净竖排且零水平溢出，弹窗宽度自适应为 calc(100vw - 24px)。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：零外部照片或远程资源。在 src/components/ModuleArtwork.tsx 中绘制 3 幅清新明亮的建筑感内联 SVG 图解——柔和浅色工程蓝图底色（#EEF3FD 钴蓝雾色、#FDF6E9 暖羊皮纸色、#ECF8F3 矿物鼠尾草色）叠加克制的几何器物线框、尺寸标注细线与半透玻璃层面，从 16:10 卡片横幅自然无失真缩放至弹窗宽幅头图。

## 形状与圆角
- 圆角规范：20px 卡片圆角随形变平滑过渡为 24px 弹窗圆角；内部插画框与指标小卡采用 12px 圆角；分类徽标、分段标签指示胶囊与右下角 Controls/Code 浮条采用 9999px 全圆胶囊；Controls 弹层与 Code 抽屉采用 16px 圆角。（规范档位：`full`）

## 动效语言
- 共享元素弹簧过渡（默认 Snappy 预设：stiffness 340、damping 30、mass 0.9）将卡片外壳、插画头图、眉标胶囊与标题直接从被点击卡片的精确坐标插值展开至居中弹窗，关闭时原路丝滑回弹。
- 每张展示卡片悬停时具备细腻上浮（-3px translateY 与克制的边框加深）以及按下时 0.985 触感缩放顿挫。
- 柔光雾白背景模糊遮罩在 220ms 内柔和淡入，模糊半径可实时调节（默认 12px）。
- 展开弹窗内搭载弹簧滑动激活标签胶囊（layoutId='modal-active-tab'）并配以 160ms 定向内容淡入淡出。
- Controls 弹层提供可选 0.4x 慢动作开关，方便开发者逐帧审视共享元素弹簧几何插值轨迹；响应 prefers-reduced-motion 时所有过渡自动切换为干脆的瞬时或短淡变。

## 品牌语气
澄明柔光精密感——通透、具建筑秩序、富有触感且阅读毫不费力。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/morphing-card-to-modal-expander · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
