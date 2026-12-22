---
name: "参数均衡器与 FFT 频谱"
name_en: "Parametric Audio EQ & FFT Spectrum"
colors:
  anodized_studio_graphite: "#0F1216"
  rack_module_charcoal: "#171C23"
  spectrum_phosphor_teal: "#2DD4BF"
  bell_curve_amber: "#F59E0B"
  peak_clip_vermilion: "#F43F5E"
  console_silk_screen: "#2A323D"
typography:
  hardware_labels_preset_names_transport_controls: { family: "Inter", weights: [400, 500, 600, 700] }
  hz_khz_db_gain_q_factor_lufs_dbfs_metering: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "单屏母带机架布局，在 1440x900 桌面端完整容纳全宽 FFT 分析仪 + 5 段通道条；在 390x844 移动端响应式堆叠控件。"
radius: "利落的 8px 机架面板、6px 背光硬件按键与 999px 圆形可拖拽 EQ 节点。"
---

# 参数均衡器与 FFT 频谱 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **阳极氧化石墨** `#0F1216` — 主母带控台硬件机身
- **机架模块炭灰** `#171C23` — EQ 分析仪边框、频段参数卡片与电平表托盘
- **频谱荧光青** `#2DD4BF` — 实时 Post-EQ FFT 频谱填充与播放激活光晕
- **钟形曲线琥珀** `#F59E0B` — 合成 EQ 传递曲线与当前选中频段高亮
- **峰值削波朱红** `#F43F5E` — Bypass 旁通警告、频段独奏徽标及 >0 dBFS 峰值指示灯
- **控台丝印灰** `#2A323D` — 1px 对数网格线与模块边框

## 字体排版
- **硬件标签、预设名称与走带控制** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **Hz / kHz、±dB 增益、Q 值、LUFS / dBFS 电平计量** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：单屏母带机架布局，在 1440x900 桌面端完整容纳全宽 FFT 分析仪 + 5 段通道条；在 390x844 移动端响应式堆叠控件。
- 圆角：利落的 8px 机架面板、6px 背光硬件按键与 999px 圆形可拖拽 EQ 节点。

## 动效语言
- 丝滑 60fps Canvas FFT 频谱分析仪 + 峰值保持轨迹 + 实时响应音频输出的立体声 L/R VU 电平柱
- 直接拖放节点实时重绘传递曲线，并通过 `setTargetAtTime` 实现零拉链噪声（zipper noise）平滑音频过渡

## 视觉与图像风格
纯粹精密的暗色控台矢量/Canvas 音频可视化（零外部图片）。

## 品牌语气
精密录音室硬件控台——深色拉丝阳极氧化石墨质感、荧光屏般锐利的频率读数、柔和发光的传递曲线，零视觉杂乱。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/parametric-audio-eq-fft-spectrum · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
