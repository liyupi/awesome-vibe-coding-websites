---
name: "包豪斯模块化开关与电平表"
name_en: "Bauhaus Modular Switch & Meter"
rounded: "none"
colors:
  warm_drafting_ivory: "#F5F2EA"
  drafting_plate_white: "#FCFBF7"
  pitch_bauhaus_ink: "#111111"
  graphite_technical_gray: "#4B4842"
  warm_stone_slot: "#E4DFD3"
  bauhaus_primary_crimson: "#D62828"
  bauhaus_primary_cobalt: "#1D4ED8"
  bauhaus_primary_ochre: "#EAB308"
  crimson_tint_plate: "#FDECEC"
  cobalt_tint_plate: "#EDF2FE"
typography:
  module_heading_channel_titles_bold_uppercase_display_geometry: { family: "Space Grotesk", weights: [500, 600, 700] }
  dbfs_telemetry_channel_indices_trim_controls_tsx_code_drawer: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性画廊舞台，将一枚包豪斯开关板正中置于充裕的 #F5F2EA 暖调制图纸留白之中。桌面端宽 clamp(500px, 44vw, 590px)，内部 2px 实线 #111111 分割，顶栏内边距 20px，3 列等宽开关通道（最小高 210px、内边距 16px），16 段水平电平带内边距 20px，所有拨杆与增益按键触控热区 >=44px；390x844 手机端宽 calc(100vw - 24px)、0px 水平溢出；右下角控制栏固定于 16px 边距（bottom-4 right-4）。"
radius: "外框板、内部网格单元格、竖向滑槽、方形/三角拨帽、电平段、增益键与角落控制条严格 0px 直角；仅通道 01 圆形几何拨帽与微型信号状态点为 9999px 正圆。"
---

# 包豪斯模块化开关与电平表 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖调制图纸** `#F5F2EA` — 默认 100dvh 均匀纯色画廊舞台画布
- **制图版白** `#FCFBF7` — 开关板内部单元格、未激活滑槽与角落控制胶囊表面
- **包豪斯炭墨** `#111111` — 2px 结构网格分割线、6px 硬边偏置阴影、主标题与常规电平段（对比度 >16:1）
- **石墨工程灰** `#4B4842` — 次级通道副标题、刻度标尺与未激活微调标签（对比度 >7.5:1）
- **暖石滑槽** `#E4DFD3` — 内凹竖向拨杆轨道槽与未点亮电平段
- **包豪斯猩红** `#D62828` — 通道 01 圆形拨帽、猩红信号指示灯与峰值过载电平段
- **包豪斯钴蓝** `#1D4ED8` — 通道 02 方形拨帽、钴蓝激活状态块与中频电平段
- **包豪斯赭黄** `#EAB308` — 通道 03 三角拨帽、高动态电平段与激活增益高亮
- **淡猩红版底** `#FDECEC` — 通道 01 猩红母线开启时的平涂单元格浅底色
- **淡钴蓝版底** `#EDF2FE` — 通道 02 钴蓝母线开启时的平涂单元格浅底色

## 字体排版
- **模块标题、通道标签与醒目大写几何展示字** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **dBFS 遥测读数、通道序号、增益微调与 TSX 代码抽屉** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，将一枚包豪斯开关板正中置于充裕的 #F5F2EA 暖调制图纸留白之中。桌面端宽 clamp(500px, 44vw, 590px)，内部 2px 实线 #111111 分割，顶栏内边距 20px，3 列等宽开关通道（最小高 210px、内边距 16px），16 段水平电平带内边距 20px，所有拨杆与增益按键触控热区 >=44px；390x844 手机端宽 calc(100vw - 24px)、0px 水平溢出；右下角控制栏固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码包豪斯几何基元（CSS 圆/方、清脆 SVG 等边三角形拨帽、锋利分段电平条）与 Lucide 角落控制图标——零位图照片或外部 URL。

## 形状与圆角
- 圆角规范：外框板、内部网格单元格、竖向滑槽、方形/三角拨帽、电平段、增益键与角落控制条严格 0px 直角；仅通道 01 圆形几何拨帽与微型信号状态点为 9999px 正圆。（规范档位：`none`）

## 动效语言
- 机械拨杆行程：180ms cubic-bezier(0.22, 1, 0.36, 1) 沿校准轨道干脆竖向滑位，配清脆卡位与即时 2px 边框反色。
- 实时分段输出电平表：60fps requestAnimationFrame 多振荡器包络汇总开启通道谐波，带指数回落与峰值保持块。
- 主增益微调与静音响应：140ms 即时增益缩放与激活微调键的干脆平涂反色切换。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，拨杆位置即时切换，电平表展示当前开启通道的静态标称段高。

## 品牌语气
包豪斯几何功能主义、锋利 0px 印刷级精准、克制三原色秩序与干脆模拟继电器触感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/bauhaus-modular-switch-meter · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
