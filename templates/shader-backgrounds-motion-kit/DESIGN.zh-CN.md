---
name: "Shader 动态背景动效套件"
name_en: "Shader Backgrounds Motion Kit"
rounded: "lg"
colors:
  obsidian_rack: "#06090F"
  panel_carbon: "#10151F"
  chalk_text: "#F1F5F9"
  aurora_mint: "#34D399"
  ocean_indigo: "#38BDF8"
  amber_glow: "#F59E0B"
typography:
  display: { family: "Space Grotesk", weights: [600, 700] }
  body: { family: "Inter", weights: [400, 500] }
  mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "三栏式 GPU 工作室布局，居中为宽幅主画布，两侧搭配 280px 控制面板。"
radius: "着色器视口圆角 16px，预设色块卡片圆角 10px。"
---

# Shader 动态背景动效套件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **曜黑机架底** `#06090F` — 工作站主背景
- **碳灰面板** `#10151F` — 着色器预设栏与 Uniform 检查器
- **粉笔亮白** `#F1F5F9` — 主标签文字与数值读数
- **极光薄荷绿** `#34D399` — 默认主着色器色标节点
- **沧海靛青蓝** `#38BDF8` — 默认次着色器色标节点
- **琥珀暖光** `#F59E0B` — 暖调预设强调色

## 字体排版
- **展示标题** — Space Grotesk（OFL），字重 600/700。请自托管字体文件。
- **正文内容** — Inter（OFL），字重 400/500。请自托管字体文件。
- **等宽数据** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：三栏式 GPU 工作室布局，居中为宽幅主画布，两侧搭配 280px 控制面板。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 实时 WebGL GLSL 片元着色器渲染；零外部贴图与视频素材。

## 形状与圆角
- 圆角规范：着色器视口圆角 16px，预设色块卡片圆角 10px。（规范档位：`lg`）

## 动效语言
- 基于无缝周期函数 `cos(u_phase)`/`sin(u_phase)` 的循环数学计算，确保 100% 零跳帧无缝视频循环

## 品牌语气
画廊级生成式 Shader 乐器感：沉静曜黑画框、通透绚丽的发光画布、精准数值化的 Uniform 参数滑块。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/shader-backgrounds-motion-kit · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
