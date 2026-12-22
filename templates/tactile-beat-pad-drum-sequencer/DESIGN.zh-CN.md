---
name: "触感打击垫鼓机音序器"
name_en: "Tactile Beat Pad Drum Sequencer"
colors:
  chassis_warm: "#E8E5DF"
  deck_recess: "#D8D4CC"
  obsidian_display: "#141619"
  keycap_graphite: "#2A2D32"
  signal_orange: "#F05A28"
  amber_glow: "#F59E0B"
  phosphor_mint: "#34D399"
typography:
  chassis_wordmark_section_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  silkscreen_badges_bpm_step_numbers_oled_hud: { family: "JetBrains Mono", weights: [400, 500, 700] }
spacing: "紧凑的桌面硬件机身在 1440x900 视口中完整铺满、零多余滚动，具备精密铣削斜角阴影、16 步间按 4 拍分组留白，并在 390px 移动端提供整洁的响应式滚动/堆叠布局。"
radius: "16px 铣削金属外框、8px 内嵌 OLED 屏幕、6px 触感斜边橡胶打击垫、圆形旋转电位器。"
---

# 触感打击垫鼓机音序器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖灰机身铝** `#E8E5DF` — 精密铣削哑光暖灰铝合金外壳
- **凹槽面板灰** `#D8D4CC` — 下沉式音序器面板与控制槽
- **黑曜 OLED 屏** `#141619` — OLED 示波器与 BPM 遥测显示屏
- **石墨键帽灰** `#2A2D32` — 未激活触感橡胶步进打击垫
- **信号橙** `#F05A28` — 激活节拍打击垫、播放触发键与播放头 LED
- **琥珀微光** `#F59E0B` — 重音拍、和弦步进与峰值电平指示
- **荧光薄荷绿** `#34D399` — 实时 OLED 波形示波器轨迹

## 字体排版
- **机身字标与分区标签** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **丝印铭牌、BPM、步进编号与 OLED 抬头显示** — JetBrains Mono（OFL），字重 400/500/700。请自托管字体文件。

## 间距与圆角
- 间距：紧凑的桌面硬件机身在 1440x900 视口中完整铺满、零多余滚动，具备精密铣削斜角阴影、16 步间按 4 拍分组留白，并在 390px 移动端提供整洁的响应式滚动/堆叠布局。
- 圆角：16px 铣削金属外框、8px 内嵌 OLED 屏幕、6px 触感斜边橡胶打击垫、圆形旋转电位器。

## 动效语言
- 每个打击垫与走带按键均具备物理向下按压行程（translateY 2px + 内阴影压缩）
- OLED Canvas 上流畅 60fps 的 Web Audio AnalyserNode 示波器波形与 RMS 电平表
- 基于 Web Audio AudioContext.currentTime 精确前瞻调度的步进播放头 LED 扫描光效

## 视觉与图像风格
纯粹以 CSS 机加工渐变、内凹斜角阴影、SVG 旋钮刻度指示器、穿孔扬声器格栅纹理与实时 HTML5 Canvas OLED 示波器呈现工业硬件质感。零外部照片或音频文件。

## 品牌语气
精密工业音频硬件——简洁的丝印技术标签、锐利的等宽数字读数，以及零冗余营销文案。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/tactile-beat-pad-drum-sequencer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
