---
name: "移动端丝滑流光骨架屏渐显卡片"
name_en: "Mobile Pill Skeleton Shimmer Loader"
rounded: "full"
colors:
  daylight_mist: "#F5F7FA"
  porcelain_glass: "#FFFFFF"
  cool_bone_track: "#E8EDF4"
  pearl_sweep_sheen: "#F9FBFF"
  hairline_frost: "#E2E8F0"
  deep_slate_ink: "#0F172A"
  cobalt_focus: "#2563EB"
  mint_verified: "#10B981"
  muted_slate: "#64748B"
typography:
  card_headline_workspace_micro_title_segmented_toggle: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  feed_excerpt_author_name_companion_copy_drawer_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  speed_readouts_token_counts_phase_labels_code_snippets: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "全视口居中零装饰陈列舞台（min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 于 390px 移动端，p-8 于 1440px 桌面端），严格 0px 水平溢出。独立组件堆叠宽度 w-full max-w-[396px]，总高度紧凑克制（约 540px–590px），确保主信息流卡片与附属动态行在 1440x900 桌面端与 390x844 移动端均舒展居中且零裁切。"
radius: "外层主信息流卡片 24px（rounded-[24px]），附属动态胶囊卡 20px（rounded-[20px]），矢量封面图块 16px（rounded-[16px]），骨架条与分类徽章全胶囊圆角（9999px），分段模式控件 12px（rounded-[12px]），角落 Controls/Code 胶囊全胶囊圆角（9999px）。"
---

# 移动端丝滑流光骨架屏渐显卡片 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **日光轻雾** `#F5F7FA` — 纯净零装饰陈列画布背景，营造通透静谧的中性日光基调
- **瓷白玻璃** `#FFFFFF` — 悬浮主信息流卡片与附属动态胶囊行表面
- **冷骨骨架灰** `#E8EDF4` — 胶囊骨架基础填充色调，兼顾日间清晰层次与轻盈视觉重量
- **珠光扫光白** `#F9FBFF` — 沿骨条斜向滑过的丝滑珠光玻璃高光扫带
- **霜雾细描边** `#E2E8F0` — 1px 建筑感卡片描边、分段切换槽轮廓与细腻分隔线
- **深岩板墨** `#0F172A` — 高对比度填充态标题、激活切换标签与锐利主图标墨色
- **钴蓝聚焦** `#2563EB` — 静谧工作台主强调色，用于分类胶囊、矢量封面亮点、活跃进度细线与收藏激活态
- **薄荷就绪绿** `#10B981` — 加载完成态实时指示点与附属巡检通过徽章
- **静默岩灰** `#64748B` — 次级摘要文案、作者角色信息与未激活切换标签

## 字体排版
- **卡片标题、工作台微标题与分段切换器** — Plus Jakarta Sans Variable（OFL），字重 500/600/700。请自托管字体文件。
- **摘要正文、作者姓名、附属动态行文案与抽屉控件** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。
- **速度读数、令牌计数、阶段标签与代码片段** — JetBrains Mono Variable（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口居中零装饰陈列舞台（min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 于 390px 移动端，p-8 于 1440px 桌面端），严格 0px 水平溢出。独立组件堆叠宽度 w-full max-w-[396px]，总高度紧凑克制（约 540px–590px），确保主信息流卡片与附属动态行在 1440x900 桌面端与 390x844 移动端均舒展居中且零裁切。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的磨砂日光 UI 表面、GPU 加速 CSS 斜向流光骨架胶囊，以及填充态卡片内置的原创内联 SVG 光学几何艺术封面（柔和叠层半透明钴蓝/晴空光学栅格、同心透镜圆环与精密坐标刻度）。零位图照片与零外部链接。

## 形状与圆角
- 圆角规范：外层主信息流卡片 24px（rounded-[24px]），附属动态胶囊卡 20px（rounded-[20px]），矢量封面图块 16px（rounded-[16px]），骨架条与分类徽章全胶囊圆角（9999px），分段模式控件 12px（rounded-[12px]），角落 Controls/Code 胶囊全胶囊圆角（9999px）。（规范档位：`full`）

## 动效语言
- 丝滑斜向高光扫光骨架通过 GPU 加速 transform translateX 驱动倾斜 28 度的多段半透明珠光渐变（#E8EDF4 -> #F9FBFF -> #E8EDF4），使所有骨架胶囊保持同频相位联动，宛如同一束柔和光带斜掠而过
- 默认 Auto-Cycle 自动循环模式开场即呈现流畅扫光（约 0.95s），随后通过 6 阶错落透明度与微虚化渐清显影（opacity 0 -> 1、filter blur(6px) -> blur(0px)、translateY 4px -> 0px，以 55ms 依次错落显影作者栏、矢量封面、主标题、双行摘要、底部互动芯片与附属动态行）平滑过渡为清晰 UI 内容，稳定停留 3.2s 后伴随底部细线阶段进度条优雅循环
- 每一对骨架槽位与填充内容槽位均严格复用同一 CSS 网格单元格（col-start-1 row-start-1），确保骨架与内容切换全程严格 0px 布局抖动（CLS = 0）
- 卡片顶部内置分段切换器（Skeleton / Auto / Content）采用共享布局 Motion 弹簧指示器（stiffness 520、damping 36），点击行内 Reload 按钮时刷新图标旋转 360deg 并立即重播一轮干净利落的流光渐显交叉过渡
- 全部扫光、虚化渐清与图标旋转严格尊重 prefers-reduced-motion，在减弱动效偏好下退化为克制的静态透明度轻呼吸与 120ms 平滑交叉淡入淡出，无模糊滤镜抖动或位移

## 品牌语气
静谧工作台清透感、磨砂日光精度、轻盈极简与丝滑光学动效。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-pill-skeleton-shimmer-loader · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
