---
name: "液态胶囊分段标签切换器"
name_en: "Fluid Segmented Tab Switcher"
rounded: "full"
colors:
  pure_pitch_obsidian: "#040507"
  recessed_track_well: "#0B0E14"
  liquid_capsule_glass: "#1A202C"
  optical_specular_white: "#F8FAFC"
  recessed_platinum_ink: "#8B95A7"
  canvas_cyan_accent: "#38BDF8"
  motion_violet_accent: "#A78BFA"
  tokens_amber_accent: "#FBBF24"
  ship_emerald_accent: "#34D399"
  titanium_graphite_finish: "#0D1117"
  deep_indigo_void_finish: "#070916"
  studio_porcelain_finish: "#F7F8FA"
typography:
  tab_labels_drawer_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  controls_descriptions: { family: "Inter", weights: [400, 500, 600] }
  micro_status_telemetry_tsx_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全屏 100dvh 单展台构图，桌面端 1440×900 下悬浮液态胶囊宽 clamp(660px, 60vw, 880px)（约 60% 视口宽）、高 80px（内轨留白 8px、胶囊高 64px）；390×844 移动端适配为 calc(100vw - 24px) 的一体化 rounded-[28px] 外壳与内嵌 38px 微状态栏，零横向溢出；右下角胶囊距边 20px。"
radius: "桌面端主外壳、液态高亮胶囊、内联微状态胶囊及右下角浮层胶囊均采用全圆角（9999px）；紧凑移动端（<640px）一体外壳采用 28px；控制浮层采用 22px；代码抽屉左侧边缘采用 16px。"
---

# 液态胶囊分段标签切换器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纯净极黑曜石** `#040507` — 默认全屏 100dvh 零噪点深邃纯黑展台画布
- **精密凹槽轨道** `#0B0E14` — 悬浮液态胶囊外壳内部深邃机加工滑槽，带内阴影景深
- **液态玻璃胶囊** `#1A202C` — 抬升的滑动高亮胶囊基底，叠加半透明水银玻璃高光与顶部锐利边缘反光
- **光学镜面纯白** `#F8FAFC` — 激活标签主文字、顶部发丝高光峰值及代码抽屉标题色（在 #040507 上对比度 >18:1）
- **沉静铂金灰** `#8B95A7` — 未激活标签文字、浮层次级说明与等宽参数标签色（WCAG AA 对比度 >5.8:1）
- **画布晴空青** `#38BDF8` — Canvas 视图专属顶部光学折射色调与脉冲微状态指示点
- **动效星云紫** `#A78BFA` — Motion 视图专属顶部光学折射色调与脉冲微状态指示点
- **令牌琥珀金** `#FBBF24` — Tokens 视图专属顶部光学折射色调与脉冲微状态指示点
- **发布翠玉绿** `#34D399` — Ship 视图专属顶部光学折射色调与脉冲微状态指示点
- **钛灰石墨表面** `#0D1117` — 备选拉丝暗石墨展台画布，搭配 #161C26 滑槽与清冷银白高光棱边
- **深邃靛蓝夜空表面** `#070916` — 备选暮夜黑曜石展台画布，搭配 #11152B 滑槽与 #818CF8 钴紫光学棱边
- **棚拍瓷白表面** `#F7F8FA` — 备选日光高对比度展台表面，搭配 #E8ECF2 凹槽轨道、#FFFFFF 抬升胶囊与 #0F172A 深墨字色

## 字体排版
- **标签文字与抽屉标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **控制浮层与说明文案** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **微状态遥测与 TSX 代码** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 单展台构图，桌面端 1440×900 下悬浮液态胶囊宽 clamp(660px, 60vw, 880px)（约 60% 视口宽）、高 80px（内轨留白 8px、胶囊高 64px）；390×844 移动端适配为 calc(100vw - 24px) 的一体化 rounded-[28px] 外壳与内嵌 38px 微状态栏，零横向溢出；右下角胶囊距边 20px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码构建的光学暗色玻璃几何形态、多层 CSS 镜面高光渐变、凹槽投影与锐利 Lucide 矢量图标——零照片、零位图素材与外部 URL。

## 形状与圆角
- 圆角规范：桌面端主外壳、液态高亮胶囊、内联微状态胶囊及右下角浮层胶囊均采用全圆角（9999px）；紧凑移动端（<640px）一体外壳采用 28px；控制浮层采用 22px；代码抽屉左侧边缘采用 16px。（规范档位：`full`）

## 动效语言
- 速度感知弹簧过冲滑动胶囊：实时胡克定律弹簧求解器（stiffness 320、damping 24、mass 1）驱动胶囊滑行，水平速度动态拉伸 scaleX（最高 1.14x）并微压 scaleY（最低 0.92x），到位呈现清脆弹性微过冲。
- 顶部光学发丝高光折射：1px 发光发丝渐变以 60fps 通过 --rim-x 与 --capsule-x 追踪胶囊中心与指针水平坐标，微染激活视图专属强调色。
- 同步图标 + 文字形变过渡：选中标签触发 220ms Lucide 图标弹簧微弹与描边强化，同步提亮文字亮度与光学字重，未激活图标缩放回落至 0.94。
- 内联微状态纵向滑入切换：切换标签以 180ms 完成 10px 纵向位移淡入，同步更新脉冲指示点与机身底部暗夜光晕色调。
- 手势解锁触感点击音效：Web Audio API 纯代码合成双段式光学段落点击音，随标签 1→4 阶梯微升音高，严格在首次手势后激活并提供静音开关。
- 减弱动效无障碍适配：在 prefers-reduced-motion: reduce 下关闭速度拉伸、弹簧过冲与脉冲循环，回落为利落 120ms 状态切换。

## 品牌语气
精密机加工、静谧暗夜、光学玻璃般通透且具物理阻尼——如同悬浮于漆黑暗房空气中的阳极氧化金属与蓝宝石旋钮控制器。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/fluid-segmented-tab-switcher · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
