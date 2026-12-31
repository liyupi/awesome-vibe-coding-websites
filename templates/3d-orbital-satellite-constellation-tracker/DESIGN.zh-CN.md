---
name: "3D 低轨卫星星座测控系统"
name_en: "3D Satellite Constellation Tracker"
rounded: "full"
colors:
  void_obsidian: "#030711"
  cockpit_slate: "#091224"
  instrument_border: "#1b3358"
  starlight_white: "#eef5ff"
  telemetry_mist: "#8ea7c7"
  optical_cyan: "#22e6ff"
  solar_amber: "#ffb547"
  signal_emerald: "#34f5b5"
  thermal_coral: "#ff5d6c"
typography:
  display_hud_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_labels_descriptions: { family: "Inter", weights: [400, 500, 600] }
  telemetry_readouts_coordinates: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "桌面端采用 100vw x 100dvh 零滚动全屏测控驾驶舱；顶部指令栏高 52px，左侧（304px）与右侧（328px）悬浮玻璃面板距屏幕边缘内缩 14px，为中央 3D 地球与星座保留 >= 56% 的无遮挡视野。面板内边距 14px，仪表栅格间距 8px-10px，所有数字读数统一启用 tabular-nums 等宽对齐。"
radius: "利落工程倒角：悬浮玻璃 HUD 面板 12px，子卡片与场景预设 8px，按钮与输入框 6px，实时遥测状态胶囊 9999px。"
---

# 3D 低轨卫星星座测控系统 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深空曜黑** `#030711` — 深空画布底色与视口基础背景
- **测控岩青** `#091224` — 半透明磨砂玻璃 HUD 面板背景（78-84% 不透明度搭配柔和背景模糊）
- **仪表细线** `#1b3358` — 1px 遥测面板描边、细分割线与未激活滑块轨道
- **星光瓷白** `#eef5ff` — 主标题、实时关键遥测数值与高对比标签
- **遥测雾蓝** `#8ea7c7` — 次级说明、单位、表头与未选标签文案（符合 WCAG AA 对比度）
- **光链电青** `#22e6ff` — 主视觉强调色：星间激光束、大气边缘辉光、激活控件与低延迟区域
- **日冕琥珀** `#ffb547` — 次级戏剧强调色：地面站下行光束、夜侧城市灯光、选中路由跳段与仰角预警
- **信号翠绿** `#34f5b5` — 链路正常锁定徽章、高裕量链路预算指示与跨轨道面激光确认
- **热力珊瑚** `#ff5d6c` — 热力图叠加层中的高延迟极区缺口与链路裕量衰减提示

## 字体排版
- **展示标题与 HUD 抬头** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面标签与说明文字** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **遥测数值与坐标读数** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：桌面端采用 100vw x 100dvh 零滚动全屏测控驾驶舱；顶部指令栏高 52px，左侧（304px）与右侧（328px）悬浮玻璃面板距屏幕边缘内缩 14px，为中央 3D 地球与星座保留 >= 56% 的无遮挡视野。面板内边距 14px，仪表栅格间距 8px-10px，所有数字读数统一启用 tabular-nums 等宽对齐。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 WebGL 几何、自定义 GLSL 大气与昼夜星球着色器、高分辨率离屏 CanvasTexture 星球图集（陆地与海深反照率、海洋高光遮罩、地形凹凸浮雕、夜侧城市灯光与云层）以及利落的 Lucide 与自定义内联 SVG 航天徽标。零外部图片、零 HDRI 拉取、零第三方 CDN。

## 形状与圆角
- 圆角规范：利落工程倒角：悬浮玻璃 HUD 面板 12px，子卡片与场景预设 8px，按钮与输入框 6px，实时遥测状态胶囊 9999px。（规范档位：`full`）

## 动效语言
- 96 颗卫星沿真实 3D 开普勒椭圆轨道以 60fps 持续递推，配合平滑四元数姿态朝向（星体对地定向、太阳翼随速度/光照定向）与缓慢漂移的地球云层。
- 动态光子数据包沿激活的多跳星间激光链路流动，地面站追踪锥随卫星过境实时扫描并脉冲闪烁。
- 带阻尼的 OrbitControls 旋转缩放，并在切换相机预设（全球、极区、地面锁定、追星）或点击卫星/地面站时执行弹簧插值平滑飞行过渡。
- HUD 控件采用 160ms 阻尼回弹，Canvas/SVG 实时遥测折线图平稳左移且无抖动；完整遵循 prefers-reduced-motion，开启时降低轨道播放速率并停用脉冲闪烁。

## 品牌语气
精密航天测控仪表风格：沉着、权威、信息密集但视觉克制，将严谨工程术语与电影级轨道光影融为一体。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-orbital-satellite-constellation-tracker · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
