---
name: "移动端双图前后对比调色卡片"
name_en: "Mobile Dual Photo Before/After Card"
rounded: "full"
colors:
  studio_porcelain: "#F5F7FA"
  gallery_white_surface: "#FFFFFF"
  daylight_stone_mist: "#F1F4F8"
  architectural_hairline: "#E2E8F0"
  sunset_ochre_amber: "#D97706"
  terracotta_bloom: "#EA580C"
  coastal_dusk_indigo: "#312E81"
  flat_log_slate: "#94A3B8"
  editorial_charcoal_ink: "#111827"
  graphite_caption: "#64748B"
typography:
  editorial_scene_title_card_header_refinement: { family: "Instrument Serif", weights: [400] }
  brand_micro_header_corner_pills_snap_buttons_controls_ui: { family: "Inter Variable", weights: [400, 500, 600] }
  live_split_percentage_ev_warmth_contrast_deltas_code_snippets: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "全视口居中零装饰工作室舞台（min-h-[100dvh] w-full flex items-center justify-center px-3.5 py-5 sm:p-8），在 390x844 移动端与 1440x900 桌面端严格 0px 水平溢出。居中移动端卡片容器限宽 w-full max-w-[396px]、18px 外内边距，内含开阔的 4:3 圆角 rounded-[20px] 交互视觉画布（桌面端约 360px × 270px，390px 移动端流式自适应），以利落 14px 纵向间距衔接底部方向/定位坞与调色读数条。"
radius: "外层移动端对比卡片 26px（rounded-[26px]），交互双层画面视口 18px（rounded-[18px]），悬浮磨砂玻璃拖拽圆盘正圆（44px × 44px，rounded-full），前后角落标签全胶囊（9999px），分屏轴切换与 0/50/100 快捷定位胶囊全胶囊（9999px），右下角悬浮 Controls/Code 胶囊全胶囊（9999px）。"
---

# 移动端双图前后对比调色卡片 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作室白瓷** `#F5F7FA` — 纯净明亮的零装饰工作室舞台画布，托衬居中编辑风双图对比卡片
- **画廊纯白面** `#FFFFFF` — 利落悬浮移动端卡片容器底面与激活胶囊抬升表面
- **日光浅雾石** `#F1F4F8` — 内凹分屏方向切换轨、快捷定位胶囊坞与底部调色参数条背景
- **建筑微距线** `#E2E8F0` — 勾勒外层卡片、内视口描边与控件胶囊轨的 1px 精密边框
- **落日赭琥珀** `#D97706` — 默认 [ACCENT_HEX] 激活快捷定位指示、编辑落日天空微光与聚焦环色
- **赤陶暖霞红** `#EA580C` — 调色后 SVG 画面中受暖阳照耀的石灰岩高光与地平线霞光渐变核心色
- **海岸暮靛蓝** `#312E81` — 建筑拱廊深处与调色后高空渐暗过渡的浓郁电影感阴影对比色
- **平直灰片岩** `#94A3B8` — 调色前图层中克制低饱和的未调色 RAW 建筑混凝土与雾空色
- **编辑炭墨黑** `#111827` — 高对比度画面标题、实时分屏百分比数字与主按钮文字色
- **石墨说明灰** `#64748B` — 次级工作室标识、未激活定位胶囊文字与调色参数说明色

## 字体排版
- **编辑风画面标题与卡片顶栏韵味字形** — Instrument Serif（OFL），字重 400。请自托管字体文件。
- **品牌微标头、角落胶囊、定位按钮与控制面板文案** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。
- **实时分屏百分比、曝光/色温/对比度增量与代码片段** — JetBrains Mono Variable（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口居中零装饰工作室舞台（min-h-[100dvh] w-full flex items-center justify-center px-3.5 py-5 sm:p-8），在 390x844 移动端与 1440x900 桌面端严格 0px 水平溢出。居中移动端卡片容器限宽 w-full max-w-[396px]、18px 外内边距，内含开阔的 4:3 圆角 rounded-[20px] 交互视觉画布（桌面端约 360px × 270px，390px 移动端流式自适应），以利落 14px 纵向间距衔接底部方向/定位坞与调色读数条。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码在 src/components/ArchitecturalSceneSvg.tsx 中绘制高工艺多层 SVG 海滨建筑亭落日调色场景（含悬挑屋面的现代主义山坡亭台、洞石拱券柱廊、前景露台栏杆、修长柏树剪影、波光粼粼的海景无边泳池倒影、远景层叠海面山脊、落日圆盘以及细腻胶片颗粒纹理叠加）。调色前（RAW Log）与调色后（Graded）采用完全一致的 SVG 路径与独立调色渐变色标，拖动时呈现刀锋般精准的纯光学影调蜕变，零位图文件、零外部 URL。

## 形状与圆角
- 圆角规范：外层移动端对比卡片 26px（rounded-[26px]），交互双层画面视口 18px（rounded-[18px]），悬浮磨砂玻璃拖拽圆盘正圆（44px × 44px，rounded-full），前后角落标签全胶囊（9999px），分屏轴切换与 0/50/100 快捷定位胶囊全胶囊（9999px），右下角悬浮 Controls/Code 胶囊全胶囊（9999px）。（规范档位：`full`）

## 动效语言
- 直接指针拖拽擦拭在拖动过程中通过 requestAnimationFrame 平滑同步的 Motion 弹簧/数值实现 1:1 零延迟跟手追踪（启用 touch-action: none + setPointerCapture 保障移动端手指顺滑滑动）
- 点击 0%、50% 或 100% 快捷定位胶囊时，分屏位置经由弹簧插值（stiffness 340、damping 32）柔顺滑移到位，杜绝生硬跳变
- 在水平与垂直分屏模式间切换时，磨砂玻璃手柄内的双箭头图标以 240ms cubic-bezier(0.22, 1, 0.36, 1) 平滑旋转 90 度，并同步平滑过渡 clip-path 裁切方向
- 当分割线滑入边缘 16% 范围内时，前后磨砂角落标签自动将透明度柔和淡隐至 0.15，避免与玻璃手柄重叠遮挡
- 全部弹簧插值与手柄悬停微抬均严格遵循 prefers-reduced-motion，在减弱动效偏好下即时利落到位无弹跳

## 品牌语气
编辑画廊日光质感、建筑静谧美学、温暖落日匠心，利落极简而精密。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-dual-photo-before-after-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
