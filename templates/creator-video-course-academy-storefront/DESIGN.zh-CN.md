---
name: "创作者视频课程学院官网"
name_en: "Creator Video Course Academy Storefront"
rounded: "full"
colors:
  warm_editorial_parchment: "#F5F0E6"
  warm_linen_surface: "#FDFBF7"
  cinema_charcoal_monitor: "#121316"
  monitor_bezel_slate: "#1E2128"
  deep_espresso_ink: "#1A1816"
  muted_umber_ink: "#5E5850"
  tally_vermilion: "#D94426"
  kodak_amber_gold: "#C88A24"
  editorial_rule_stone: "#DFD8CA"
  studio_emerald: "#2B7A57"
typography:
  editorial_display_accent_italic_serif: { family: "Instrument Serif", weights: [400] }
  primary_headings_humanist_ui_body: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  smpte_timecodes_telemetry_specs: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "居中容器 max-w-[1280px]，左右内边距 px-5 sm:px-8 lg:px-10，纵向区块间距 py-16 lg:py-24 并以 1px #DFD8CA 细线区隔；卡片内部留白 p-6 至 p-8，网格间距保持 16px-24px。"
radius: "规整的编辑部几何语言：外层影院监看器与定价卡 16px（rounded-2xl），课程条目与作品卡 12px（rounded-xl），按钮与交互控件 8px（rounded-lg），状态提示徽标与筛选标签采用全胶囊圆角（rounded-full）。"
---

# 创作者视频课程学院官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖调编辑部羊皮纸** `#F5F0E6` — 页面主背景画布，传递温润从容的纸本编辑部质感
- **暖亚麻卡片面** `#FDFBF7` — 浮起内容卡片、课程大纲条目、学员拆解卡片与自学版定价卡底色
- **影院炭黑监看器** `#121316` — 高对比度深色播放器边框、交互式 Canvas 课程演播台与实训营主推卡底色
- **监看器深岩灰** `#1E2128` — 深色监看器内部的嵌套控件、播控栏、示波器底框与次级面板
- **深焙浓缩墨黑** `#1A1816` — 浅色羊皮纸背景上的主标题与高对比度正文文字
- **沉静赭褐灰** `#5E5850` — 羊皮纸表面上的眉标、大纲注释、次级说明与元数据文字
- **提示灯朱红** `#D94426` — 取自电影摄影机录制提示灯的主强调色，用于首屏斜体焦点词、REC 圆点、当前播放头与主报名按钮
- **胶片琥珀金** `#C88A24` — 第二高辨识度暖色强调，用于首屏片门遥测数据、波形峰值、示波器高光与实训营重点标记
- **细线石膏灰** `#DFD8CA` — 利落的 1px 区块分隔线、卡片描边与网格参照线
- **演播室翠绿** `#2B7A57` — 学员成果核验徽标、完课率标记与 Web Audio 开启状态指示

## 字体排版
- **编辑部斜体衬线焦点字** — Instrument Serif（OFL），字重 400。请自托管字体文件。
- **主标题与人文无衬线正文** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **SMPTE 时间码与遥测参数** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：居中容器 max-w-[1280px]，左右内边距 px-5 sm:px-8 lg:px-10，纵向区块间距 py-16 lg:py-24 并以 1px #DFD8CA 细线区隔；卡片内部留白 p-6 至 p-8，网格间距保持 16px-24px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制的原创工作室视觉，零外部图片或视频流：高 DPI HTML5 Canvas 程序化影院预览帧（动态宽银幕光晕、胶片颗粒、移动几何建筑构图、RGB 分量示波器、矢量示波器、非线性时间线轨道、节奏曲线图、多轨频谱仪）与定制 SVG 技术图解（片门标识、光学取景框示意图、分镜接触印相带）。

## 形状与圆角
- 圆角规范：规整的编辑部几何语言：外层影院监看器与定价卡 16px（rounded-2xl），课程条目与作品卡 12px（rounded-xl），按钮与交互控件 8px（rounded-lg），状态提示徽标与筛选标签采用全胶囊圆角（rounded-full）。（规范档位：`full`）

## 动效语言
- 首屏影院 Canvas 与课程大纲 Canvas 模拟器通过 requestAnimationFrame 以 60fps 流畅渲染，配备清晰播放/暂停控件，并在 prefers-reduced-motion 下回退为精致静态帧。
- 切换课程模块时，监看器遥测顶栏与 Canvas 模拟器状态在 220ms cubic-bezier(0.22, 1, 0.36, 1) 内平滑过渡，并支持可选 Web Audio 机械刻度音。
- 悬停学员作品卡片时上浮 -2px，并在 180ms 内点亮 1px 提示灯朱红取景器四角标线。
- FAQ 折叠面板与分期金额数字平稳切换且无布局抖动；所有区块内容默认可见，不使用阻塞滚动观察器的 clip-path 隐藏。

## 品牌语气
编辑部质感、工作室落地感、克制、精准、坦诚——宛如资深纪录片剪辑师分享真实时间线功底，拒绝浮夸营销话术。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/creator-video-course-academy-storefront · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
