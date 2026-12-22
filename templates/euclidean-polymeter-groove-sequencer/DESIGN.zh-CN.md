---
name: "欧几里得复节拍律动音序器"
name_en: "Euclidean Polymeter Groove Sequencer"
colors:
  brushed_anodized_silver: "#E6E7E9"
  matte_graphite_faceplate: "#1C1F24"
  braun_signal_orange: "#F25C2A"
  oscilloscope_cyan: "#2DD4BF"
  encoder_warm_amber: "#F5B731"
  silkscreen_chalk: "#D8DCE2"
typography:
  hardware_chassis_wordmark_panel_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  preset_names_voice_labels_tooltips: { family: "Inter", weights: [400, 500, 600, 700] }
  bpm_n_k_r_ratios_swing_filter_hz_readouts: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "均衡的桌面端硬件录音室工作台，在 1440x900 视口中完整构图且零溢出；390x844 移动端切换为响应式的纵向硬件控台堆叠布局。"
radius: "精密铣削 10px 铝制外框圆角、6px 内凹显示屏圆角，以及正圆形滚花旋钮编码器。"
---

# 欧几里得复节拍律动音序器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **拉丝阳极氧化银** `#E6E7E9` — 外围录音室桌面与精密铣削铝制机身外壳
- **哑光石墨面板** `#1C1F24` — 内凹硬件乐器面板、示波器边框与步进矩阵底板
- **博朗信号橙** `#F25C2A` — 播放/走带按键帽、底鼓音轨圆环、旋钮激活指示与峰值 LED
- **示波器青** `#2DD4BF` — 实时 Canvas 音频波形、贝斯合成音轨圆环与同步锁定指示灯
- **编码器暖琥珀** `#F5B731` — 军鼓/打击乐高亮弧线、摇摆度读数与静音/独奏 LED
- **丝印粉笔灰** `#D8DCE2` — 清晰镌刻的硬件面板文字与等宽步进计数器

## 字体排版
- **硬件机身字标与面板标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **预设名称、音色标签与提示文本** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **BPM、N/K/R 比例、摇摆百分比与滤波器 Hz 读数** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：均衡的桌面端硬件录音室工作台，在 1440x900 视口中完整构图且零溢出；390x844 移动端切换为响应式的纵向硬件控台堆叠布局。
- 圆角：精密铣削 10px 铝制外框圆角、6px 内凹显示屏圆角，以及正圆形滚花旋钮编码器。

## 动效语言
- 60fps 顺滑 Canvas 实时 AnalyserNode 立体声波形，搭配随各轨步长独立旋转的 SVG 欧几里得节拍指针
- 与音频触发精准同步的多边形顶点脉冲闪光与 LED 步进打击垫点亮效果

## 视觉与图像风格
交互式多环 SVG 欧几里得几何多边形可视化器、拟物滚花 SVG 旋转旋钮、LED 步进条指示灯以及实时 Canvas 示波器。

## 品牌语气
北欧工业硬件触感——哑光阳极氧化金属机身、滚花旋转编码器、发光 LED 环状电平表，以及严谨精密的录音室声学气质。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/euclidean-polymeter-groove-sequencer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
