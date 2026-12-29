---
name: "波普艺术漫画冲击横幅动效"
name_en: "Pop Art Comic Slam Banner Motion"
rounded: "none"
colors:
  warm_comic_stock: "#FFFDF5"
  pitch_black_ink: "#111111"
  canary_starburst_yellow: "#FACC15"
  scarlet_action_red: "#EF4444"
  process_cyan_pop: "#06B6D4"
  cobalt_ink_accent: "#2563EB"
  newsprint_cream_shade: "#F3ECD8"
  signal_mint_pop: "#10B981"
typography:
  explosive_comic_starburst_headline_launch_day_speech_bubble_shouts: { family: "Bangers", weights: [400] }
  tilted_ribbon_sub_banner_new_drop_corner_stamp_controls_popover_action_capsule: { family: "Space Grotesk", weights: [500, 600, 700] }
  issue_code_tag_frame_readout_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全出血 100vw x 100dvh 暖调漫画原纸（#FFFDF5）配 3px 炭黑漫画外框，零滚动与常驻工具栏。1440x900 桌面端居中约 760px x 450px 双层星爆与四角不遮挡对话气泡；390x844 竖屏移动端星爆缩至约 340px 宽（胶囊上方预留 >= 76px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。"
radius: "0px 3px 炭黑漫画框线与角标方盒；多尖星爆与尖尾漫画气泡；右下角悬浮胶囊 999px；粗框弹层 12px。"
---

# 波普艺术漫画冲击横幅动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖调漫画原纸** `#FFFDF5` — 全出血 100dvh 复古新闻漫画纸舞台底色，辅以细腻暖调本戴纸纹
- **炭黑漫画墨线** `#111111` — 锐利 3px 漫画画格边框、星爆与气泡描边、6px 硬边偏移投影与粗体字墨
- **金丝雀星爆黄** `#FACC15` — 核心 18 角锯齿星爆主填色、左上厂牌角标底色与激活胶囊高亮
- **猩红动感叠影** `#EF4444` — 星爆下层错位叠印红影、高能对话气泡底色与放射状本戴红点
- **印刷青丝带蓝** `#06B6D4` — 倾斜 NEW DROP 丝带条、交替放射半调网点与 60FPS! 气泡亮点
- **钴蓝套印点缀** `#2563EB` — 次级漫画徽章描边层次与画角印刷套准十字细节
- **复古新闻浅米** `#F3ECD8` — 放射速度线交替暖米射线与柔和纸缘过渡
- **信号薄荷绿** `#10B981` — 对话气泡高光点缀色（SHIP NOW!）与代码抽屉复制成功勾选确认色

## 字体排版
- **爆发力漫画星爆主标与对话气泡喊话** — Bangers（OFL），字重 400。请自托管字体文件。
- **倾斜丝带副标、角标印记、控制弹层与操作胶囊** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **期号编码标签、帧号读数与代码抽屉** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全出血 100vw x 100dvh 暖调漫画原纸（#FFFDF5）配 3px 炭黑漫画外框，零滚动与常驻工具栏。1440x900 桌面端居中约 760px x 450px 双层星爆与四角不遮挡对话气泡；390x844 竖屏移动端星爆缩至约 340px 宽（胶囊上方预留 >= 76px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 波普漫画印刷美术：暖新闻纸、3px 炭黑外框、24 道旋转放射速度线与本戴网点、金黄/猩红双层星爆、倾斜青丝带与粗描边对话气泡。零外部剪贴画。

## 形状与圆角
- 圆角规范：0px 3px 炭黑漫画框线与角标方盒；多尖星爆与尖尾漫画气泡；右下角悬浮胶囊 999px；粗框弹层 12px。（规范档位：`none`）

## 动效语言
- 严格由流逝秒数 t 驱动的确定性 60fps 7.0 秒无缝循环（420 帧，支持 0.5x–2.0x 变速），经由 renderPopArtFrame(ctx, w, h, t, config) 计算并暴露 window.__vfSeek(t)。
- 关键第 0 帧即刻爆发成画（0.00s–1.20s）：t = 0.00s 时 3px 漫画边框、旋转本戴速度线、双层星爆、硬影主标与首枚 60FPS! 气泡全部锐利入画。
- 星爆微震与错落气泡弹入（0.00s–2.20s）：星爆利落微弹，ZERO CODE! 与 SHIP NOW! 以弹性挤压拉伸依次弹入并同步漫画啵声。
- 高能定格与半调律动（2.20s–5.40s）：三枚气泡同台展示，24 道放射速度线完成整数扇叶无痕旋转，网点随节拍微脉。
- 利落回环至第 0 帧（5.40s–7.00s）：气泡轻盈回弹收束回归 t = 0.00s 零空白；遵循 prefers-reduced-motion: reduce 时静停于 t = 2.80s。

## 品牌语气
高能中世纪波普漫画印刷美学——温润复古新闻纸底、粗重利落 3px 炭黑描边、高饱和 CMYK 金黄/猩红/青三原色、本戴半调网点与明快弹簧节奏。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/pop-art-comic-slam-banner-motion · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
