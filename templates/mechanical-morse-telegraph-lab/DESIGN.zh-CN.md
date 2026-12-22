---
name: "机械摩尔斯电报实验室"
name_en: "Mechanical Morse Telegraph Lab"
colors:
  bench_walnut_slate: "#1C1A17"
  machined_brass: "#D2A652"
  archival_tape_cream: "#F4EFE2"
  telegraph_indigo_ink: "#1E3A5F"
  contact_amber_glow: "#E88B2E"
  panel_hairline: "#332E28"
typography:
  engraved_instrument_nameplate_section_headings: { family: "Playfair Display", weights: [500, 600, 700] }
  control_labels_mode_tabs_training_guide: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  decoded_ascii_readout_morse_code_symbols_hz_wpm_gauges: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "均衡的桌面工作台布局，在 1440x900 视口内整洁容纳无别扭滚动；在 390x844 移动端自适应单列触控发报机。"
radius: "6px–10px 机加工电木边框、圆形滚花旋转拨盘与利落 3px 纸带压纸滚轮。"
---

# 机械摩尔斯电报实验室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **胡桃板岩台面** `#1C1A17` — 主暗色工坊工作台与电木仪器机壳
- **机加工黄铜** `#D2A652` — 电键杠杆臂、滚花张力螺丝、旋钮指针与铭牌
- **典藏纸带米白** `#F4EFE2` — 走纸式纸带底色与高对比度键帽图例
- **电报靛蓝墨水** `#1E3A5F` — 印制在移动纸带上的鲜活点划墨迹
- **触点琥珀辉光** `#E88B2E` — 实时闭合电路指示灯 LED 与发声示波轨迹
- **面板细线灰** `#332E28` — 机加工内凹边框与校准拨盘刻度

## 字体排版
- **镌刻仪器铭牌与分区标题** — Playfair Display（OFL），字重 500/600/700。请自托管字体文件。
- **控制标签、模式标签页与训练指南** — IBM Plex Sans（OFL），字重 400/500/600。请自托管字体文件。
- **译码 ASCII 读数、摩尔斯符号、Hz 与 WPM 仪表** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：均衡的桌面工作台布局，在 1440x900 视口内整洁容纳无别扭滚动；在 390x844 移动端自适应单列触控发报机。
- 圆角：6px–10px 机加工电木边框、圆形滚花旋转拨盘与利落 3px 纸带压纸滚轮。

## 动效语言
- 弹簧阻尼黄铜电键下压行程（`12deg` 枢轴偏转 + 内凹触点下沉），与音频门控及琥珀色触点指示灯逐帧同步
- 持续平滑滚动的米白纸带，按精确点/划时长绘制墨水脉冲（在 prefers-reduced-motion 下优雅降级为静态分段纸带）

## 视觉与图像风格
100% 精密 SVG 黄铜硬件装配图与 Canvas 纸带记录仪（零外部图片或音频文件）。

## 品牌语气
钟表级精密硬件工坊——哑光电木炭黑机身、缎面拉丝黄铜高光、氧化紫铜接线柱与温润典藏米白纸带。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mechanical-morse-telegraph-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
