---
name: "流式字阶与光学网格实验室"
name_en: "Fluid Typography & Optical Grid Lab"
rounded: "none"
colors:
  archival_paper: "#F6F2EA"
  drafting_card: "#FFFDF8"
  obsidian_ink: "#111318"
  signal_vermilion: "#E03A24"
  ultramarine_cobalt: "#1A4CE0"
  brass_ochre: "#B46B09"
  graphite_muted: "#525866"
  hairline_rule: "#D8D1C4"
typography:
  display_grotesque: { family: "Space Grotesk", weights: [400, 500, 600, 700] }
  editorial_specimen_serif: { family: "Fraunces", weights: [400, 500, 600, 700] }
  interface_sans: { family: "IBM Plex Sans", weights: [400, 500, 600, 700] }
  technical_mono: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "严格遵循 8px 建筑基线节律与 1px 细线网格分隔，工作台最大宽度 1400px，桌面端面板内边距 24px，移动端 16px。"
radius: "卡片与代码面板采用 2px 精密仪器锐利圆角，触觉按键与输入框为 4px，全圆角胶囊（9999px）仅用于激活断点与状态徽章。"
---

# 流式字阶与光学网格实验室 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **档案纸底** `#F6F2EA` — 主制图工作台背景底色
- **制图纸卡** `#FFFDF8` — 抬升样张纸面、参数控制面板与表格表面
- **黑曜墨黑** `#111318` — 主排版文字、建筑级细线规则与触觉按键硬偏移阴影
- **信号朱红** `#E03A24` — 首屏瑞士主强调色，用于基线与大写字高光学参考线、游标指针及主操作按钮
- **群青钴蓝** `#1A4CE0` — 首屏瑞士第二强调色，用于流式 clamp() 插值曲线、x 字高参考带与激活断点胶囊
- **黄铜赭石** `#B46B09` — 可读性警示括号、行宽临界提醒与 WCAG AA 边界标记
- **石墨灰调** `#525866` — 次级标签、标尺刻度数值与令牌注释（在档案纸底上满足 WCAG AA 对比度）
- **细线网格** `#D8D1C4` — 1px 瑞士结构网格边框、面板分割线与未激活滑轨底槽

## 字体排版
- **展示无衬线** — Space Grotesk（OFL），字重 400/500/600/700。请自托管字体文件。
- **编辑样张衬线** — Fraunces（OFL），字重 400/500/600/700。请自托管字体文件。
- **界面正文无衬线** — IBM Plex Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **技术等宽字体** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：严格遵循 8px 建筑基线节律与 1px 细线网格分隔，工作台最大宽度 1400px，桌面端面板内边距 24px，移动端 16px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 精密代码绘制的瑞士建筑风 SVG 图形：游标毫米刻度尺、带实时播放头的多阶流式 clamp() 斜率曲线图、实时 SVG 光学排版辅助网格（基线、大写字高、x 字高与栏间沟槽）、半圆行宽可读性仪表盘与几何游标卡尺品牌标识；零外部图片或位图。

## 形状与圆角
- 圆角规范：卡片与代码面板采用 2px 精密仪器锐利圆角，触觉按键与输入框为 4px，全圆角胶囊（9999px）仅用于激活断点与状态徽章。（规范档位：`none`）

## 动效语言
- 分段切换指示器、磁吸游标吸附与抽屉展开采用物理弹簧缓动（cubic-bezier(0.22, 1.28, 0.36, 1)，240ms）。
- 触觉机械按压回弹：交互按键带 2px 2px 0px #111318 硬偏移阴影，按压时干脆回落至 0px 0px 0px 并偏移 translate(2px, 2px)。
- 纯代码 Web Audio API 触觉微音效（18ms 旋钮/游标机械滴答声、12ms 网格拨动开关声、令牌复制/导出轻柔双音和弦），仅在用户首次交互后初始化并在顶栏常驻静音开关。
- 完整遵守 prefers-reduced-motion：将弹簧物理动画降级为干脆利落的瞬时状态切换。

## 品牌语气
瑞士编辑级精密克制：建筑结构清晰、触觉反馈扎实、条理分明、从容克制且无营销浮夸。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/fluid-typography-optical-grid-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
