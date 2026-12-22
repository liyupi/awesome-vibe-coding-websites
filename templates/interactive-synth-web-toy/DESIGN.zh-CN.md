---
name: "互动合成器网页小玩具"
name_en: "Interactive Synth Web Toy"
colors:
  chassis: "#0D0618"
  panel: "#1A0D2E"
  raised: "#2A1648"
  key_violet: "#3B2170"
  line: "#5B3A91"
  hot_magenta: "#FF2BD6"
  electric_cyan: "#19F0FF"
  volt: "#C8FF2E"
  lilac_text: "#F3E8FF"
  silk: "#B9A6DC"
typography:
  display_wordmark_notes_headings_voice_and_button_labels: { family: "Unbounded", weights: [600, 800] }
  text_and_readouts_panel_labels_tagline_key_hints_notes_body_numbers: { family: "JetBrains Mono", weights: [400, 500, 700] }
spacing: "4px 基准。桌面端页面内边距 14px，移动端留白 16px。面板间距 10px，面板内边距 10-12px。1440x900 下乐器以 CSS Grid 撑满 100dvh：顶栏 48px、示波器 minmax(200px, 1fr)、走带 76px、音序器 273px、琴键 190px，说明卡片前无需滚动。1100px 以上为桌面布局；720-1099px 走带折为两行并允许滚动；720px 以下为堆叠移动布局。"
radius: "面板 14px，步进键 5px，按钮与音色分段 10px，入门预设标签全胶囊形，琴键顶直角底圆角 8px，播放按钮与旋钮为正圆形。"
---

# 互动合成器网页小玩具 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **机箱黑紫 Chassis** `#0D0618` — 页面背景色，以及高亮填充上的深色文字
- **面板深紫 Panel** `#1A0D2E` — 模块面板：示波器框、走带条、音序器网格、琴键面板
- **浮雕暗紫 Raised** `#2A1648` — 熄灭态控件、旋钮轨道、示波器刻度线
- **琴键紫罗兰 Key violet** `#3B2170` — 自然键顶部渐变色、旋钮帽高光
- **细线紫 Line** `#5B3A91` — 1px 面板、步进键与琴键边框
- **炽烈洋红 Hot magenta** `#FF2BD6` — 主视觉强调色：字标起点、播放按钮、音色 1 强调色、波形起点
- **电光青 Electric cyan** `#19F0FF` — 主视觉强调色：字标终点、复制链接按钮、音色 0 强调色、播放头
- **伏特荧光黄绿 Volt** `#C8FF2E` — 音色 2 强调色、第三张说明卡片标题
- **丁香浅紫 Lilac text** `#F3E8FF` — 正文文字、参数读数、键位提示
- **丝印灰紫 Silk** `#B9A6DC` — 丝印大写面板标签（在 Panel 上通过 AA 对比度）

## 字体排版
- **展示字体：字标、说明卡片标题、音色与按钮标签** — Unbounded（OFL），字重 600/800。请自托管字体文件。
- **正文与读数：面板标签、标语、键位提示、说明正文、数值** — JetBrains Mono（OFL），字重 400/500/700。请自托管字体文件。

## 间距与圆角
- 间距：4px 基准。桌面端页面内边距 14px，移动端留白 16px。面板间距 10px，面板内边距 10-12px。1440x900 下乐器以 CSS Grid 撑满 100dvh：顶栏 48px、示波器 minmax(200px, 1fr)、走带 76px、音序器 273px、琴键 190px，说明卡片前无需滚动。1100px 以上为桌面布局；720-1099px 走带折为两行并允许滚动；720px 以下为堆叠移动布局。
- 圆角：面板 14px，步进键 5px，按钮与音色分段 10px，入门预设标签全胶囊形，琴键顶直角底圆角 8px，播放按钮与旋钮为正圆形。

## 动效语言
- 动态主题色：随音色在根节点切换 --accent 与 --accent-2。音色 0：青、洋红；音色 1：洋红、青；音色 2：荧光黄绿、洋红。切换音色时色彩过渡 180ms。
- 琴键按下 60ms：translateY(2px)、底部厚边收起、填充转为 --accent、box-shadow 0 0 24px（60% --accent）。回弹 120ms。
- 播放头触发点亮的步进键时放大至 1.06 并提亮辉光 120ms，对应屏幕琴键在音符时值内同步亮起。
- 播放期间，走带条上的节拍 LED 在第 1、5、9、13 步闪烁 80ms。
- prefers-reduced-motion 下：无缩放、位移、辉光脉冲或色彩过渡；示波器绘静态波形；播放头仍照常步进，色彩即时切换。

## 视觉与图像风格
无照片、无插画、无音频采样文件。全部视觉由代码绘制：Canvas 2D 示波器、CSS 琴键、SVG 旋钮、内联 SVG 波形图标。页面底色 #0D0618 叠加左上 rgba(255,43,214,.16) 与右下 rgba(25,240,255,.12) 固定径向光晕。面板配 1px Line 边框、顶部内高光 rgba(243,232,255,.06) 及桌面四角 6px 螺丝圆点，为通用原创布局，不模仿任何真实硬件。

## 品牌语气
像暗色书桌上一台亮着微光的小机器：俏皮、富有触感、直截了当。标签短促并呈丝印大写等宽风格，句子平实，绝不居高临下地科普什么是合成器。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/interactive-synth-web-toy · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
