---
name: "弹簧物理与贝塞尔动效实验室"
name_en: "Spring Physics & Bezier Motion Lab"
colors:
  precision_graph_white: "#FAFAFA"
  pure_instrument_surface: "#FFFFFF"
  graphite_ink: "#111827"
  harmonic_cobalt: "#2563EB"
  overshoot_vermilion: "#E11D48"
  drafting_hairline: "#E2E8F0"
typography:
  crisp_swiss_headings_preset_chips_control_labels: { family: "Inter", weights: [400, 500, 600, 700] }
  stiffness_damping_zeta_ms_settling_time_css_linear_output: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "均衡的 12 列瑞士工作室布局，在 1440x900 桌面端完整容纳曲线图 + 实时 UI 测试台 + 代码导出区；在 390x844 移动端转为清爽的纵向堆叠。"
radius: "利落的 8px 卡片与 999px 正圆可拖拽触感 SVG 控制柄。"
---

# 弹簧物理与贝塞尔动效实验室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **精密绘图纸白** `#FAFAFA` — 带有淡雅坐标网格的瑞士工程绘图台主画布
- **纯白仪表表面** `#FFFFFF` — 曲线编辑器、UI 预览舞台与代码导出卡片
- **石墨墨黑** `#111827` — 主排版文字、清晰坐标轴与活跃控制柄描边
- **谐振钴蓝** `#2563EB` — 主活跃动效曲线、P1 控制柄与重播主按钮
- **过冲朱红** `#E11D48` — P2 控制柄、过冲阈值（>1.0）高亮区与速度峰值标记
- **制图细线灰** `#E2E8F0` — 1px 网格线、面板边框与坐标刻度线

## 字体排版
- **利落的瑞士风标题、预设标签与控件文案** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **刚度、阻尼、阻尼比 zeta、毫秒级稳定时间与 CSS linear() 代码输出** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：均衡的 12 列瑞士工作室布局，在 1440x900 桌面端完整容纳曲线图 + 实时 UI 测试台 + 代码导出区；在 390x844 移动端转为清爽的纵向堆叠。
- 圆角：利落的 8px 卡片与 999px 正圆可拖拽触感 SVG 控制柄。

## 动效语言
- 直接用指针拖拽 SVG 贝塞尔控制柄时，以 60fps 零卡顿实时更新曲线几何、组件预览舞台与 CSS 输出代码
- 同步时间轴游标同时扫过位移曲线、HTML5 Canvas 速度图表与实时 UI 预览卡片

## 视觉与图像风格
纯粹的瑞士工程矢量曲线、细腻坐标网格与交互式 HTML5 Canvas 物理遥测图。

## 品牌语气
瑞士工程绘图台——细腻的坐标方格纸、富有触感的可拖拽控制节点、等宽对齐的毫秒级遥测数据，绝无多余装饰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/spring-physics-bezier-motion-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
