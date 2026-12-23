---
name: "3D 动态雕塑美术馆官网"
name_en: "3D Kinetic Sculpture Gallery Site"
rounded: "full"
colors:
  travertine_stone: "#F1ECE4"
  museum_slate: "#1C1B19"
  brushed_brass: "#B88A44"
  kiln_terracotta: "#C45B41"
  alabaster_white: "#FAF8F5"
typography:
  display: { family: "Cormorant Garamond", weights: [500, 600] }
  body: { family: "Inter", weights: [400, 500] }
  mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全出血 100dvh 美术馆中庭画布，搭配精致底部悬浮雕塑切换栏与静谧顶部刊头。"
radius: "磨砂石质展签面板 10px，雕塑切换胶囊按钮 999px。"
---

# 3D 动态雕塑美术馆官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **洞石暖灰** `#F1ECE4` — 天光映照的美术馆地面与展厅主背景
- **展厅石板黑** `#1C1B19` — 编辑感衬线排版与极简交互控件
- **拉丝黄铜** `#B88A44` — 动态雕塑悬臂杆与当前激活指示
- **窑烧赤陶** `#C45B41` — 配重圆盘视觉焦点点缀
- **雪花石膏白** `#FAF8F5` — 半透明展签与导览浮层底色

## 字体排版
- **展示标题** — Cormorant Garamond（OFL），字重 500/600。请自托管字体文件。
- **正文导览** — Inter（OFL），字重 400/500。请自托管字体文件。
- **等宽参数** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全出血 100dvh 美术馆中庭画布，搭配精致底部悬浮雕塑切换栏与静谧顶部刊头。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 实时 Three.js PBR 拉丝黄铜、雪花石膏、赤陶材质与天光洞石投影。

## 形状与圆角
- 圆角规范：磨砂石质展签面板 10px，雕塑切换胶囊按钮 999px。（规范档位：`full`）

## 动效语言
- 以 60fps 稳定更新的耦合阻尼摆动与风力扭矩物理仿真
- 在 4 件悬垂动态雕塑间切换时的平滑相机运镜过渡

## 品牌语气
静谧的欧洲当代艺术基金会格调：沐浴天光的洞石地面、拉丝青铜质感与考究的编辑感衬线图注。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-kinetic-sculpture-gallery-site · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
