---
name: "浏览器多轨 DAW 工作站"
name_en: "Browser Multi-Track DAW Studio"
colors:
  console_graphite: "#111318"
  rack_anodized: "#191D26"
  bezel_steel: "#2A303E"
  meter_ivory: "#F1F5F9"
  transport_amber: "#F59E0B"
  signal_emerald: "#10B981"
typography:
  console_brand_mark_rack_headers: { family: "Space Grotesk", weights: [500, 600, 700] }
  track_labels_session_picker_menus: { family: "Inter", weights: [400, 500, 600] }
  bpm_bar_beat_step_clock_note_pitches_db_hz_readouts: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "满版 1440x900 音频工作站布局：54px 硬件走带与实时 FFT 顶栏、上方 38% 多轨编曲与片段矩阵（6 条色标音轨，含静音/独奏/音量与 4 小节 MIDI 迷你片段）、下方 62% 分栏操作台（左侧 68%：当前选中音轨的精密钢琴卷帘 / 鼓机网格 + 力度轨道；右侧 32%：标签页切换当前选中合成器音色机架与完整 6 通道混音台）。390x844 移动端清晰堆叠走带栏 + 音轨选择器 + 可滚动钢琴卷帘 / 混音台标签页。"
radius: "专业音频硬件规范：MIDI 音符块与电平表 2px、推子槽与走带键 4px、旋钮与 LED 指示灯 999px。"
---

# 浏览器多轨 DAW 工作站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **控台石墨** `#111318` — 主工作室外壳与钢琴卷帘背景
- **阳极机架** `#191D26` — 音轨头部、混音通道条与合成器模块
- **精钢边框** `#2A303E` — 1px 网格线、小节拍点分隔线与推子滑槽
- **仪表象牙** `#F1F5F9` — 走带读数、音轨名称与锐利界面文案
- **走带琥珀** `#F59E0B` — 播放头游标、当前激活节拍与主合成器强调色
- **信号翡翠** `#10B981` — 正常 VU 电平、激活片段与音频就绪状态

## 字体排版
- **控台品牌标志与机架标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **音轨标签、工程选择器与菜单** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **BPM、小节:拍:步进时钟、音高名、dB 与 Hz 数值读数** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：满版 1440x900 音频工作站布局：54px 硬件走带与实时 FFT 顶栏、上方 38% 多轨编曲与片段矩阵（6 条色标音轨，含静音/独奏/音量与 4 小节 MIDI 迷你片段）、下方 62% 分栏操作台（左侧 68%：当前选中音轨的精密钢琴卷帘 / 鼓机网格 + 力度轨道；右侧 32%：标签页切换当前选中合成器音色机架与完整 6 通道混音台）。390x844 移动端清晰堆叠走带栏 + 音轨选择器 + 可滚动钢琴卷帘 / 混音台标签页。
- 圆角：专业音频硬件规范：MIDI 音符块与电平表 2px、推子槽与走带键 4px、旋钮与 LED 指示灯 999px。

## 动效语言
- 采样级精度的 60fps 发光播放头，在编曲时间轴与钢琴卷帘间同步扫过。
- 随真实 Web Audio 合成信号跳动的实时 Canvas2D FFT 频谱柱与峰值保持立体声 VU 表。
- 顺滑跟手的旋钮刻度追踪与点击音符时的试听闪烁反馈。

## 视觉与图像风格
100% 程序化 Canvas2D/SVG 钢琴卷帘、MIDI 片段波形、硬件旋钮刻度盘与实时音频频谱分析仪。

## 品牌语气
实体硬件触感融合北欧音频精密美学：克制的深色对比度、温润荧光磷光点缀与明晰利落的节奏层次。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/browser-multi-track-daw-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
