---
name: "3D PCB 电路板检视器"
name_en: "3D PCB Circuit Board Inspector"
colors:
  esd_matte_obsidian: "#080B10"
  bench_slate: "#111620"
  silkscreen_white: "#EEF2F7"
  immersion_gold: "#F5C451"
  signal_cyan: "#38BDF8"
  copper_plane: "#E07A5F"
  classic_solder_emerald: "#0C3B2E"
  bench_hairline: "#1F2837"
typography:
  hardware_wordmark_board_model_section_headers: { family: "Space Grotesk", weights: [500, 600, 700] }
  clean_inspector_labels_component_descriptions: { family: "Inter", weights: [400, 500, 600] }
  refdes_u1_j1_temperatures_wattage_impedance_bom_usd: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "利落的 1440x900 桌面端硬件检视工作台（零垂直裁切或溢出）：54px 顶部工程顶栏、宽阔的中央 3D PCB 舞台（约占 66% 宽度），右侧紧邻 400px 精密叠层 / 热仿真 / BOM 检视控制台。390x844 移动端自适应为顶部醒目 3D PCB 舞台搭配下方分页式叠层 / 器件 / BOM 面板。"
radius: "精密硬件工作台圆角——舞台与检视卡片 12px、模式切换开关 8px、阻焊配色色块 999px。"
---

# 3D PCB 电路板检视器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **ESD 哑光黑曜** `#080B10` — 深色硬件工程工作台主画布背景
- **工作台石板灰** `#111620` — 停靠式器件检视器、叠层控制与 BOM 面板底色
- **丝印纯白** `#EEF2F7` — 主展示标题、PCB 丝印标记与清晰遥测读数
- **化学沉金** `#F5C451` — ENIG 沉金焊盘、走线高光、选中器件发光边框与主操作按钮
- **信号青蓝** `#38BDF8` — 动态数据总线脉冲、引脚遥测读数与激活层胶囊
- **覆铜赤红** `#E07A5F` — 内层电源/接地覆铜平面与热力图中温区热点
- **经典绿油阻焊** `#0C3B2E` — 默认深邃半透阻焊油墨 PCB 表面色
- **精密细线** `#1F2837` — 1px 控制台分隔线与器件规格表边框

## 字体排版
- **硬件品牌字标、板卡型号与区块标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **清爽检视标签与器件说明文案** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **位号（U1/J1）、温度、功耗、阻抗与 BOM 成本金额** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：利落的 1440x900 桌面端硬件检视工作台（零垂直裁切或溢出）：54px 顶部工程顶栏、宽阔的中央 3D PCB 舞台（约占 66% 宽度），右侧紧邻 400px 精密叠层 / 热仿真 / BOM 检视控制台。390x844 移动端自适应为顶部醒目 3D PCB 舞台搭配下方分页式叠层 / 器件 / BOM 面板。
- 圆角：精密硬件工作台圆角——舞台与检视卡片 12px、模式切换开关 8px、阻焊配色色块 999px。

## 动效语言
- 平滑阻尼 3D 轨道旋转，支持预设机位动画飞切（「等轴主视角」、「顶层丝印」、「底层覆铜」、「侧面叠层」）。
- 拖动 0–100% 四层叠层爆炸拆解滑块时，各层沿垂直轴丝滑分离，清晰显露 FR-4 芯板之间的 L2 接地覆铜、L3 电源覆铜与金属化过孔桶。
- 微亮的青色/金色数据包沿高速差分 PCB 走线平稳流淌，拖动算力负载（W）时实时触发热发光响应，全程完整遵循 prefers-reduced-motion 规范。

## 视觉与图像风格
100% 程序化 Three.js 四层电路板，具备倒角 FR-4 板边、沉金金属化安装孔、带激光刻印 1 号引脚圆点与金属引脚的深色环氧树脂 QFN 封装、不锈钢 USB-C 外壳、拉丝铝射频屏蔽罩、绕线功率电感、微型贴片陶瓷电容电阻、动态走线信号光晕以及实时红外热成像叠加层。

## 品牌语气
精密硬件工程美学——深色防静电工作台质感、手术级遥测精度、璀璨金铜工艺，杜绝浮夸科幻堆砌。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-pcb-circuit-board-inspector · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
