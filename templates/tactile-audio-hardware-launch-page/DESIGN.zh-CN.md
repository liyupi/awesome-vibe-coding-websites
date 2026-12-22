---
name: "触感音频硬件产品发布页"
name_en: "Tactile Audio Hardware Launch Page"
colors:
  matte_anodized_aluminum: "#ECEBE7"
  milled_light_surface: "#F6F5F2"
  anodized_charcoal: "#18191C"
  signal_orange: "#FF4F00"
  led_backlit_mint: "#10E58B"
  machined_graphite: "#4E5056"
  precision_hairline: "#D4D2CC"
typography:
  model_headlines_section_titles_and_hardware_silkscreen: { family: "Space Grotesk", weights: [500, 600, 700] }
  editorial_product_narrative_and_accessory_descriptions: { family: "Inter", weights: [400, 500, 600] }
  frequency_hz_db_readouts_lcd_telemetry_batch_numbers_and_serial_labels: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "在 max-w-[1200px] 容器内保持利落的瑞士网格工业型录节奏：顶部 56px 精加工导航栏（品牌标识、声学规格、声音引擎、模块化配件、常显音频开启/静音切换、预购 CTA），首屏以可弹奏硬件机身占据中右/视觉主舞台，随后接紧密的精密细线分隔区块，以及桌面与移动端均适配的吸底预购配置栏。"
radius: "CNC 精加工倒角体系：可弹奏硬件机身外壳 18px，模块化配件卡片与 LCD 边框 10px，触感琴键与拨动开关 6px，旋转编码器与 LED 指示灯 999px。"
---

# 触感音频硬件产品发布页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **哑光阳极氧化铝** `#ECEBE7` — 页面主工作室底面与浅色机身表面
- **精铣浅灰表面** `#F6F5F2` — 抬升式规格面板与模块化配件卡片
- **阳极氧化炭黑** `#18191C` — 主标题字体、深色 LCD 边框、精加工旋钮帽与深色配色机身
- **信号橙** `#FF4F00` — 录音/触发键、旋钮激活指示标、预购主按钮与声学高亮
- **LED 背光薄荷绿** `#10E58B` — 单色 LCD 实时波形轨迹、电源/同步指示灯与音频开启状态
- **精加工石墨灰** `#4E5056` — 辅助工程参数说明与微缩丝印标注
- **精密细线** `#D4D2CC` — 1px 工业网格分隔线、旋钮刻度线与规格矩阵边框

## 字体排版
- **型号大标题、区块标题与机身丝印标注** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **产品编辑叙事与配件描述文案** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **频率 Hz/dB 读数、LCD 遥测信息、批次编号与序列标签** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：在 max-w-[1200px] 容器内保持利落的瑞士网格工业型录节奏：顶部 56px 精加工导航栏（品牌标识、声学规格、声音引擎、模块化配件、常显音频开启/静音切换、预购 CTA），首屏以可弹奏硬件机身占据中右/视觉主舞台，随后接紧密的精密细线分隔区块，以及桌面与移动端均适配的吸底预购配置栏。
- 圆角：CNC 精加工倒角体系：可弹奏硬件机身外壳 18px，模块化配件卡片与 LCD 边框 10px，触感琴键与拨动开关 6px，旋转编码器与 LED 指示灯 999px。

## 动效语言
- 连续指针拖拽旋转编码器物理手感，内置 24 档清脆角度刻度、弹力打击垫按压下沉（translateY 2px + 内阴影）、自锁开关回弹与 60fps LCD 示波器实时波形轨迹。
- 切换「原色铝材 / 哑光石墨 / 外景信号橙」配色时机身表面平滑过渡（在 prefers-reduced-motion 下提供干净的静态回退）。

## 视觉与图像风格
100% 精密代码绘制的工业硬件工艺：带细腻拉丝纹理的 CNC 铝合金机身、穿孔扬声器格栅 SVG 点阵、带清晰放射状刻度线的倒角旋转编码器、内凹式单色 OLED/LCD Canvas 显示屏，以及展示 MEMS 麦克风、DSP 主板与整块铣削外壳的爆炸图工程原理 SVG。

## 品牌语气
瑞士—德国工业精密感、细腻触感工艺、克制笃定的硬件自信。

---
灵感来源：Tactile Audio Hardware Launch Page — https://bencho.dev/
— VibeFather 原创提示词 · https://vibefather.ai/t/tactile-audio-hardware-launch-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
