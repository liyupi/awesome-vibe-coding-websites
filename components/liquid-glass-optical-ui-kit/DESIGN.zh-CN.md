---
name: "液态玻璃光学 UI 套件"
name_en: "Liquid Glass Optical UI Kit"
rounded: "full"
colors:
  porcelain_studio: "#F3F6FA"
  abyssal_slate: "#070C14"
  glacier_ink: "#0E1726"
  prism_teal: "#14B8A6"
  refractive_indigo: "#4F46E5"
  amber_filament: "#F59E0B"
typography:
  display: { family: "Plus Jakarta Sans", weights: [600, 700] }
  body: { family: "Inter", weights: [400, 500, 600] }
  mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "顶部紧凑型 64px 光学控制栏，24px 三栏 Bento 画廊间距，28px 玻璃舞台内边距。"
radius: "20px 舞台框架圆角，16px 玻璃表面圆角，999px 胶囊控件圆角。"
---

# 液态玻璃光学 UI 套件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瓷白画布** `#F3F6FA` — 洁净的浅色工作室画布与卡片底色
- **深渊曜石** `#070C14` — 深邃的暗色画布模式背景
- **冰川墨蓝** `#0E1726` — 高对比度主标题与交互控件文字色
- **棱镜青绿** `#14B8A6` — 核心光学折射强调色与激活光环
- **折射靛蓝** `#4F46E5` — 辅助色散边缘高光与交互渐变色
- **暖琥珀丝** `#F59E0B` — 2700K 暖光灯具调光强调色

## 字体排版
- **展示标题** — Plus Jakarta Sans（OFL），字重 600/700。请自托管字体文件。
- **正文内容** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **等宽数据** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：顶部紧凑型 64px 光学控制栏，24px 三栏 Bento 画廊间距，28px 玻璃舞台内边距。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：四套纯程序化生成的动态背景（晨曦植境渐变网格、深海焦散光波、画廊瓷白网格、曜石暗室），零外部摄影图依赖。

## 形状与圆角
- 圆角规范：20px 舞台框架圆角，16px 玻璃表面圆角，999px 胶囊控件圆角。（规范档位：`full`）

## 动效语言
- 激活指示器、通知轻提示（Toast）与径向轮盘花瓣采用临界阻尼弹簧过渡（260ms，带细微过冲）
- 玻璃卡片支持实时指针镜面边缘高光追踪与平滑菲涅耳透明度调制

## 品牌语气
建筑级光学仪器质感：澄澈宁静的玻璃通透度、细腻的弹簧触感反馈、克制的编辑级排版、零视觉杂讯。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/liquid-glass-optical-ui-kit · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
