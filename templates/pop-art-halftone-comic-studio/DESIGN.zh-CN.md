---
name: "波普网点漫画印刷工作室"
name_en: "Pop Art Halftone Comic Studio"
rounded: "none"
colors:
  newsprint_cream: "#FFFDF5"
  pitch_ink_black: "#111111"
  canary_yellow: "#FACC15"
  signal_scarlet: "#EF4444"
  cyan_halftone: "#06B6D4"
  cobalt_press_blue: "#1D4ED8"
  bubblegum_magenta: "#EC4899"
  charcoal_halftone_ink: "#262626"
typography:
  comic_display_action_bursts: { family: "Bangers", weights: [400] }
  panel_captions_bold_studio_ui: { family: "Space Grotesk", weights: [500, 700] }
  dialogue_print_specs_body: { family: "DM Sans", weights: [400, 500, 700] }
spacing: "在 max-w-[1280px] 居中容器内搭建锐利漫画页沟槽架构，配 16px–24px 黑框分镜间距、24px–32px 面板内边距以及 64px–88px 桌面端章节间距（390px 移动端 44px）。"
radius: "波普粗野清晰度：0px–4px 利落矩形漫画分镜配 3px solid #111111 描边、9999px 椭圆对话气泡配 SVG 气泡尖尾，以及 2px 硬阴影控件胶囊。"
---

# 波普网点漫画印刷工作室 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **新闻纸米白** `#FFFDF5` — 高明度典藏漫画纸基底，衬托粗黑框线与高饱和油墨的张力
- **极黑墨线** `#111111` — 标志性 3px 漫画分镜边框、硬朗偏移阴影、网点勾线与主展示墨色（在 #FFFDF5 上达 WCAG AAA）
- **金丝雀黄** `#FACC15` — 首屏跨页底色、锯齿星芒填充、漫画标题条与触感高亮区块
- **信号猩红** `#EF4444` — 主行动按钮、醒目惊叹爆发点缀与叠层主标题硬阴影
- **青色网点** `#06B6D4` — 程序化本戴半调点阵、次级分镜底色与对话气泡青调阴影
- **钴蓝印墨** `#1D4ED8` — 深邃图像小说对比墨色、版画色版标识与高可见激活态标签
- **泡泡糖洋红** `#EC4899` — 备选丝网色系色卡、潮流贴纸徽章与俏皮网点高光
- **炭黑网点墨** `#262626` — 清晰易读的正文段落、版画规格参数与对话气泡文字（在 #FFFDF5 上达 WCAG AAA）

## 字体排版
- **漫画展示与拟声爆发体** — Bangers（OFL），字重 400。请自托管字体文件。
- **分镜标题与粗体工坊界面体** — Space Grotesk（OFL），字重 500/700。请自托管字体文件。
- **气泡对白与版画规格正文体** — DM Sans（OFL），字重 400/500/700。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1280px] 居中容器内搭建锐利漫画页沟槽架构，配 16px–24px 黑框分镜间距、24px–32px 面板内边距以及 64px–88px 桌面端章节间距（390px 移动端 44px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的波普版画艺术：程序化内联 SVG 本戴网点矩阵、配锯齿星芒与丝网刮刀插画的首屏三格漫画、支持离线 2x PNG Canvas 导出的实时定制 SVG 漫画海报工坊，以及 4 幅定制 SVG 丝网限量版画——零外部照片或图库插画。

## 形状与圆角
- 圆角规范：波普粗野清晰度：0px–4px 利落矩形漫画分镜配 3px solid #111111 描边、9999px 椭圆对话气泡配 SVG 气泡尖尾，以及 2px 硬阴影控件胶囊。（规范档位：`none`）

## 动效语言
- 干脆触感按压段落感（140ms cubic-bezier(0.2, 0.9, 0.3, 1)）：按钮与分镜卡片在按下时向右下位移 3px 并收缩极黑硬偏移阴影。
- 实时海报工坊 SVG 预览中的色系切换与星芒形变即时响应，并与首屏动作星芒保持同步。
- 悬停时展现利落漫画星芒微倾与网点徽章轻弹，在 prefers-reduced-motion 下平稳呈现静态。
- 所有区块在首屏绘制即完整可见（严禁依赖 opacity: 0 或 clip-path IntersectionObserver 隐藏陷阱），并严格尊重 prefers-reduced-motion。

## 品牌语气
干脆利落、机智鲜活、自信张扬并充满版画工匠气——致敬套印准星、丝网目数、半调网点与经典漫画拟声词，严禁出现任何公历年份或日期。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/pop-art-halftone-comic-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
