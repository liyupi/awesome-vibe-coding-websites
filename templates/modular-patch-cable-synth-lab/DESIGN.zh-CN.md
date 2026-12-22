---
name: "模块化跳线合成器实验室"
name_en: "Modular Patch Cable Synth Lab"
colors:
  studio_desk_charcoal: "#101215"
  anodized_faceplate_gray: "#1C2026"
  walnut_end_cheek: "#5C3A24"
  phosphor_oscilloscope_green: "#34D399"
  patch_signal_amber: "#F59E0B"
  gate_trigger_coral: "#F43F5E"
typography:
  silkscreened_module_names_vco_01_vcf_24db_seq_8_scope: { family: "Space Grotesk", weights: [500, 600, 700] }
  preset_titles_jack_helper_tooltips_quick_guide: { family: "Inter", weights: [400, 500, 600] }
  hz_frequency_cutoff_filter_readouts_bpm_clock_active_cable_count: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全宽 6 模块 Eurorack 机箱 + 紧凑预设/键盘底栏，在 1440x900 桌面端完整贴合无尴尬裁切；在 390x844 移动端整理为可横向滑动/纵向堆叠的模块排版。"
radius: "精密机加工 4px 阳极氧化模块面板、圆形滚花旋钮与内凹金属 3.5mm 六角插孔。"
---

# 模块化跳线合成器实验室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作室炭黑桌面** `#101215` — 胡桃木侧板 Eurorack 机箱外围桌面画布
- **阳极氧化灰面板** `#1C2026` — 拉丝金属模块面板与细微面板接缝
- **胡桃木侧板** `#5C3A24` — 环抱模块化机箱的温润实木侧框
- **示波器荧光绿** `#34D399` — 实时 CRT 波形轨迹、当前步进 LED 与音频输出插孔
- **跳线信号琥珀** `#F59E0B` — CV 调制跳线、主音序器播放 LED 与旋钮指针
- **门限触发珊瑚红** `#F43F5E` — Gate/Clock 跳线与谐振过载峰值指示灯

## 字体排版
- **丝印模块标识（`VCO-01`、`VCF-24dB`、`SEQ-8`、`SCOPE`）** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **预设名称、插孔悬停提示与快速指南** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **Hz 频率、滤波器截止频率读数、BPM 时钟、当前跳线数量** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：全宽 6 模块 Eurorack 机箱 + 紧凑预设/键盘底栏，在 1440x900 桌面端完整贴合无尴尬裁切；在 390x844 移动端整理为可横向滑动/纵向堆叠的模块排版。
- 圆角：精密机加工 4px 阳极氧化模块面板、圆形滚花旋钮与内凹金属 3.5mm 六角插孔。

## 动效语言
- 逼真的下垂悬链线贝塞尔跳线，插拔时轻微摆动，拖拽过程中实时跟随指针位置
- 60fps 实时荧光 CRT 示波器波形与同步闪烁的 8 步音序器 LED

## 视觉与图像风格
100% 纯硬件级 CSS/SVG 面板、发光悬链线跳线与 HTML5 Canvas CRT 示波器（零外部图片）。

## 品牌语气
阳极氧化拉丝铝工作室硬件——温润胡桃木侧板、内凹六角螺母插孔、发光琥珀/翡翠 LED、自然垂坠编织跳线，以及锐利丝印面板刻度。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/modular-patch-cable-synth-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
