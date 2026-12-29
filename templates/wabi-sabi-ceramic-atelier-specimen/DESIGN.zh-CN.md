---
name: "侘寂手作陶艺工坊标本"
name_en: "Wabi-Sabi Ceramic Atelier Specimen"
rounded: "full"
colors:
  washi_paper: "#F3EFE6"
  kiln_ash_charcoal: "#23201D"
  warm_stone_surface: "#EBE5D9"
  iron_glaze_rust: "#9A5B3E"
  moss_lichen: "#5C6B57"
  weathered_driftwood: "#615A52"
  raw_linen_border: "#D8D0C2"
  deep_tenmoku: "#181512"
typography:
  display: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  body: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  mono: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "在 1360px 居中容器内贯彻宽松的「间（Ma）」诗意留白与刻意错落的非对称列偏移，配 1px #D8D0C2 极细分割线；桌面端区块纵向呼吸感为 96px–128px，390px 移动端为 56px。"
radius: "器物卡片、预约抽屉与按钮采用静谧克制的 3px 细腻微圆角（rounded-sm），保持手作器物边界的温润沉稳，避免圆润胶囊泛滥。"
---

# 侘寂手作陶艺工坊标本 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **原色和纸** `#F3EFE6` — 主未漂白和纸页面画布背景
- **窑灰炭黑** `#23201D` — 主深色前景色、衬线标题与高可读正文文字
- **暖石器面** `#EBE5D9` — 抬升卡片底色、釉色控制面板与预约抽屉托盘表面
- **铁釉锈褐** `#9A5B3E` — 主窑火强调色、预约 CTA 按钮、窑温标尺与柔和焦点高亮
- **苔藓绿** `#5C6B57` — 次级自然有机强调色、当季可约状态标记与当前釉系徽章
- **枯木灰褐** `#615A52` — 次级正文、器物克重参数与窑务批注（在 #F3EFE6 上满足 WCAG AA 对比度）
- **原麻细线** `#D8D0C2` — 1px 极细分隔线、器物相框描边与克制表单边框
- **深黑天目** `#181512` — 交互式窑温釉色器物预览器的暗色窑膛舞台背景

## 字体排版
- **展示标题** — Cormorant Garamond（OFL），字重 400/500/600。请自托管字体文件。
- **正文内容** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **等宽数据** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：在 1360px 居中容器内贯彻宽松的「间（Ma）」诗意留白与刻意错落的非对称列偏移，配 1px #D8D0C2 极细分割线；桌面端区块纵向呼吸感为 96px–128px，390px 移动端为 56px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：统一采用柔和漫射北窗自然光拍摄的博物馆级手作炻器静物摄影，以原色粗麻与哑光洞石为衬底，搭配暗色窑膛程序化 HTML5 Canvas 釉面光影研习器与内联 SVG 和纸纤维质感。

## 形状与圆角
- 圆角规范：器物卡片、预约抽屉与按钮采用静谧克制的 3px 细腻微圆角（rounded-sm），保持手作器物边界的温润沉稳，避免圆润胶囊泛滥。（规范档位：`full`）

## 动效语言
- 从容自然的有机过渡（380ms–550ms cubic-bezier(0.22, 1, 0.36, 1)），宛如窑火退温与静水微澜。
- 交互式 HTML5 Canvas 陶器预览随光标入射光角轻柔响应，拖动窑温时实时平滑插值釉面光泽、草木灰星点、开片冰裂纹密度与口沿铁锈出筋效果。
- 3:4 博物馆画框内的器物摄影图悬停时呈现克制的 scale-102 缓慢微放，零突兀弹跳。
- 所有区块首次渲染即默认可见（绝不依赖 opacity: 0 或 clip-path 隐藏），全局遵循 prefers-reduced-motion。

## 品牌语气
静谧、内省、精准且不疾不徐——以真实泥料产地、窑温读数与器物克重承载诗意克制，杜绝营销浮夸与公历年份。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/wabi-sabi-ceramic-atelier-specimen · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
