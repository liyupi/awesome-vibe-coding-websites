---
name: "独立移动应用发布着陆页与媒体资料包"
name_en: "Indie Mobile App Press Kit Showcase"
rounded: "full"
colors:
  glacial_daylight_ground: "#F3F6FB"
  frosted_glass_panel: "#FFFFFF"
  mist_hairline: "#D8E2F0"
  obsidian_ink: "#0F172A"
  cool_slate: "#475569"
  alpine_cobalt: "#2563EB"
  glacier_sky_cyan: "#0EA5E9"
  warm_persimmon_coral: "#F97316"
  midnight_app_canvas: "#0B1120"
typography:
  product_display_ui: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700, 800] }
  editorial_quote_reader_accent: { family: "Instrument Serif", weights: [400] }
  tokens_shortcuts_latencies: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1180px 最大宽度居中版式，桌面端 96px 通透区块垂直韵律（移动端 56px）；Bento 单元间距 16px–20px，磨砂玻璃卡片内边距 24px–28px。"
radius: "柔和光学精密比例：悬浮无边框移动应用画布卡 28px 连续观感圆角，磨砂 Bento 与定价卡片 20px，内嵌控件 12px，徽章与分段主题切换器 999px 全胶囊圆角。"
---

# 独立移动应用发布着陆页与媒体资料包 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **冰川日光底色** `#F3F6FB` — 通透清亮的日光主背景，叠加柔和钴蓝与暖橘大气光晕网格
- **磨砂玻璃面板** `#FFFFFF` — 半透明玻璃卡片（74%–86% 不透明度配 20px 背景模糊）与明朗日间应用画布表面
- **薄雾细描边** `#D8E2F0` — 1px 细腻边框，勾勒磨砂玻璃卡片、Bento 单元与定价面板
- **黑曜深墨** `#0F172A` — 主标题、核心数字与高对比度正文色（日光底色 WCAG AAA）
- **冷岩灰** `#475569` — 辅助文案、元信息说明与轻量化导航标签
- **高山钴蓝** `#2563EB` — 主交互强调色，用于主行动按钮、激活标签页、选中标签与首屏光晕核心
- **冰川天青** `#0EA5E9` — 次级清透光泽色，用于语音波形条、加密同步脉冲与光网高光
- **暖柿珊瑚** `#F97316` — 温暖日光平衡点缀，出现在首屏氛围光晕、置顶笔记胶囊与任务勾选圆环中
- **午夜应用画布** `#0B1120` — 切换午夜墨黑主题时专用于实时交互式移动应用演示框的深岩黑曜表面

## 字体排版
- **产品展示与界面** — Plus Jakarta Sans（OFL），字重 400/500/600/700/800。请自托管字体文件。
- **编排引语与阅读衬线** — Instrument Serif（OFL），字重 400。请自托管字体文件。
- **色值标记、快捷键与延迟数据** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：1180px 最大宽度居中版式，桌面端 96px 通透区块垂直韵律（移动端 56px）；Bento 单元间距 16px–20px，磨砂玻璃卡片内边距 24px–28px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制磨砂玻璃界面卡片、几何矢量 [BRAND] 图标徽标、交互式 SVG 双链图谱、动态语音波形柱、几何 SVG 扫码徽章，以及媒体资料包内通过 HTML Canvas 本地渲染的 1024x1024 PNG 应用图标。严格零商用智能手机边框、硬件按键或外部图库照片。

## 形状与圆角
- 圆角规范：柔和光学精密比例：悬浮无边框移动应用画布卡 28px 连续观感圆角，磨砂 Bento 与定价卡片 20px，内嵌控件 12px，徽章与分段主题切换器 999px 全胶囊圆角。（规范档位：`full`）

## 动效语言
- 悬停或点选左右倾斜移动应用画布时触发 300ms cubic-bezier(0.22, 1, 0.36, 1) 弹簧透视微浮，不遮挡中央交互主屏
- 切换日光纸感、暖麻米白、午夜墨黑与北欧岩灰主题时，三张移动应用演示画布同步执行 260ms 平滑色彩与表面过渡
- 任务勾选完成、模拟语音采集波形柱、Bento 实时搜索高亮与剪贴板复制提示均配备利落微交互反馈
- 完整遵守 prefers-reduced-motion，关闭透视倾斜并即时切换主题

## 品牌语气
通透、克制、自信的独立匠心——真诚直白、零营销弹窗、零空洞流行词。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/indie-mobile-app-press-kit-showcase · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
