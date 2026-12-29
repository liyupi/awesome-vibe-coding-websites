---
name: "商业 3D 影视制作工作室官网"
name_en: "Commercial 3D Film Production House"
rounded: "none"
colors:
  carbon_obsidian: "#07080B"
  gunmetal_telemetry: "#10131A"
  matte_titanium: "#181D27"
  tungsten_bone: "#F4F6FA"
  cool_slate: "#96A2B8"
  chassis_grid_rule: "#252C3B"
  acid_volt: "#C8FF2E"
  signal_vermilion: "#FF3B30"
  depth_cyan: "#38BDF8"
typography:
  tactical_wide_display_headings: { family: "Syne", weights: [600, 700, 800] }
  technical_ui_and_body_copy: { family: "Space Grotesk", weights: [400, 500, 600, 700] }
  smpte_timecodes_telemetry_and_budget_readouts: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "最大容器宽度 1320px，搭配利落 1px #252C3B 轨道边框，移动端内边距 16px–20px、桌面端 32px；全视口冲击力首屏（min-h-[680px] lg:min-h-[760px]）衔接 96px 区块间距与十字准星结构分割线。"
radius: "外层舞台框架与估算卡片采用 4px 硬朗战术微圆角，遥测按钮与通道切换键 2px 锐利切角，仅实时 REC 指示点使用 9999px 正圆。"
---

# 商业 3D 影视制作工作室官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **碳素黑曜** `#07080B` — 主全幅暗黑战术舞台背景
- **枪灰遥测面** `#10131A` — 浮层 HUD 面板、商业案例卡片与预算估算工作台
- **哑光钛灰** `#181D27` — 交互控制胶囊、激活滑块与拆解实验室面板
- **钨丝骨白** `#F4F6FA` — 主高对比度展示标题与技术读数
- **冷峻石板灰** `#96A2B8` — 次级正文、管线说明与未激活遥测标签
- **机箱栅格线** `#252C3B` — 1px 战术 HUD 细线、准星四角括弧与结构线框
- **酸性荧光绿** `#C8FF2E` — 首屏主强调色：主 CTA 按钮填充（配 #07080B 深墨字）、激活机位准星、线框高光与时间线进度
- **信号朱红** `#FF3B30` — 首屏辅强调色：实时 REC 录制指示点、激活搓擦播放指针与加急工期警示
- **深度天青** `#38BDF8` — 白模/深度通道标识与材质光影遥测指示

## 字体排版
- **战术宽体展示标题** — Syne（OFL），字重 600/700/800。请自托管字体文件。
- **工业技术界面与正文** — Space Grotesk（OFL），字重 400/500/600/700。请自托管字体文件。
- **SMPTE 时间码、遥测读数与报价数据** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：最大容器宽度 1320px，搭配利落 1px #252C3B 轨道边框，移动端内边距 16px–20px、桌面端 32px；全视口冲击力首屏（min-h-[680px] lg:min-h-[760px]）衔接 96px 区块间距与十字准星结构分割线。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化代码生成的 3D 与动态图形：Three.js WebGL 实时硬表面抽象工业雕塑（涡轮陀螺核心、多面光学棱镜阵、参数化动态钛片阵列）配 2D Canvas 3D 投影自动降级兜底，交互式多帧程序化 Canvas 商业分镜配最终成片/线框分屏擦拭拆解，以及定制技术风 SVG 管线图。零外部图片、视频、HDRI、GLTF 模型或商业硬件外观轮廓。

## 形状与圆角
- 圆角规范：外层舞台框架与估算卡片采用 4px 硬朗战术微圆角，遥测按钮与通道切换键 2px 锐利切角，仅实时 REC 指示点使用 9999px 正圆。（规范档位：`none`）

## 动效语言
- 60fps Three.js 程序化几何体持续旋转、陀螺组件联动与阻尼指针轨道视角操控（在 prefers-reduced-motion 下切换为利落静态帧）。
- 最终着色、棚拍白模与线框骨架三种材质通道 120ms 瞬时切换，并伴随 HUD 闪烁确认。
- 商业案例卡片支持指针水平悬停搓擦与触屏滑杆搓擦，实时连续插值绘制程序化 Canvas 分镜帧与 SMPTE 时间码。
- 零滚动隐藏区块：页面加载后所有模块默认 opacity: 1 立即可见。

## 品牌语气
手术刀般精准、电影工业感、硬核战术遥测——纪律严明的制片工程美学，杜绝空洞的代理商辞藻。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/commercial-3d-film-production-house · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
