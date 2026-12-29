---
name: "青花瓷墨浪品牌片头动效"
name_en: "Porcelain Ink Wave Title Sting"
rounded: "full"
colors:
  luminous_bone_china_white: "#FAFBFD"
  porcelain_glaze_mist: "#E2E8F0"
  kiln_cobalt_blue: "#1D4ED8"
  deep_sapphire_ink: "#1E3A8A"
  sky_underglaze_wash: "#60A5FA"
  midnight_kiln_shadow: "#172554"
  specular_glaze_white: "#FFFFFF"
  porcelain_teal_confirm: "#0D9488"
typography:
  graceful_wide_tracked_classical_serif_title_qinghua_atelier_edition: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  controls_popover_inputs_glaze_palette_chips_capsule_labels: { family: "Inter", weights: [400, 500, 600] }
  kiln_plate_readout_frame_counter_slide_over_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全出血 100vw x 100dvh 清透骨瓷白（#FAFBFD）陶瓷舞台，零滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端精致双线钴蓝釉框（约 88% 宽 × 84% 高）托举上中衬线主标题与下三分之一五重流动钴蓝釉浪；9:16 与 390x844 竖屏移动端重构为修长立轴瓷板构图（约 90% 宽 × 78% 高，胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。"
radius: "青花瓷板边框采用 4px 温润微弧并内嵌卷云转角弧线；右下角悬浮操作胶囊采用 999px 全胶囊圆角；控制/导出弹层采用 14px 圆角；输入框、预设与窑釉色块采用 8px 圆角。"
---

# 青花瓷墨浪品牌片头动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **清透骨瓷玉白** `#FAFBFD` — 全出血 100dvh 半透骨瓷胎体底色，配柔和窑釉径向玉润纵深
- **瓷釉微雾灰白** `#E2E8F0` — 细腻开片微光、外缘瓷盘倒角柔晕与远景水雾波纹层
- **窑变青花钴蓝** `#1D4ED8` — 招牌鲜润窑变钴蓝釉浪、祥云卷草纹章与莲纹线描
- **深邃靛青墨蓝** `#1E3A8A` — 高对比古典 Cormorant Garamond 主标题字色、双线瓷釉框线与深浪波谷
- **天青釉下水晕** `#60A5FA` — 沿动态浪峰自然羽化的半透明湿钴水彩釉下晕染丝带
- **午夜窑影深蓝** `#172554` — 精致底款纹章细节、激活态控制胶囊墨色与滑出代码抽屉深底
- **镜面瓷釉高白** `#FFFFFF` — 斜向滑过的莹润陶瓷镜面高光带与精致浪尖卷沫反光
- **青瓷碧玉确认绿** `#0D9488` — 精微播放确认指示点与代码抽屉复制成功勾选高亮

## 字体排版
- **典雅宽字距古典衬线主标题（QINGHUA · ATELIER EDITION）** — Cormorant Garamond（OFL），字重 400/500/600/700。请自托管字体文件。
- **控制弹层输入框、釉色色板芯片与胶囊标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **窑版读数、帧数计与右侧滑出代码抽屉** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全出血 100vw x 100dvh 清透骨瓷白（#FAFBFD）陶瓷舞台，零滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端精致双线钴蓝釉框（约 88% 宽 × 84% 高）托举上中衬线主标题与下三分之一五重流动钴蓝釉浪；9:16 与 390x844 竖屏移动端重构为修长立轴瓷板构图（约 90% 宽 × 78% 高，胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 清透骨瓷青花瓷板（#FAFBFD）：柔和窑釉径向暗角、对称钴蓝（#1D4ED8）祥云纹章与双线釉框、五重窑变钴蓝与深靛蓝（#1E3A8A）海水釉浪、斜向陶瓷镜面扫光与古典 Cormorant Garamond 衬线字标。零外部贴图或商标。

## 形状与圆角
- 圆角规范：青花瓷板边框采用 4px 温润微弧并内嵌卷云转角弧线；右下角悬浮操作胶囊采用 999px 全胶囊圆角；控制/导出弹层采用 14px 圆角；输入框、预设与窑釉色块采用 8px 圆角。（规范档位：`full`）

## 动效语言
- 严格由流逝秒数 t 驱动的确定性 60fps 8.0 秒无缝循环（480 帧，支持 0.5x–2.0x 变速），经由 renderPorcelainFrame(ctx, w, h, t, config) 纯函数计算并对外暴露 window.__vfSeek(t)，保证首尾逐像素零接缝重合。
- 关键第 0 帧即刻丰满雅致（0.00s–1.20s）：双线钴蓝釉框、四角对称祥云纹章、顶部莲瓣冠徽、QINGHUA · ATELIER EDITION 衬线主标及五重流动青花釉浪在 t = 0.00s 即全部清晰就位。
- 五重青花釉浪连续流动（0.00s–8.00s）：五层半透明窑变钴蓝釉浪按错落整数相位速度水平起伏，配瓷白卷浪与天青（#60A5FA）湿釉下晕边。
- 祥云纹章呼吸与陶瓷镜面釉光斜掠（1.20s–3.60s 与 4.80s–7.20s）：祥云团花以柔和正弦微幅舒展 1.5%，两道斜向镜面瓷釉高光（#FFFFFF）于 t = 2.40s 与 t = 6.00s 轻滑点亮瓷板与字缘。
- 青花微雾珠粒与减弱动效回退：32 颗确定性种子微珠自浪峰轻盈升腾；遵循 prefers-reduced-motion: reduce 时确定性定格于 t = 2.35s 釉光峰值帧。

## 品牌语气
传世青花博物馆级静奢美学——清透骨瓷玉白釉底、深邃窑变钴蓝与靛青晕染、精妙卷云花卉线描与从容编辑秩序。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/porcelain-ink-wave-title-sting · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
