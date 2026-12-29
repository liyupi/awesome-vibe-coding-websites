---
name: "编辑级画廊前后对比滑块组件"
name_en: "Editorial Before-After Compare Slider"
rounded: "full"
colors:
  warm_gallery_alabaster: "#F4F2EC"
  archival_rag_mat_ivory: "#FAF9F5"
  travertine_hairline_border: "#E1DCD0"
  espresso_ink_primary: "#1C1917"
  warm_limestone_muted: "#78716C"
  blueprint_drafting_slate: "#16202E"
  sunlit_travertine_ochre: "#C89B63"
  cypress_terrace_terracotta: "#B86B4B"
  twilight_indigo_horizon: "#1E2B48"
  specular_glass_frost: "#FFFFFF"
typography:
  archival_plate_title_editorial_caption_header: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  artwork_pair_switcher_tabs_readout_labels_controls_popover: { family: "Inter", weights: [400, 500, 600] }
  live_split_percentages_plate_index_codes_keyboard_hints_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #F4F2EC 上将单一博物馆装裱级 16:10 编辑风前后对比组件严格居中并保留充裕暖调雪花石膏留白。1440x900 桌面端画框宽 740px（max-w-[740px]），14px 装裱内边距包裹 712x445px 16:10 视口，下方配 54px 档案画板切换条（总高约 536px）。390x844 移动端在 calc(100vw - 24px) 内自适应，保留精确 16:10 比例、>=44px 握钮与严格 0px 横向溢出。右下角舞台控件距边 16px（bottom-4 right-4）。"
radius: "博物馆档案装裱外框 22px，内嵌 16:10 作品视口 14px，光学磨砂圆形握钮、实时百分比读数胶囊与画板切换胶囊 9999px，右下角舞台控件胶囊 9999px，Controls 浮层 16px，Code 抽屉左侧 14px。"
---

# 编辑级画廊前后对比滑块组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖调画廊雪花石膏** `#F4F2EC` — 满屏 100dvh 均一纯色摄影棚画布底色，零渐变或纹理干扰
- **档案棉纸装裱象牙白** `#FAF9F5` — 博物馆级对比画框卡纸外框、档案切换栏与右下角舞台胶囊底面
- **石灰华细线描边** `#E1DCD0` — 1px 精致画廊外框线、画板标签分隔线与舞台胶囊描边
- **浓缩墨棕主字** `#1C1917` — 编辑衬线画板主标题、当前激活切换标签文字与主读数数字色
- **暖灰石灰岩次级字** `#78716C` — 辅助画板编号、键盘微调提示与未选中切换标签文字色
- **蓝图制图深石板** `#16202E` — 线框网格对比画板 Before 图层的正交 CAD 制图底色
- **暖阳石灰华赭金** `#C89B63` — 暖调地中海石材、黄金时刻胶片高光与奢华黄铜编辑强调色
- **柏影陶土暖棕** `#B86B4B` — 温润陶土建筑质感与电影暗部至高光的暖色过渡桥梁
- **暮色靛蓝天际** `#1E2B48` — 蓝调暮色立面夜空与胶片调色深海暗影色
- **镜面光学磨砂白** `#FFFFFF` — 1.5px 纯白细分割线、光学磨砂圆形握钮亮边与半透明角落读数胶囊

## 字体排版
- **档案画板主标题与编辑说明标题** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **作品画板切换标签、读数标签与 Controls 浮层选项** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **实时分屏百分比、画板序号编码、键盘提示与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #F4F2EC 上将单一博物馆装裱级 16:10 编辑风前后对比组件严格居中并保留充裕暖调雪花石膏留白。1440x900 桌面端画框宽 740px（max-w-[740px]），14px 装裱内边距包裹 712x445px 16:10 视口，下方配 54px 档案画板切换条（总高约 536px）。390x844 移动端在 calc(100vw - 24px) 内自适应，保留精确 16:10 比例、>=44px 握钮与严格 0px 横向溢出。右下角舞台控件距边 16px（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：src/components/CompareArtworks.tsx 中纯手工精绘的 3 组 100% 原创博物馆级像素对齐内联 SVG / HiDPI Canvas 作品对照画板（线框网格 vs 渲染展亭、灰度 Log vs 暖调胶片、正午日光 vs 暮色立面）与 Lucide 极简界面图标（零外部照片、零第三方商标、零外部网络资源）。

## 形状与圆角
- 圆角规范：博物馆档案装裱外框 22px，内嵌 16:10 作品视口 14px，光学磨砂圆形握钮、实时百分比读数胶囊与画板切换胶囊 9999px，右下角舞台控件胶囊 9999px，Controls 浮层 16px，Code 抽屉左侧 14px。（规范档位：`full`）

## 动效语言
- 60fps 弹簧阻尼细分割线滑行：拖拽磨砂握钮、点击画框或按左右方向键时以临界阻尼惯性流畅滑动细线与裁切遮罩。
- 光学磨砂握钮触感微张：悬停或抓取圆形磨砂握钮时柔和放大（1.0 -> 1.08x），增强亮边辉光并微张双向微箭头。
- 防碰撞角落读数胶囊：左上与右上半透明百分比胶囊实时联动更新（恒定之和为 100%），分割线靠近边缘时自动柔隐避让。
- 优雅画板交叉淡变：在三组原创作品画板间切换时 260ms 柔和交叉淡变并保持当前分屏位置。
- 手势门控 Web Audio 游标刻度轻响：跨越 5% 刷动间隔奏响细腻机械微滴答，途经 50% 中心点带温润定位音，遵循静音与 prefers-reduced-motion。

## 品牌语气
暖调画廊奢华编辑美学——静谧、建筑感、触感细腻且比例克制均衡。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/editorial-before-after-compare-slider · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
