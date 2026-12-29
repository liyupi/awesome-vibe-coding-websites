---
name: "3D 模块化黑胶 Hi-Fi 唱机工坊"
name_en: "3D Modular Vinyl HiFi Turntable Lab"
rounded: "full"
colors:
  gallery_warm_paper: "#F6F1E7"
  linen_alabaster: "#FBF8F2"
  warm_travertine_sand: "#EAE1D2"
  espresso_walnut: "#231B15"
  smoked_umber: "#6B5E52"
  oiled_walnut_accent: "#6E4226"
  machined_champagne_brass: "#B88A44"
  vacuum_tube_amber: "#D96B27"
typography:
  mid_century_editorial_display: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  configurator_ui_notes: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  rpm_mass_pricing_telemetry: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "桌面端（1440x900）温润画廊双栏整屏布局：60px 亚麻雪花石顶栏、左侧约 64% 宽度 Three.js 3D 唱机展台（左上视角胶囊、底部走带与双模拟 VU 电平表控制坞）搭配 420px 可滚动材质配置栏；移动端（390x844）堆叠 320px 3D 展台、转速与 VU 控制坞及分标签配置器，左右 16px 内边距零横向溢出。"
radius: "柔和中古建筑圆角：配置器卡片与 VU 控制坞 16px，材质卡与结算行项 12px，转速切换与镜头胶囊 9999px。"
---

# 3D 模块化黑胶 Hi-Fi 唱机工坊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **画廊温润纸白** `#F6F1E7` — 明亮日光主页面底色与雕塑感 3D WebGL 展厅环境背景。
- **亚麻雪花石白** `#FBF8F2` — 顶部工坊栏、右侧配置检查器卡片、VU 表表壳与规格结算抽屉底色。
- **暖洞石沙灰** `#EAE1D2` — 分段胶囊轨道、1px 建筑细描边、材质色块凹槽与展台石座表面。
- **意式浓缩胡桃墨** `#231B15` — Cormorant Garamond 主编排标题、组件名称与高对比正文。
- **烟熏褐灰** `#6B5E52` — 次要声学公差参数、材质备注、VU 表刻度标注与未激活控件文字。
- **手擦胡桃木棕** `#6E4226` — 材质选中高亮边框、实木暖调强调色与次级结构化按钮。
- **精车香槟黄铜** `#B88A44` — 黄铜配重色标、33/45 RPM 频闪徽章、标签激活指示线与 VU 表针金边。
- **电子管琥珀橙** `#D96B27` — 双电子管灯丝辉光提示、落针运行态指示与主「定制结算 / 落针播放」CTA。

## 字体排版
- **中古编排展示标题** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **配置器界面与说明** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **转速、质量与报价遥测** — JetBrains Mono（OFL），字重 500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：桌面端（1440x900）温润画廊双栏整屏布局：60px 亚麻雪花石顶栏、左侧约 64% 宽度 Three.js 3D 唱机展台（左上视角胶囊、底部走带与双模拟 VU 电平表控制坞）搭配 420px 可滚动材质配置栏；移动端（390x844）堆叠 320px 3D 展台、转速与 VU 控制坞及分标签配置器，左右 16px 内边距零横向溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 Three.js 3D 硬件建模与日光 CanvasTexture 贴图：倒角胡桃木/阳极银/烟熏白蜡木底座、精加工转盘与 180g 同心细纹黑胶、外露橡胶皮带与黄铜滑轮、可动唱臂与滚花黄铜配重、发光双玻璃电子管与温润纸面双模拟 VU 表，零外部模型、HDRI 或远程照片。

## 形状与圆角
- 圆角规范：柔和中古建筑圆角：配置器卡片与 VU 控制坞 16px，材质卡与结算行项 12px，转速切换与镜头胶囊 9999px。（规范档位：`full`）

## 动效语言
- 带惯性阻尼的连续皮带驱动转盘旋转，在 33.3 RPM 与 45.0 RPM 间平滑变速（prefers-reduced-motion 下柔和停驻）。
- 650ms 阻尼运动学唱臂摆动落入黑胶导入槽，同步触发电子管灯丝预热辉光。
- 480ms 缓动 OrbitControls 镜头切换，覆盖画廊 3/4、唱臂特写、电子管唱放与正俯视预设。
- 60fps 弹簧阻尼双模拟 VU 表针随实时 Web Audio AnalyserNode RMS 信号摆动。
- 工坊规格结算抽屉采用 240ms cubic-bezier(0.22, 1, 0.36, 1) 滑出过渡。

## 品牌语气
中古现代静奢格调与温润棉纸建筑级工艺：美术馆式克制留白、温厚实木与精车黄铜质感、从容衬线排版节奏与可信 Hi-Fi 工程精度。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-modular-vinyl-hifi-turntable-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
