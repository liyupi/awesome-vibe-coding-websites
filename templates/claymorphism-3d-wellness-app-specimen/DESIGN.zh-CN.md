---
name: "3D 黏土拟物疗愈应用风格标本"
name_en: "Claymorphism 3D Wellness App Specimen"
rounded: "full"
colors:
  warm_cream_clay: "#FBF6F0"
  plush_ivory_surface: "#FFFDF9"
  pistachio_clay: "#A7E3C2"
  coral_clay: "#FF9F89"
  sky_lilac_clay: "#C4B5FD"
  buttercream_clay: "#FDE68A"
  deep_cocoa_ink: "#2B2320"
  warm_taupe_muted: "#6E625B"
  clay_ambient_shadow: "#D8C7B8"
typography:
  display_sculptural_headings: { family: "Fredoka", weights: [500, 600, 700] }
  warm_ui_editorial_body: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  cadence_timers_css_tokens: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "在 max-w-[1280px] 居中容器中保持通透呼吸感，卡片内边距 24px–32px、网格间距 20px–28px 以确保多层外投影绝不被相邻容器裁切，桌面端区块纵向节奏 72px–96px（390px 移动端 48px）。"
radius: "主黏土卡片与舞台托座采用标志性 32px 蓬松雕塑大圆角（rounded-[32px]），交互习惯磁贴与嵌套托盘 24px，按钮、心情鹅卵石与开关采用 9999px 全胶囊圆角。"
---

# 3D 黏土拟物疗愈应用风格标本 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖奶油黏土** `#FBF6F0` — 主日光哑光粉彩页面画布背景
- **蓬松象牙面** `#FFFDF9` — 浮起的中性黏土卡片、悬浮胶囊导航栏与 Token 实验台托盘
- **开心果绿黏土** `#A7E3C2` — 标志性疗愈粉彩黏土，用于呼吸球光晕、连续打卡徽章与习惯完成态填充
- **珊瑚粉黏土** `#FF9F89` — 温暖愉悦的主行动按钮黏土、呼气暖光与重点交互高亮
- **晴空丁香紫** `#C4B5FD` — 柔和梦幻的晚间放松磁贴、滑块圆珠与次级雕塑小物件
- **奶油黄黏土** `#FDE68A` — 明快晨光黏土点缀，用于感恩图标、心情挂饰与高光鹅卵石
- **深可可墨色** `#2B2320` — 高对比度主标题、图标与清晰正文排版（在 #FBF6F0 上达 WCAG AAA）
- **暖灰褐次色** `#6E625B` — 次要说明文案、节拍元数据与等宽注释（在 #FBF6F0 上达 WCAG AA）
- **黏土环境阴影** `#D8C7B8` — 温润饼干色调外投影与右下角内环境阴影基底（绝不使用冰冷纯灰或纯黑）

## 字体排版
- **雕塑展示标题** — Fredoka（OFL），字重 500/600/700。请自托管字体文件。
- **温润界面与正文** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **节拍计时与 CSS Token** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1280px] 居中容器中保持通透呼吸感，卡片内边距 24px–32px、网格间距 20px–28px 以确保多层外投影绝不被相邻容器裁切，桌面端区块纵向节奏 72px–96px（390px 移动端 48px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的 3D 黏土拟物视觉：CSS 多层光影雕塑表面、带内高光月牙的径向渐变 3D 黏土球体、定制内联 SVG 哑光黏土小挂饰（叠石徽章、暖茶杯、晨光束、舒展叶、云朵、心情脸谱、声波柱）、细腻程序化 SVG 哑光陶土纹理，以及轻柔的 Canvas/SVG 环绕黏土微粒——零外部图片或图库照片。

## 形状与圆角
- 圆角规范：主黏土卡片与舞台托座采用标志性 32px 蓬松雕塑大圆角（rounded-[32px]），交互习惯磁贴与嵌套托盘 24px，按钮、心情鹅卵石与开关采用 9999px 全胶囊圆角。（规范档位：`full`）

## 动效语言
- 使用轻快弹簧阻尼过渡（320ms–480ms cubic-bezier(0.34, 1.56, 0.64, 1)）呈现黏土按压回弹、习惯磁贴完成弹跳与心情挂饰微颤。
- 交互式呼吸球在按住或自动引导时以 60fps 平滑插值缩放比例（1.0 至 1.24）、多层粉彩径向渐变色相、左上角高光位移与轻缓环绕的黏土微粒。
- 所有可交互黏土按钮与磁贴在按下时产生真实物理下陷（translateY(3px) scale(0.975)，同步收紧外投影并加深内阴影），松手后轻柔回弹。
- 所有区块在首屏渲染即 100% 可见（严禁使用 opacity: 0 或 clip-path 滚动显现陷阱），且全部弹簧与漂浮动画严格遵循 prefers-reduced-motion。

## 品牌语气
温暖、轻柔、轻盈且富有触感——具体的正念仪式、呼吸节拍与明确的光影参数，保持克制童趣，严禁出现任何公历年份或夸张营销词。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/claymorphism-3d-wellness-app-specimen · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
