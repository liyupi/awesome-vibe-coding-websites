---
name: "移动端滑动确认操作条"
name_en: "Mobile Slide-to-Unlock Action Rail"
rounded: "full"
colors:
  obsidian_studio_backdrop: "#090A0E"
  smoked_glass_card_surface: "#12151E"
  rail_track_recessed_well: "#0D1017"
  luminous_emerald_accent: "#10B981"
  mint_glow_highlight: "#34D399"
  crisp_porcelain_ink: "#F4F6FB"
  muted_slate_ink: "#8B93A7"
typography:
  ui_display_labels: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  tabular_figures_code_inspector: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "零外围装饰元素的居中工作室构图。独立确认卡片宽度为 w-[min(368px,calc(100vw-32px))]，卡片内边距 20px，紧凑交易摘要区与 68px 高滑动轨道之间保持 16px 垂直间距，轨道内部为 56px 圆形滑块预留 6px 凹槽边距。"
radius: "外层确认卡片 28px，滑动轨道与圆形滑块 9999px 全胶囊圆角，内部状态标签与 Controls/Code 浮层抽屉 14px。"
---

# 移动端滑动确认操作条 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜石画布背景** `#090A0E` — 纯色全屏展示舞台背景
- **烟熏玻璃卡片底面** `#12151E` — 居中独立确认卡片主体，带细腻半透明层次
- **滑轨内凹槽面** `#0D1017` — 滑动轨道的内凹通道，配 1px 镜面内描边
- **发光翡翠绿主色** `#10B981` — 渐进拖动填充、校验旋转圆环与已确认徽章核心色
- **薄荷高光点缀** `#34D399` — 阈值边缘光晕、高亮箭头发光与对勾描边
- **莹白主字色** `#F4F6FB` — 主金额数字与滑块图标的高对比度前景
- **静谧岩灰辅字** `#8B93A7` — 次要收款方元信息、辅助标注与待机状态箭头

## 字体排版
- **界面展示与标签** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **等宽数字与代码检视** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：零外围装饰元素的居中工作室构图。独立确认卡片宽度为 w-[min(368px,calc(100vw-32px))]，卡片内边距 20px，紧凑交易摘要区与 68px 高滑动轨道之间保持 16px 垂直间距，轨道内部为 56px 圆形滑块预留 6px 凹槽边距。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：零位图照片与外部图片资源，全部以纯代码绘制：为 [BRAND] 定制几何 SVG 徽标、层级方向箭头 SVG、旋转校验圆弧与路径描边对勾 SVG、精细 CSS 镜面边框，以及仅聚焦于卡片正后方的克制黑曜石径向微光。

## 形状与圆角
- 圆角规范：外层确认卡片 28px，滑动轨道与圆形滑块 9999px 全胶囊圆角，内部状态标签与 Controls/Code 浮层抽屉 14px。（规范档位：`full`）

## 动效语言
- 待机状态下，3 枚向右方向箭头每 2.2s 从左至右形成错峰透明度的级联流光扫过效果。
- 基于 Pointer Capture 的圆形滑块在 touch-action: none 下 1:1 跟随水平位移，并随拖动进度（0 至 1）实时线性放大翡翠绿轨道填充宽度与边框亮度。
- 若用户在低于确认阈值（默认 86%）处提前松手，滑块采用基于 requestAnimationFrame 的阻尼弹簧物理模拟（刚度 260、阻尼 24）丝滑回弹至 0，绝不使用僵硬的线性过渡。
- 滑块越过阈值瞬间触发轻微缩放段落反馈（1.0 -> 1.06 -> 1.0）与清脆 Web Audio 咔嗒声；在阈值以上松手后立即吸附至 100%，平滑切换为 780ms 校验加载圆环，随后描边绘制翡翠绿对勾并扩散出一圈柔和的径向光环脉冲。
- 当系统开启 prefers-reduced-motion: reduce 时，所有持续流光、弹簧回弹与光环脉冲均降级为干脆利落的瞬时状态切换。

## 品牌语气
克制、沉稳、精致工业感十足的暗黑金融科技极简美学，零营销废话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-slide-to-unlock-action-rail · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
