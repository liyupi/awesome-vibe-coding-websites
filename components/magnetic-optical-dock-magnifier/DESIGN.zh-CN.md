---
name: "磁吸光学玻璃悬浮坞放大器组件"
name_en: "Magnetic Optical Dock Magnifier"
rounded: "full"
colors:
  crisp_studio_porcelain: "#F6F8FB"
  obsidian_dark_stage: "#0B0E14"
  optical_frost_dock: "#FFFFFF"
  optical_rim_hairline: "#DCE3EE"
  ink_slate_primary: "#0F172A"
  cool_mist_secondary: "#64748B"
  aurora_indigo_core: "#4F46E5"
  prism_violet_bloom: "#8B5CF6"
  spectral_cyan_glint: "#06B6D4"
  acoustic_rose_coral: "#F43F5E"
typography:
  floating_glass_tooltip_titles_controls_popover_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  tooltip_status_tags_chrome_labels_control_options: { family: "Inter", weights: [400, 500, 600] }
  physics_parameter_values_scale_sigma_tsx_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #F6F8FB 上将单一光学磨砂玻璃悬浮程序坞严格居中并保留充裕留白。1440x900 桌面端静止程序坞宽约 548px、高 80px（水平内边距 14px、52px 图标与 10px 间距，Vault/Command 前设 1px 竖线分隔，底部留 6px 活跃点轨道），悬停放大时平滑向上并向两侧自然延展。390x844 移动端优雅适配为 4x2 光学玻璃托盘（max-w-[calc(100vw-24px)]、>=52px 触控目标、0px 横向溢出）。右下角舞台控件距边 16px（bottom-4 right-4）。"
radius: "光学玻璃悬浮程序坞外框 24px，原创工作室圆角方砖图标 14px，磨砂悬浮提示气泡与活跃状态点 9999px，右下角舞台控件胶囊 9999px，Controls 浮层 16px，Code 抽屉左侧 14px。"
---

# 磁吸光学玻璃悬浮坞放大器组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **清透摄影棚瓷白** `#F6F8FB` — 默认满屏 100dvh 均一纯色亮色摄影棚画布底色，零背景渐变或纹样
- **深邃曜石暗台** `#0B0E14` — 通过 data-vf-stage-chrome 主题按钮切换的可选暗色摄影棚画布底色
- **光学磨砂玻璃白** `#FFFFFF` — 半透明光学磨砂浮动程序坞主体基底（76% 不透明度叠加 backdrop-blur-2xl）
- **光学折射细边灰** `#DCE3EE` — 光学玻璃外框细线、工具区竖向分隔线与亮色舞台胶囊描边
- **深邃岩墨主字** `#0F172A` — 高对比度磨砂悬浮提示文字、暗色程序坞基底与主控制标签
- **轻雾次级灰** `#64748B` — 辅助标签文字、控制浮层说明与未激活舞台控件触发器
- **极光靛蓝主核** `#4F46E5` — Canvas 图标主渐变锚点、活跃状态圆点微光与键盘聚焦外环
- **棱镜紫罗兰晕** `#8B5CF6` — Shader 图标虹彩棱镜强调色与程序坞斜边微弱折射高光
- **光谱青蓝闪光** `#06B6D4` — Canvas、Shader 与 Metrics 矢量图标的极光高光折射点缀
- **声学珊瑚玫红** `#F43F5E` — Synth 图标暖色声学渐变主色与触感活力高光

## 字体排版
- **磨砂悬浮提示标题与 Controls 浮层标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **提示气泡状态标识、舞台胶囊文案与控制选项** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **物理参数数值（倍率/扩散宽度）与 TSX 代码抽屉** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #F6F8FB 上将单一光学磨砂玻璃悬浮程序坞严格居中并保留充裕留白。1440x900 桌面端静止程序坞宽约 548px、高 80px（水平内边距 14px、52px 图标与 10px 间距，Vault/Command 前设 1px 竖线分隔，底部留 6px 活跃点轨道），悬停放大时平滑向上并向两侧自然延展。390x844 移动端优雅适配为 4x2 光学玻璃托盘（max-w-[calc(100vw-24px)]、>=52px 触控目标、0px 横向溢出）。右下角舞台控件距边 16px（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：src/components/DockIcons.tsx 中纯手工精绘的 8 枚 100% 原创多层内联 SVG 工作室图标（Canvas、Shader、Console、Notes、Synth、Metrics、Vault、Command），搭配极光渐变、精密几何与光学倒角以及 Lucide 舞台控件图标（零第三方商标、零照片、零外部网络资源）。

## 形状与圆角
- 圆角规范：光学玻璃悬浮程序坞外框 24px，原创工作室圆角方砖图标 14px，磨砂悬浮提示气泡与活跃状态点 9999px，右下角舞台控件胶囊 9999px，Controls 浮层 16px，Code 抽屉左侧 14px。（规范档位：`full`）

## 动效语言
- 60fps 连续高斯近场放大：指针滑过桌面端程序坞时平滑将悬停及邻位图标放大至最高 1.52x、垂直抬升至 -15px 并动态拓宽间距而不重叠。
- 光学磨砂提示胶囊滑现：悬停或键盘聚焦图标时在顶点上方 150ms 弹簧淡入轻抬显示磨砂玻璃名称胶囊。
- 弹性点击起跳与活跃圆点切换：点击图标触发两段弹性起跳（0 -> -16px -> 0 -> -6px -> 0）并平滑缩放切换底部 4.5px 发光活跃圆点。
- 棱镜光学边缘高光：悬停图标时在其顶部玻璃倒角与程序坞磨砂边沿呈现克制镜面折射高光。
- 明暗摄影棚舞台切换：点击 data-vf-stage-chrome 主题按钮时 240ms 平滑切换清透瓷白（#F6F8FB）与深邃曜石（#0B0E14）舞台及玻璃对比度。
- 手势门控 Web Audio 光学音效：点击触发清脆结晶轻响，首次手势解锁后滑过图标伴随音高微渐进磁吸微滴答，遵循静音与 prefers-reduced-motion。

## 品牌语气
清透光学玻璃精密质感——轻盈、通透、触感细腻，内蕴克制的极光折射光泽而毫无视觉杂讯。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/magnetic-optical-dock-magnifier · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
