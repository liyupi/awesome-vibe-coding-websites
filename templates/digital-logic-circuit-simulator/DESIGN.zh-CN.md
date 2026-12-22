---
name: "数字逻辑电路模拟器"
name_en: "Digital Logic Circuit Simulator"
colors:
  lab_slate_obsidian: "#0B0F14"
  instrument_chassis: "#131922"
  phosphor_emerald: "#10B981"
  clock_amber: "#F59E0B"
  crisp_lab_white: "#F1F5F9"
  low_signal_slate: "#334155"
typography:
  brand_wordmark_circuit_preset_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  component_library_categories_explanatory_notes: { family: "Inter", weights: [400, 500, 600] }
  pin_labels_truth_tables_hex_readouts_hz_clock_netlist_stats: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 精密硬件工作台：顶部 52px 仿真控制栏（品牌标识、6 套电路预设下拉选单、运行/暂停 + 单步时钟 + Hz 频率滑块、撤销/重做、导出 SVG/PNG/JSON）、左侧 220px 元器件库面板、中央原理图画布占主栏上方约 66% 且正下方停靠 170px 多通道逻辑分析仪示波器、右侧 285px 检查器与自动真值表面板。移动端（390x844）顶部展示交互式原理图视口（44vh）及快捷运行/单步/开关控件，下方以选项卡切换元器件 / 时序示波器 / 真值表面板。"
radius: "实验室硬件利落规范：IC 模块与输入 4px、工具栏按键 6px、波形机箱 8px。"
---

# 数字逻辑电路模拟器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **实验黑曜板岩** `#0B0F14` — 主点阵原理图画布与示波器背景
- **仪器深灰机箱** `#131922` — 元器件库侧栏、顶栏与真值表检查器
- **荧光祖母绿** `#10B981` — 激活高电平 HIGH (1) 信号线、点亮 LED 与实时波形曲线
- **时钟琥珀金** `#F59E0B` — 主时钟脉冲、七段数码管点亮段与探针标签
- **实验室纯白** `#F1F5F9` — 逻辑门轮廓、引脚标签与等宽真值表表头
- **低电平板岩灰** `#334155` — 低电平 LOW (0) 导线、细腻点阵刻度与细线分隔

## 字体排版
- **品牌标识与电路预设标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **元器件库分类与说明注释** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **引脚标签、真值表、十六进制读数、Hz 时钟与网表统计** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 精密硬件工作台：顶部 52px 仿真控制栏（品牌标识、6 套电路预设下拉选单、运行/暂停 + 单步时钟 + Hz 频率滑块、撤销/重做、导出 SVG/PNG/JSON）、左侧 220px 元器件库面板、中央原理图画布占主栏上方约 66% 且正下方停靠 170px 多通道逻辑分析仪示波器、右侧 285px 检查器与自动真值表面板。移动端（390x844）顶部展示交互式原理图视口（44vh）及快捷运行/单步/开关控件，下方以选项卡切换元器件 / 时序示波器 / 真值表面板。
- 圆角：实验室硬件利落规范：IC 模块与输入 4px、工具栏按键 6px、波形机箱 8px。

## 动效语言
- 每次时钟边沿或开关拨动时，沿正交走线实时呈现发光信号传播。
- 多通道逻辑分析仪 Canvas 内持续平滑滚动的数字方波轨迹。
- 连线过程中光标悬停至输入/输出引脚端子时呈现锐利吸附定位环。

## 视觉与图像风格
100% 矢量 ANSI/IEEE 逻辑门、发光七段十六进制数码管、实时导线轨迹与 Canvas2D 示波器时序图。

## 品牌语气
实验室示波器级精密感、扎实硬件工程工艺与清透暗黑实验台视觉层次。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/digital-logic-circuit-simulator · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
