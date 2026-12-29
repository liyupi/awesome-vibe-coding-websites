---
name: "3D 声学耳机爆炸拆解故事"
name_en: "3D Acoustic Headphone Exploded Story"
rounded: "full"
colors:
  alabaster_studio: "#F2F5F9"
  optical_frost: "#FFFFFF"
  precision_slate_ink: "#101723"
  acoustic_cobalt: "#1D5EF2"
  voice_coil_copper: "#C96A34"
  titanium_mist: "#DCE3EE"
  graphite_technical: "#4B586B"
typography:
  sculptural_hardware_display_chapter_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  editorial_body_copy_interactive_controls: { family: "Inter", weights: [400, 500, 600, 700] }
  frequency_readouts_tolerances_layer_indices: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "利落的瑞士 8px 间距韵律：内容容器最大宽度 1320px，移动端水平内边距 20px、桌面端 48px；粘性爆炸拆解叙事下方保持 96px 舒展区块间距，克制的磨砂 HUD 面板规整停靠于视口四角，让 3D 耳机统领画面中央留白。"
radius: "精密机加工圆角：主磨砂 HUD 面板与预订卡 20px，声学预设卡片与层级标签 12px，饰面色卡与 ANC 模式切换采用 9999px 全圆胶囊。"
---

# 3D 声学耳机爆炸拆解故事 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **雪花石影棚白** `#F2F5F9` — 清透磨砂日光背景画布与主浅色内容表面
- **光学磨砂白** `#FFFFFF` — 半透明玻璃态 HUD 卡片（74% 不透明度叠加 18px 模糊）与悬浮参数表面
- **精密板岩墨** `#101723` — 主标题、深色声学遥测工程区块底色与高对比精密排版
- **声学钴蓝** `#1D5EF2` — 主交互 CTA、实时 ANC 降噪衰减曲线、当前章节高亮与拆解滑块强调色
- **音圈赤铜** `#C96A34` — 平板铜蚀刻音圈导线、暖铜金属点缀与相位标记
- **钛雾浅灰** `#DCE3EE` — 建筑级细分隔线、磨砂玻璃描边与技术坐标网格
- **石墨技术灰** `#4B586B` — 正文、校准标注与次级遥测元数据（满足 WCAG AA 对比度）

## 字体排版
- **雕塑感硬件主标与章节标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **正文叙事与交互控件** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **频响读数、公差与层级编号** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：利落的瑞士 8px 间距韵律：内容容器最大宽度 1320px，移动端水平内边距 20px、桌面端 48px；粘性爆炸拆解叙事下方保持 96px 舒展区块间距，克制的磨砂 HUD 面板规整停靠于视口四角，让 3D 耳机统领画面中央留白。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创程序化 Three.js 工业监听耳机几何建模，搭配自定义 CanvasTexture 喷砂钛金属贴图、六边形冲孔声学栅格网格、蛇形铜质平板振膜电路纹理、天然胡桃木声学饰环木纹与微麂皮法线贴图，由程序化 RoomEnvironment 影棚柔光箱布光。辅以实时 Canvas/SVG 频响曲线与内联几何品牌图标。零外部照片与零 CDN 链接。

## 形状与圆角
- 圆角规范：精密机加工圆角：主磨砂 HUD 面板与预订卡 20px，声学预设卡片与层级标签 12px，饰面色卡与 ANC 模式切换采用 9999px 全圆胶囊。（规范档位：`full`）

## 动效语言
- 连续阻尼轨道展示，整机具备轻柔的 0.25 Hz 垂直悬浮呼吸感，并支持通过 OrbitControls 顺滑指针拖拽旋转。
- 滚动联动 + 手动可拖动的轴向爆炸视图插值（进度 0.0 至 1.0），沿 X 轴丝滑分离全部 7 组声学组件，并随章节编排相机视角（前 3/4 景别 -> 侧面平板核心 -> 振膜特写 -> 全轴测爆炸图）。
- 切换喷砂原色钛、烟熏胡桃铜、北欧钴蓝与冰川哑光陶瓷四种阳极氧化饰面时，执行 350ms 平滑 PBR 材质过渡。
- 60fps 实时 Canvas FFT 频谱柱与动态对数频响曲线，在开放式监听、被动隔音与自适应混合 ANC 模式间平滑形变。
- 严格遵守 prefers-reduced-motion：禁用静息悬浮漂移与镜头滑行插值，完整保留即时章节跳转、手动拆解拖动与全部 Web Audio 频谱可视化。

## 品牌语气
瑞士精密工业工艺——沉着、严谨、声学专业权威，兼具触感与克制，杜绝夸张营销口吻。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-acoustic-headphone-exploded-story · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
