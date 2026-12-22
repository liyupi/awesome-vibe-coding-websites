---
name: "空间音频合成器接线实验室"
name_en: "Spatial Audio Synth Patch Bay Lab"
colors:
  rack_abyss: "#0A0C0F"
  brushed_anodized: "#14171D"
  recessed_module: "#1B2028"
  phosphor_amber: "#FFB020"
  signal_cyan: "#22D3EE"
  patch_crimson: "#F43F5E"
  patch_emerald: "#10B981"
  silkscreen_chalk: "#E5E7EB"
typography:
  module_faceplate_headers_unit_mark: { family: "Space Grotesk", weights: [500, 600, 700] }
  preset_descriptions_helper_badges: { family: "Inter", weights: [400, 500, 600] }
  hz_frequency_readouts_db_values_jack_labels: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 桌面端采用纯正双排 84HP Eurorack 模块化布局（max-w-[1320px]），四角点缀内六角机架螺丝；390x844 移动端转为清爽的纵向堆叠机架模块，配触控友好的旋钮与琴键。"
radius: "精密机加工质感：外框机架导轨 12px、独立子模块面板 6px、圆形铝制旋钮、4px 荧光 CRT 示波器边框。"
---

# 空间音频合成器接线实验室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **机架深渊黑** `#0A0C0F` — 承托阳极氧化铝机箱的录音棚桌面暗背景
- **拉丝阳极铝** `#14171D` — 主 Eurorack 模块面板底色
- **内嵌模块灰** `#1B2028` — 子模块舱位、CRT 示波器外壳与旋钮刻度环
- **荧光琥珀** `#FFB020` — 主发光 CRT 波形轨迹、激活旋钮指针与延音保持指示灯
- **信号青** `#22D3EE` — LFO 脉冲指示灯、XY 立体声空间准星与青色跳线
- **跳线绯红** `#F43F5E` — 滤波调制跳线、音频激活电源灯与共鸣峰值指示器
- **跳线祖母绿** `#10B981` — 振荡器 FM 跳线与立体声宽度指示环
- **丝印粉笔白** `#E5E7EB` — 高对比度丝印面板图例与实时数值读数

## 字体排版
- **模块面板标题与机型标识** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **预设说明与辅助徽章** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **Hz 频率读数、dB 数值与插孔丝印标签** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端采用纯正双排 84HP Eurorack 模块化布局（max-w-[1320px]），四角点缀内六角机架螺丝；390x844 移动端转为清爽的纵向堆叠机架模块，配触控友好的旋钮与琴键。
- 圆角：精密机加工质感：外框机架导轨 12px、独立子模块面板 6px、圆形铝制旋钮、4px 荧光 CRT 示波器边框。

## 动效语言
- 真实 60fps HTML Canvas 荧光琥珀色示波器波形轨迹（静音状态或遵循 prefers-reduced-motion 时渲染清晰的静态谐波预览波形）
- 流畅自然下垂的 SVG 悬链线贝塞尔曲线连接激活的输出 -> 输入跳线插孔，悬停时呈现柔和发光高亮
- 响应灵敏的指针拖拽旋钮（支持上下拖拽或鼠标滚轮调节），同步显示等宽 Hz / 百分比实时读数

## 视觉与图像风格
100% 触感 CSS/SVG 工业硬件面板，配备内六角机架螺丝、滚花黄铜帽圆形旋钮、发光荧光 CRT 示波器画布、圆形 XY 立体声雷达屏以及多色下垂 SVG 跳线。

## 品牌语气
录音棚硬件级精密感——细腻的阳极氧化铝触感、微光闪烁的琥珀色 CRT 波形轨迹、清晰丝印面板标识以及原汁原味的 Web Audio 即时响应。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/spatial-audio-synth-patch-bay-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
