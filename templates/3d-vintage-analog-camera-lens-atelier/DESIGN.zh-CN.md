---
name: "3D 复古胶片相机与光学镜头工坊"
name_en: "3D Vintage Analog Camera Lens Atelier"
rounded: "full"
colors:
  obsidian_stage: "#0A0908"
  machined_slate: "#141210"
  raw_machined_brass: "#D4A853"
  burnished_copper: "#B86B35"
  optical_coating_teal: "#2DD4BF"
  warm_alabaster: "#F4EFE6"
  muted_parchment: "#A89F91"
  anodized_hairline: "#2B251E"
typography:
  display_serif_headlines_engraving_preview_and_chapter_titles: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  body_copy_optical_notes_and_ui_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  engraved_aperture_scales_shutter_speeds_tolerances_and_serial_numbers: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "首屏为 100% 视口全幅工作台，仪器面板保持 12px/16px 精密信息密度；向下过渡至桌面端 max-w-[1380px] 居中策展章节并采用宽裕的 96px 纵向节奏，390px 移动端保持 20px 左右留白。"
radius: "精密倒角机械几何语言：仪器按钮与黄铜铭牌采用锐利 2px–4px 圆角，工坊卡片与画布视框采用 8px 圆角，仅物理旋钮与悬浮机位胶囊使用 9999px 全圆角。"
---

# 3D 复古胶片相机与光学镜头工坊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **曜石影棚黑** `#0A0908` — 主全幅 3D 舞台背景与深邃暗房底色
- **精加工炭岩** `#141210` — 抬升式仪器控制面板、光学规格卡与取景器外壳表面
- **原色车削黄铜** `#D4A853` — 主金属强调色、激活档位刻度圈、主操作按钮与雕刻高光
- **复古铜琥珀** `#B86B35` — 辅助暖包浆强调色、快门释放环高光与暖色散景光斑
- **镀膜光学青** `#2DD4BF` — 多层镜头增透镀膜微光、光线追迹路径、对焦重合指示与 MTF 高亮曲线
- **暖雪花石白** `#F4EFE6` — 高对比主展示标题与当前实时参数读数
- **柔羊皮纸灰** `#A89F91` — 辅助技术说明、坐标刻度与次级标签（深色表面 WCAG AA 对比度）
- **阳极细刻线** `#2B251E` — 精密 1px 机械分隔边框、刻度线与拨盘隔栏

## 字体排版
- **展示衬线主标题、铭文雕刻预览与章节标题** — Cormorant Garamond（OFL），字重 400/500/600/700。请自托管字体文件。
- **正文说明、光学笔记与界面控件** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **镌刻光圈刻度、快门速度、公差参数与机身编号** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：首屏为 100% 视口全幅工作台，仪器面板保持 12px/16px 精密信息密度；向下过渡至桌面端 max-w-[1380px] 居中策展章节并采用宽裕的 96px 纵向节奏，390px 移动端保持 20px 左右留白。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码程序化打造的博物馆级视觉：定制 Three.js 程序化几何体构建原创 [CAMERA_MODEL] 旁轴机身（独特八角切面肩部倒角、内凹旁轴光学窗、滚花黄铜拨盘、硫化硬胶蒙皮、卡口法兰与带 9 叶片可动光圈虹膜的多镜片镜头筒）、程序化 CanvasTexture 微颗粒凹凸贴图与实时黄铜雕刻板、实时 2D HTML Canvas 氛围感旁轴散景取景器模拟器，以及清晰矢量 SVG 光学镜片剖面图与 MTF 性能曲线图。零外部位图、零远程 HDRI、零图库照片。

## 形状与圆角
- 圆角规范：精密倒角机械几何语言：仪器按钮与黄铜铭牌采用锐利 2px–4px 圆角，工坊卡片与画布视框采用 8px 圆角，仅物理旋钮与悬浮机位胶囊使用 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 切换影棚视角（3/4 影棚、正面光圈、顶盖拨盘、光学剖视）时执行连续阻尼 Three.js 相机轨道插值，并伴随柔和的环境轮廓微光呼吸与自然拖拽惯性。
- 0% 至 100% 平滑弹簧缓动轴向爆炸展开，沿镜头光轴同步推移全部 7 片镀膜光学镜片、螺旋对焦筒、压圈与 9 叶片光圈座，并渐显汇聚光路追迹射线。
- 实时同步机械联动：调节光圈值平滑驱动 9 片交错光圈叶片旋转至准确物理通光口径；切换快门速度或 ISO 真实旋转机身顶盖黄铜拨盘并呈现干脆的档位回弹；触发快门时下压螺纹黄铜快门钮、拨动过片扳手回弹、触发短促暗房取景器黑场脉冲并递增胶片张数计数器。
- 完整支持 prefers-reduced-motion，关闭闲置浮动，使拨盘与爆炸剖视状态切换平稳利落、无眩晕感镜头横移。

## 品牌语气
建筑感、从容不迫、博物馆策展级光学匠造气质——以具体微米公差、克制的仪器排版与深邃曜石底色上的暖黄铜质感呈现，零营销空话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-vintage-analog-camera-lens-atelier · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
