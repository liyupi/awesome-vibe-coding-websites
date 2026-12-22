---
name: "FM 合成器李萨如示波实验室"
name_en: "FM Synthesizer Lissajous Scope Lab"
colors:
  brushed_charcoal_chassis: "#0D1014"
  module_bezel_slate: "#161B22"
  crt_phosphor_emerald: "#34D399"
  modulator_amber: "#F59E0B"
  carrier_cyan: "#38BDF8"
  panel_hairline: "#27303C"
typography:
  engraved_hardware_labels_patch_names_octave_controls: { family: "Inter", weights: [400, 500, 600, 700] }
  c_m_ratios_1_3_50_index_4_2_attack_decay_ms_hz_readouts: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "紧凑的单视口桌面硬件合成器布局，在 1440x900 下将双 CRT 示波器 + 算子旋钮 + 2 八度琴键整齐收束于一屏；在 390x844 移动端转为清爽的可滚动硬件模块堆叠。"
radius: "利落的 8px CRT 荧屏边框与 4px 触感式仪器开关。"
---

# FM 合成器李萨如示波实验室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **拉丝炭黑机箱** `#0D1014` — 深色硬件合成器主机身底色
- **模块边框板岩灰** `#161B22` — 算子控制面板、音色库与琴键外壳
- **CRT 荧光祖母绿** `#34D399` — 主发光李萨如与波形 CRT 轨迹及琶音激活指示灯
- **调制算子琥珀** `#F59E0B` — 算子 2（调制波）频率比 / 调制深度控件与 ADSR 曲线
- **载波算子天青** `#38BDF8` — 算子 1（载波）包络、波形选择器与按下状态的琴键
- **面板刻线灰** `#27303C` — 清晰的 1px 硬件面板刻蚀分隔线

## 字体排版
- **面板刻蚀标签、音色名与八度控制** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **C:M 频率比 `1 : 3.50`、调制指数 `4.2`、起音 / 衰减毫秒数与 Hz 读数** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：紧凑的单视口桌面硬件合成器布局，在 1440x900 下将双 CRT 示波器 + 算子旋钮 + 2 八度琴键整齐收束于一屏；在 390x844 移动端转为清爽的可滚动硬件模块堆叠。
- 圆角：利落的 8px CRT 荧屏边框与 4px 触感式仪器开关。

## 动效语言
- 丝滑的 60fps 荧光余晖时域波形示波器 + X-Y 李萨如 CRT 轨迹，实时响应每一个音符与调制扫频
- 交互式实时 SVG ADSR 包络曲线，随 Attack、Decay、Sustain、Release 滑块拖动动态重绘

## 视觉与图像风格
纯粹的精密暗色硬件 CRT Canvas 示波器与实时 SVG ADSR 算子包络图。

## 品牌语气
上世纪中叶日系精密测试仪器风合成器——深色拉丝钢质面板、温润 CRT 荧光辉光、清脆利落的硬件控件，毫无玩具杂乱感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/fm-synthesizer-lissajous-scope-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
