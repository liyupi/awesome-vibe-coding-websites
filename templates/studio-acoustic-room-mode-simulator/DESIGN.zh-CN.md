---
name: "录音室声学房间模态模拟器"
name_en: "Studio Acoustic Room Mode Simulator"
colors:
  matte_anodized_charcoal: "#13161A"
  instrument_bezel_slate: "#1C2128"
  acoustic_birch_cream: "#F0EAE0"
  modal_signal_vermilion: "#EF5338"
  pressure_trough_cyan: "#22D3EE"
  decibel_phosphor_green: "#34D399"
typography:
  instrument_chassis_title_panel_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  room_presets_treatment_toggles_acoustic_guidance: { family: "Inter", weights: [400, 500, 600, 700] }
  hz_frequency_p_q_r_indices_rt60_sec_m_ft_db_spl: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "均衡的桌面端声学实验台，在 1440x900 视口中完整构图且零滚动裁切；390x844 移动端切换为清晰的纵向堆叠机架。"
radius: "精密铣削 8px 硬件机槽与 4px 工程拨动开关。"
---

# 录音室声学房间模态模拟器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **哑光阳极氧化炭灰** `#13161A` — 测量机架主背景底色
- **仪器边框板岩灰** `#1C2128` — 内凹声学分析仪槽位、模态表格与控制面板
- **声学白桦奶白** `#F0EAE0` — 清晰的面板刻字、尺寸读数与模态指数标识
- **模态信号朱红** `#EF5338` — 轴向主模态尖峰与驻波正相高压波腹
- **声压波谷青** `#22D3EE` — 反相声压波腹、声压零线与切向模态标记
- **分贝荧光绿** `#34D399` — 理想 Bolt 区域比例徽标、38% 黄金听音位标记与声学处理目标 RT60

## 字体排版
- **仪器机身标题与面板标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **房间预设、声学处理开关与指导说明** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **Hz 频率、(p,q,r) 模态指数、RT60 秒数、米/英尺与 dB SPL 读数** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：均衡的桌面端声学实验台，在 1440x900 视口中完整构图且零滚动裁切；390x844 移动端切换为清晰的纵向堆叠机架。
- 圆角：精密铣削 8px 硬件机槽与 4px 工程拨动开关。

## 动效语言
- 拖动房间尺寸滑块时，二维驻波声压热力图与 30–300 Hz 模态梳状频谱即时同步重绘
- Web Audio 正弦纯音输出激活期间，试听纯音开关外圈呈现柔和脉冲指示环

## 视觉与图像风格
交互式二维俯视 SVG/Canvas 驻波声压热力图（叠加听音位与低频陷阱图示），以及 30–300 Hz 模态梳状频谱 SVG 图。

## 品牌语气
北欧录音室测量仪器美学——利落的阳极氧化炭灰金属面板、温润白桦木声学条纹意象、锐利精准的科学频谱图，以及纯粹诚实的声学物理。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/studio-acoustic-room-mode-simulator · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
