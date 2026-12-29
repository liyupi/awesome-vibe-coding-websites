---
name: "液态玻璃悬浮空间媒体播放器"
name_en: "Glass Floating Spatial Media Player"
rounded: "none"
colors:
  pure_obsidian_stage: "#060911"
  refractive_smoked_glass: "#101626"
  specular_fresnel_rim: "#DCE8FF"
  glass_hairline_divider: "#242E45"
  luminous_frost_ink: "#F4F7FF"
  mist_slate_ink: "#8F9BB8"
  aurora_cyan_glow: "#5CE1E6"
  spatial_indigo_prism: "#7B61FF"
  nebula_rose_tint: "#E86FA8"
  orbital_teal_emerald: "#38D9A9"
typography:
  track_titles_play_state_labels_drawer_headers: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  artist_subtitle_queue_tracks_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  tabular_elapsed_total_timecodes_spatial_badge_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性舞台，将一枚精巧折射液态玻璃媒体播放器正中悬浮于充裕的 #060911 黑曜石留白之中。桌面端宽 clamp(416px, 34vw, 468px)，内边距 22px，封面 88pxx88px，垂直间距 16px，触控目标 >=44px；390x844 手机端宽 calc(100vw - 28px)、内边距 18px、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "液态玻璃主壳 24px 圆角配 1px 菲涅耳镜面边；程序化专辑封面 14px 圆角方形；进度条轨、播放/暂停玻璃球、频谱柱顶帽、空间微徽章与右下角控制胶囊均为 9999px 全胶囊圆角；Controls 弹层与队列曲目行 16px 圆角。"
---

# 液态玻璃悬浮空间媒体播放器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纯黑曜石画布** `#060911` — 默认 100dvh 均匀纯色舞台背景
- **折射烟熏玻璃** `#101626` — 半透明液态玻璃播放器主壳核心底色（叠加 72% 透明度与背景模糊）
- **镜面菲涅耳高光边** `#DCE8FF` — 极细 1px 对角菲涅耳镜面边框高光与玻璃顶缘反光
- **玻璃细线分隔** `#242E45` — 细腻内部分隔线、进度槽轨道与次级按钮边环
- **冰霜明澈白** `#F4F7FF` — 曲目标题、主控图标与当前队列高亮文字（对比度 >15:1）
- **雾蓝板岩灰** `#8F9BB8` — 音乐人副标题、等宽时间码、音质徽章与未选曲目行（对比度 >6.2:1）
- **极光青辉** `#5CE1E6` — 曲目 1 程序化封面主光、频谱柱尖端与进度条极光渐变起点
- **空间靛蓝棱镜** `#7B61FF` — 曲目 1–2 极光折射中段、当前队列强调色与液态玻璃折射晕染
- **星云玫瑰晕** `#E86FA8` — 曲目 2 程序化极光封面高光与收藏红心强调色
- **轨道青翠** `#38D9A9` — 曲目 3 程序化极光封面与音频实时播放状态圆点

## 字体排版
- **曲目标题、状态标签与抽屉标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **音乐人副标题、队列列表与 Controls 界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **等宽已播/总时间码、空间规格徽章与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性舞台，将一枚精巧折射液态玻璃媒体播放器正中悬浮于充裕的 #060911 黑曜石留白之中。桌面端宽 clamp(416px, 34vw, 468px)，内边距 22px，封面 88pxx88px，垂直间距 16px，触控目标 >=44px；390x844 手机端宽 calc(100vw - 28px)、内边距 18px、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 本地 Canvas/SVG 程序化极光渐变封面艺术、多层 CSS 液态玻璃菲涅耳反射边、动态频谱柱与 Lucide 矢量图标——零外部图片、音频文件或外链 URL。

## 形状与圆角
- 圆角规范：液态玻璃主壳 24px 圆角配 1px 菲涅耳镜面边；程序化专辑封面 14px 圆角方形；进度条轨、播放/暂停玻璃球、频谱柱顶帽、空间微徽章与右下角控制胶囊均为 9999px 全胶囊圆角；Controls 弹层与队列曲目行 16px 圆角。（规范档位：`none`）

## 动效语言
- 程序化极光封面流变：88px 专辑封面画布内以 60fps 轻柔流动极光丝带，播放时舒展律动，暂停时静谧呼吸。
- 动态频谱柱均衡器：18 根极光频谱柱由真实 Web Audio AnalyserNode FFT 频段驱动，配 28ms 上冲与 90ms 衰减平滑插值。
- 可拖拽玻璃进度条：指针捕获丝滑拖动，按住时镜面玻璃珠由 1.0 平滑放大至 1.25 并实时刷新等宽时间码。
- 内嵌迷你队列抽屉手风琴：在玻璃卡片底部以 240ms cubic-bezier(0.22, 1, 0.36, 1) 平滑展开高度与透明度。
- 液态玻璃播控按压反馈：播放/暂停主球与上/下一曲玻璃按钮按压微缩至 scale(0.94) 并伴随菲涅耳高光微移。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，封面定格为饱满静态极光构图，频谱与抽屉切换平顺无高频闪烁。

## 品牌语气
通透发光、空间悬浮感、午夜黑曜石质感、温润声学氛围与精密折射玻璃极简主义。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/glass-floating-spatial-media-player · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
