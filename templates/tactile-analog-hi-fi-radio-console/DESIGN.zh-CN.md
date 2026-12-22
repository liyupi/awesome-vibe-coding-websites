---
name: "触感模拟 Hi-Fi 收音机控制台"
name_en: "Tactile Analog Hi-Fi Radio Console"
colors:
  warm_ceramic_shell: "#EAE7DF"
  studio_desk_linen: "#DDD9CE"
  brushed_matte_aluminum: "#CFD0CB"
  slate_dial_ink: "#1C1E21"
  signal_industrial_orange: "#E84E1B"
  warm_dial_amber: "#FFB649"
  power_forest_green: "#2A8C56"
typography:
  engraved_chassis_wordmark_model_stamp: { family: "Space Grotesk", weights: [500, 600, 700] }
  station_program_cards_clean_micro_legends: { family: "Inter", weights: [400, 500, 600] }
  mhz_frequency_scale_db_eq_readouts_sleep_timer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "居中陈列的美术馆级台式控制台，在 1440x900 桌面端完整落框（零裁切、无滚动条），雕塑感倒角收音机机身四周留足温暖工作室桌面呼吸空间，下方配一条精致的电台预设与快捷键导引条。390x844 移动端流畅堆叠扬声器、刻度盘与控制区，提供大尺寸触控友好的旋钮与按键热区。"
radius: "经典中世纪机身几何形态：带柔和环境光遮蔽投影的 20px 倒角外壳、10px 内嵌玻璃显示窗、999px 机加工圆形旋钮。"
---

# 触感模拟 Hi-Fi 收音机控制台 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖陶瓷外壳** `#EAE7DF` — 主体触感台式收音机机身与工作室台面
- **工作室亚麻桌垫** `#DDD9CE` — 环绕四周的建筑感桌面背景，承托柔和机身投影
- **哑光拉丝铝** `#CFD0CB` — 机加工旋转拨盘帽、面板嵌饰与滚花金属表圈
- **岩墨刻度底** `#1C1E21` — 内嵌玻璃频率视窗、示波器屏幕与铭刻丝印文字
- **信号工业橙** `#E84E1B` — 电源键键帽、发光 FM 调谐指针与 VU 峰值刻度线
- **暖琥珀刻度光** `#FFB649` — 模拟 VU 表背光、频率刻度照明与示波器磷光波形
- **森林电源绿** `#2A8C56` — 立体声锁定 LED 指示灯与克制的触感强调按键

## 字体排版
- **机身铭刻字标与型号印记** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **电台节目卡片与清爽微距铭文** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **MHz 频率刻度、dB 均衡读数与睡眠定时器** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：居中陈列的美术馆级台式控制台，在 1440x900 桌面端完整落框（零裁切、无滚动条），雕塑感倒角收音机机身四周留足温暖工作室桌面呼吸空间，下方配一条精致的电台预设与快捷键导引条。390x844 移动端流畅堆叠扬声器、刻度盘与控制区，提供大尺寸触控友好的旋钮与按键热区。
- 圆角：经典中世纪机身几何形态：带柔和环境光遮蔽投影的 20px 倒角外壳、10px 内嵌玻璃显示窗、999px 机加工圆形旋钮。

## 动效语言
- 拖拽或滚轮滚动大型机加工 FM 调谐飞轮时，呈现带配重惯性的阻尼转动与细密挡位刻度感。
- 由 Web Audio AnalyserNode 实时驱动的双暖琥珀左右声道模拟 VU 指针阻尼物理摆动，以及 60fps 实时 Canvas 磷光波形示波器。
- 每枚机械按键按下时具备真实物理键程下沉（2px 内陷位移 + 阴影收紧），并全面支持 prefers-reduced-motion。

## 视觉与图像风格
100% CSS/SVG/Canvas 工业设计匠艺：精密圆形穿孔声学扬声器孔阵、带平滑滑动朱红细针的玻璃背光 FM 刻度窗、双路发光模拟 VU 仪表、实时磷光示波器、圆锥渐变拉丝铝旋钮以及触感机械按键开关。

## 品牌语气
功能主义工业之美——诚实的几何秩序、精密的触感阻尼、温润模拟怀旧气质、零霓虹电竞浮夸套路。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/tactile-analog-hi-fi-radio-console · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
