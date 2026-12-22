---
name: "3D CNC G 代码刀路模拟器"
name_en: "3D CNC G-Code Toolpath Simulator"
colors:
  machine_bed_dark: "#0C0F14"
  gunmetal_panel: "#151A23"
  machined_steel: "#263041"
  dro_white: "#F1F5F9"
  feed_cyan: "#22D3EE"
  rapid_amber: "#F59E0B"
typography:
  brand_mark_machine_mode_headers: { family: "Space Grotesk", weights: [500, 600, 700] }
  inspector_controls_presets_setup_sheet_copy: { family: "Inter", weights: [400, 500, 600] }
  g_code_console_xyz_dro_readouts_rpm_feedrate_cycle_times: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "满版 1440x900 CAM 工作台：48px 顶部程序栏、320px 左侧语法高亮可编辑 G 代码控制台、中央 Three.js 3D 刀路视口下方停靠 68px 双轨程序段与 Z 层进度条，以及 286px 右侧实时 XYZ DRO 数显、显示开关与加工周期遥测栏。390x844 移动端在标签式 DRO、G 代码与遥测面板上方堆叠醒目的 46vh 3D 视口与走带滑块。"
radius: "工业 CAM 严谨规范：DRO 数显窗与代码编辑器 2px、控件 4px、机位与着色模式胶囊 999px。"
---

# 3D CNC G 代码刀路模拟器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **机床暗底** `#0C0F14` — 3D CAM 视口主背景
- **枪灰面板** `#151A23` — G 代码编辑器、DRO 数显台与走带面板
- **精钢边框** `#263041` — 1px 仪表边框、行号槽与滑块轨道
- **数显莹白** `#F1F5F9` — XYZ 数字坐标读数与标题文案
- **切削青光** `#22D3EE` — 直线切削刀路与当前主轴加工进度
- **快移琥珀** `#F59E0B` — 快速定位移动、警告提示与主播放按钮

## 字体排版
- **品牌标志与机床模式标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **检视器控件、预设列表与工艺单正文** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **G 代码控制台、XYZ DRO 读数、主轴 RPM、进给速度与加工工时** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：满版 1440x900 CAM 工作台：48px 顶部程序栏、320px 左侧语法高亮可编辑 G 代码控制台、中央 Three.js 3D 刀路视口下方停靠 68px 双轨程序段与 Z 层进度条，以及 286px 右侧实时 XYZ DRO 数显、显示开关与加工周期遥测栏。390x844 移动端在标签式 DRO、G 代码与遥测面板上方堆叠醒目的 46vh 3D 视口与走带滑块。
- 圆角：工业 CAM 严谨规范：DRO 数显窗与代码编辑器 2px、控件 4px、机位与着色模式胶囊 999px。

## 动效语言
- 平滑的 60fps 3D 主轴插补行进，带动旋转螺旋刃刀具沿直线与螺旋圆弧段流畅走刀。
- 任何 G 代码文本修改均即时触发 3D 刀路几何实时重建。
- 在等轴测、XY 顶视、XZ 前视与 YZ 侧视加工视角之间平滑推拉过渡。

## 视觉与图像风格
100% 程序化 Three.js 3D CNC 刀路、半透明铝毛坯、旋转螺旋刃立铣刀以及数字 DRO 控制台。

## 品牌语气
机加工业级精密美学：高对比度深色光学视口、锐利 DRO 数显读数、零冗余花哨元素。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-cnc-g-code-toolpath-simulator · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
