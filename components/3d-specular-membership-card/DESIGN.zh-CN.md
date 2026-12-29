---
name: "3D 镜面折射会员卡"
name_en: "3D Specular Membership Card"
rounded: "full"
colors:
  obsidian_void: "#070912"
  electric_cyan: "#22D3EE"
  prismatic_violet: "#7C3AED"
  champagne_gold: "#F4C97A"
  gallery_alabaster: "#EEF2F9"
  frost_mist: "#F4F7FC"
  slate_muted: "#94A3B8"
typography:
  display_card_wordmark: { family: "Space Grotesk", weights: [500, 600, 700] }
  studio_ui_controls: { family: "DM Sans", weights: [400, 500, 600] }
  serial_numbers_props_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "视口锁定的工作台构图（min-h-dvh 纵向弹性布局，围绕居中卡片留出充裕呼吸感：桌面端外边距 24px，390px 移动端 16px，56px 紧凑顶栏，居中弹性舞台上下至少保留 40px 留白，以及最大宽度 680px 的紧凑控制坞）。"
radius: "卡片外圆角 24px（rounded-3xl），内嵌芯片槽位圆角 12px；悬浮工作台顶栏与控制坞圆角 18px；分段背景切换胶囊与材质色点圆角 9999px 全胶囊；底部代码抽屉顶部圆角 24px。"
---

# 3D 镜面折射会员卡 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜虚空** `#070912` — 深色工作台主画布与环境渐变底色
- **电光青** `#22D3EE` — 主光学焦散光晕、镜面高光棱边与激活控件指示色
- **棱镜紫** `#7C3AED` — 辅助环境光晕与全息镭射折射色带
- **香槟金** `#F4C97A` — 暖调拉丝金属点缀与琥珀流金材质光泽
- **画廊霜白** `#EEF2F9` — 浅色工作台画布底色，搭配高对比深岩墨色文字（#0E1320）
- **霜雾白** `#F4F7FC` — 深色与渐变画布上的主高对比排版文字色
- **岩灰柔调** `#94A3B8` — 辅助微标签、实时倾角遥测读数与快捷键徽章

## 字体排版
- **展示标题与卡片字标** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **工作台界面与控件** — DM Sans（OFL），字重 400/500/600。请自托管字体文件。
- **序列号、属性与代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：视口锁定的工作台构图（min-h-dvh 纵向弹性布局，围绕居中卡片留出充裕呼吸感：桌面端外边距 24px，390px 移动端 16px，56px 紧凑顶栏，居中弹性舞台上下至少保留 40px 留白，以及最大宽度 680px 的紧凑控制坞）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制的精密光学质感：多层 CSS 3D 表面、程序化内联 SVG 微颗粒与扭索防伪网格纹理、几何六边形金属触点芯片 SVG、背面程序化光学验证矩阵 SVG，以及跟随指针变化的锥形/径向镜面光效。零外部图片或位图。

## 形状与圆角
- 圆角规范：卡片外圆角 24px（rounded-3xl），内嵌芯片槽位圆角 12px；悬浮工作台顶栏与控制坞圆角 18px；分段背景切换胶囊与材质色点圆角 9999px 全胶囊；底部代码抽屉顶部圆角 24px。（规范档位：`full`）

## 动效语言
- 基于 requestAnimationFrame 的临界阻尼弹簧物理（stiffness 180、damping 20），将指针 X/Y 坐标平滑插值为卡片 rotateX、rotateY、动态镜面眩光中心、全息色相角与底部投影位移。
- 流畅的 180 度 3D Y 轴卡片翻转（680ms cubic-bezier(0.22, 1, 0.36, 1)），伴随翻转中段微妙抬升缩放，以及徽章、芯片与文字层级间分明的 Z 轴视差深度。
- 可选慢速 8 字形自动巡航模式，无光标移动时也能轻柔摆动卡片，指针悬停或触控拖拽时无缝暂停。
- 材质预设胶囊、背景切换、翻转触发器与复制按钮均配备干脆的按压阻尼（按下时 scale 0.97），配合可选的 Web Audio 合成机械滴答音效。
- 完整支持 prefers-reduced-motion，开启后自动停用持续巡航、将倾斜弹簧归零为静止态，并简化翻转与抽屉过渡。

## 品牌语气
精密光学硬件工作室质感——利落、有触感、克制纯粹、画廊级呈现。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-specular-membership-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
