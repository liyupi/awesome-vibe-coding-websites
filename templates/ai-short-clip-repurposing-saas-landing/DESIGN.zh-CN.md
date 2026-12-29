---
name: "AI 短视频智能切片 SaaS 官网"
name_en: "AI Short Clip Repurposing SaaS Landing"
rounded: "full"
colors:
  obsidian_void_canvas: "#07080C"
  precision_slate_surface: "#0E1118"
  graphite_control_well: "#151924"
  hairline_glass_border: "#242B3D"
  pure_signal_white: "#F4F6FB"
  cool_steel_slate: "#94A0B8"
  electric_violet_pulse: "#7C5CFF"
  luminous_cyan_signal: "#22D3EE"
  virality_mint: "#34D399"
  signal_amber: "#F59E0B"
typography:
  hero_display_precision_section_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  interface_controls_body_copy: { family: "Inter", weights: [400, 500, 600, 700] }
  timecodes_virality_scores_roi_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "居中高密度 SaaS 网格，最大宽度 max-w-[1280px]，左右内边距 px-5 sm:px-8，纵向区块间距 py-16 lg:py-24；工作台子面板采用紧凑 p-4 至 p-6 内边距与 12px-20px 间距。"
radius: "精密玻璃硬件质感：首屏工作台外窗与定价卡 20px（rounded-2xl），切片列表项与 Bento 卡片 12px（rounded-xl），操作按钮与画幅分段开关 8px（rounded-lg），评分徽标采用全胶囊圆角（rounded-full）。"
---

# AI 短视频智能切片 SaaS 官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜石虚空画布** `#07080C` — 主背景画布，利落极净的深邃暗黑基底
- **精密深岩面板** `#0E1118` — 浮起切片工作台外框、Bento 模块、ROI 计算器控制台与定价卡片底色
- **石墨控件凹槽** `#151924` — 音频波形轨道槽、切片队列条目、未激活胶囊与滑块轨道底色
- **玻璃细线描边** `#242B3D` — 利落的 1px 结构边框与通透卡片外轮廓
- **纯净信号白** `#F4F6FB` — 主标题、激活态动态字幕与关键数值读数
- **冷钢次级灰** `#94A0B8` — 高 AA 对比度的次级正文、辅标与说明文字
- **电光紫脉** `#7C5CFF` — 主发光强调色，用于首屏径向光网、当前切片高亮选区与主转化按钮
- **流光青信号** `#22D3EE` — 第二高对比度发光强调色，用于人脸自动追踪框、动态蹦字高亮词与 ROI 曲线
- **传播薄荷绿** `#34D399` — 切片传播潜能分徽标、钩子强度进度条与年付省钱标签
- **峰值琥珀** `#F59E0B` — 音频波形能量峰值点、切镜标记与字幕重点强调色

## 字体排版
- **首屏展示与精密区块标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面控件与正文内容** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **时间码、传播分与 ROI 遥测数据** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：居中高密度 SaaS 网格，最大宽度 max-w-[1280px]，左右内边距 px-5 sm:px-8，纵向区块间距 py-16 lg:py-24；工作台子面板采用紧凑 p-4 至 p-6 内边距与 12px-20px 间距。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 本地代码绘制的原创工程视觉，零外部文件：高 DPI HTML5 Canvas 双说话人演播室动态画面（抽象建筑棚灯、移动人物剪影、流光青自动人脸追踪准星、带发光 AI 高光选区的音频波形条、实时动态蹦字字幕渲染器）以及定制 SVG 图标、评分圆环与安全区线框。

## 形状与圆角
- 圆角规范：精密玻璃硬件质感：首屏工作台外窗与定价卡 20px（rounded-2xl），切片列表项与 Bento 卡片 12px（rounded-xl），操作按钮与画幅分段开关 8px（rounded-lg），评分徽标采用全胶囊圆角（rounded-full）。（规范档位：`full`）

## 动效语言
- 首屏浏览器切片工作台以 60fps HTML5 Canvas 流畅播放，支持说话人追踪准星平滑插值、音频驱动 EQ 脉冲与逐词同步的动态蹦字字幕过渡。
- 点击模拟本地视频导入时，触发一道利落的 1100ms 流光青紫扫描光束自左向右横扫波形画布，随后精准锁定最高分高光片段。
- 在 9:16、1:1、16:9 画幅之间切换时，预览视口尺寸在 260ms cubic-bezier(0.22, 1, 0.36, 1) 内丝滑变形，同时保持主讲人居中构图。
- 传播分环形仪表与 ROI 对比条随交互实时顺滑补间；所有内容默认可见，不使用阻塞滚动的 clip-path 隐藏，并在 prefers-reduced-motion 下优雅降级。

## 品牌语气
利落、工程化、高响应、扎实可信——像一支为日更制片团队打造的精密视频工程工具，杜绝浮夸营销空话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ai-short-clip-repurposing-saas-landing · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
