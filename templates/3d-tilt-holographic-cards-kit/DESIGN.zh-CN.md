---
name: "3D 倾斜全息卡片组件套件"
name_en: "3D Tilt Holographic Cards Kit"
rounded: "full"
colors:
  obsidian_gallery: "#07090F"
  velvet_slate: "#101521"
  chalk_light: "#F8FAFC"
  champagne_gold: "#F2C45A"
  holo_cyan: "#38BDF8"
  prism_violet: "#A855F7"
typography:
  display: { family: "Space Grotesk", weights: [600, 700] }
  body: { family: "Inter", weights: [400, 500, 600] }
  mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "32px 充裕展厅网格间距，确保 3D 透视翻转边缘不会裁切相邻卡片。"
radius: "收藏级卡片圆角 20px，控制面板表面圆角 14px。"
---

# 3D 倾斜全息卡片组件套件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜展厅黑** `#07090F` — 深邃画廊展台背景，凸显全息金属箔高光质感
- **丝绒岩灰** `#101521` — 顶部控制栏与灯箱检视面板表面
- **粉笔瓷白** `#F8FAFC` — 高对比度文字与浅色展厅模式基底
- **香槟鎏金** `#F2C45A` — 创始会员卡面金属烫金点缀
- **全息电青** `#38BDF8` — 主虹彩衍射光谱色带
- **棱镜幻紫** `#A855F7` — 辅助全息彩虹反光色带

## 字体排版
- **展示标题** — Space Grotesk（OFL），字重 600/700。请自托管字体文件。
- **正文内容** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **等宽数据** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：32px 充裕展厅网格间距，确保 3D 透视翻转边缘不会裁切相邻卡片。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 多层 CSS 圆锥/线性全息金属箔着色、程序化 SVG 几何徽章与细腻金属微纹理；零外部图片。

## 形状与圆角
- 圆角规范：收藏级卡片圆角 20px，控制面板表面圆角 14px。（规范档位：`full`）

## 动效语言
- 随光标位置实时弹簧插值的 rotateX/rotateY 3D 倾斜交互
- 600ms 3D Y 轴卡片翻转，呈现压印工艺背面细节

## 品牌语气
将触感奢品实物摄影的美学转译为实时 CSS 3D 光学着色器表现。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-tilt-holographic-cards-kit · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
