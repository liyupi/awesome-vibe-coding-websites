---
name: "滚动联动文字渐显高亮组件"
name_en: "Scroll-Linked Text Opacity Highlighter"
rounded: "none"
colors:
  obsidian_studio_backdrop: "#090A0D"
  stark_grid_surface: "#0D0F14"
  precision_grid_hairline: "#1E222B"
  luminous_white_ink: "#F8FAFC"
  muted_slate_ink: "#7D8596"
  electric_sky_accent: "#38BDF8"
  ultraviolet_accent: "#A78BFA"
  emerald_alt_accent: "#10B981"
typography:
  kinetic_manifesto_display_text: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_controls_popover_labels: { family: "Inter", weights: [400, 500, 600] }
  progress_metrics_indices_tsx_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全视口零外框弹性居中（min-h-screen w-full bg-[#090A0D] overflow-x-hidden flex items-center justify-center p-4 sm:p-8）。独立精密网格组件容器宽度为 max-w-[880px] w-full，由 44px 顶部元数据单元格、宽绰展示排版内舱（px-6 py-9 sm:px-12 sm:py-14）以及 64px 底部触感滑轨单元格组成，三者间以 1px #1E222B 细线分隔。在 390x844 移动端，展示文字通过 clamp(1.45rem, 4.2vw, 2.65rem) 流畅收敛且零水平溢出。"
radius: "建筑感外框采用 4px 锐利微圆角并配以精致 SVG 四角十字准星（+）；段落切换钮、播放按钮与右下角 Controls/Code 浮条采用 9999px 全圆胶囊；Controls 弹层与 Code 抽屉采用 12px 圆角。"
---

# 滚动联动文字渐显高亮组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **曜石黑展台背景** `#090A0D` — 纯净统一的全视口暗黑工作室底色
- **精密网格内舱面** `#0D0F14` — 由 1px 精密线条勾勒的微抬升建筑感组件容器表面
- **精密网格细线** `#1E222B` — 外部建筑边框、横向单元格分割线与四角对位十字标线
- **亮白发光墨色** `#F8FAFC` — 100% 点亮状态的宣言排版与激活数值读数
- **静谧板岩灰墨** `#7D8596` — 顶部细线眉标、未选中段落切换胶囊与滑轨微提示
- **电光晴空强调** `#38BDF8` — 默认 [ACCENT_START] 渐变起色、状态呼吸圆点与进度条起始色
- **紫外霓光强调** `#A78BFA` — 默认 [ACCENT_END] 渐变终色，用于点亮关键词组与进度辉光
- **翡翠绿备用强调** `#10B981` — Controls 弹层内可切换的备选渐变色板色块

## 字体排版
- **动态宣言展示正文** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面控件与弹层标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **进度指标、序号与 TSX 代码** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全视口零外框弹性居中（min-h-screen w-full bg-[#090A0D] overflow-x-hidden flex items-center justify-center p-4 sm:p-8）。独立精密网格组件容器宽度为 max-w-[880px] w-full，由 44px 顶部元数据单元格、宽绰展示排版内舱（px-6 py-9 sm:px-12 sm:py-14）以及 64px 底部触感滑轨单元格组成，三者间以 1px #1E222B 细线分隔。在 390x844 移动端，展示文字通过 clamp(1.45rem, 4.2vw, 2.65rem) 流畅收敛且零水平溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：零外部照片或位图资源。全部视觉精度源自高级排版、双色渐变文字裁切、带有 4 枚精微 SVG 四角对位准星（+）的 1px 精密网格边框，以及标出强调短语落点的刻度触感进度轨。

## 形状与圆角
- 圆角规范：建筑感外框采用 4px 锐利微圆角并配以精致 SVG 四角十字准星（+）；段落切换钮、播放按钮与右下角 Controls/Code 浮条采用 9999px 全圆胶囊；Controls 弹层与 Code 抽屉采用 12px 圆角。（规范档位：`none`）

## 动效语言
- 平滑弹簧阻尼目标进度插值（60fps requestAnimationFrame），确保鼠标滚轮拨动、滑轨拖拽与点击词条时高亮波前流畅滑过整段宣言而无生硬阶跃。
- 连续逐词/逐字点亮算法：对总数 N 中的第 i 个词元与柔化窗口 S，局部激活度 a = clamp((progress * (N + S) - i) / S, 0, 1)，将不透明度由 dimOpacity（默认 0.18）线性映射至 1.0，并为强调渐变词元叠加柔和的可选辉光阴影。
- 当前波前指示器：正处于中段激活前沿的词元获得极细的 1px 高亮下划线脉动，使滚动阅读焦点始终清晰可辨。
- 自动巡航播放模式按可调倍速（0.5x 至 2.0x）从 0% 平滑推进至 100%，在完全点亮后停顿 900ms 再优雅重置循环；任何滚轮、点击或拖拽操作都会立即将控制权平滑交还给用户。
- 响应 prefers-reduced-motion：关闭自动巡航循环与速度平滑惯性，拖拽或点击时干脆直达目标显影进度。

## 品牌语气
精密暗黑编辑工程感——冷峻克制、静谧通透、富有光感与韵律节奏。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/scroll-linked-text-opacity-highlighter · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
