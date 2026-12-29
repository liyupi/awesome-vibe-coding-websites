---
name: "蒸汽波合成器落日工作室"
name_en: "Vaporwave Synth Sunset Studio"
rounded: "none"
colors:
  deep_dusk_indigo: "#110826"
  electric_magenta: "#FF4FD8"
  neon_aqua: "#00F5D4"
  sunset_tangerine: "#FF8C42"
  twilight_violet_surface: "#1C0F3D"
  starlight_mist: "#F5EEFF"
  lavender_static: "#C4B5FD"
  solar_gold: "#FFD166"
typography:
  retro_futurist_chrome_display: { family: "Orbitron", weights: [600, 700, 800, 900] }
  console_ui_studio_narrative: { family: "Space Grotesk", weights: [400, 500, 600, 700] }
  bpm_chord_voicing_channel_telemetry: { family: "Space Mono", weights: [400, 700] }
spacing: "在 max-w-[1320px] 容器内构建锐利广播控台几何网格，配 20px–28px 机箱边框内边距、霓虹地平线细丝分隔带，以及 64px–88px 桌面端纵向节律（390px 移动端 44px）。"
radius: "利落几何街机切角与 10px–14px 合成器机架面板，搭配圆形 BPM 旋钮（9999px）与锐利 6px 发光和弦垫。"
---

# 蒸汽波合成器落日工作室 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深暮靛蓝** `#110826` — 主夜空与工作室画布底色，为高亮度霓虹线条提供深邃黄昏反差
- **电光洋红** `#FF4FD8` — 标志性延伸激光网格描边、切片落日下缘渐变与激活主按钮
- **霓虹水青** `#00F5D4` — 线框棕榈与古典雕像轮廓光、激活和弦垫、频谱柱与遥测高亮
- **落日橘橙** `#FF8C42` — 温暖水平切片落日中段色带、磁带进度条与 BPM 加速高光
- **暮紫控台面** `#1C0F3D` — 抬升合成器机箱面板、磁带机外壳与视觉语法标本卡
- **星光柔白** `#F5EEFF` — 高对比主展示标题、按键标签与正文文字（在 #110826 上达 WCAG AAA）
- **薰衣草电波灰** `#C4B5FD` — 清晰易读的次级说明、和弦音程标注与设备元数据（在 #110826 上达 WCAG AA）
- **炽金暖阳** `#FFD166` — 复古落日顶端高光与实时均衡器峰值指示

## 字体排版
- **复古未来主义铬金展示体** — Orbitron（OFL），字重 600/700/800/900。请自托管字体文件。
- **控台界面与工作室叙事体** — Space Grotesk（OFL），字重 400/500/600/700。请自托管字体文件。
- **BPM、和弦排列与频道遥测等宽体** — Space Mono（OFL），字重 400/700。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1320px] 容器内构建锐利广播控台几何网格，配 20px–28px 机箱边框内边距、霓虹地平线细丝分隔带，以及 64px–88px 桌面端纵向节律（390px 移动端 44px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的蒸汽波视觉：实时 60fps HTML5 Canvas 透视激光地平线网格配切片复古落日与暮色远山、锐利定制内联 SVG 线框矢量棕榈剪影与古典希腊罗马雕像插画、实时 Canvas 音频均衡器，以及双转轴磁带几何——零外部图片或付费位图生成。

## 形状与圆角
- 圆角规范：利落几何街机切角与 10px–14px 合成器机架面板，搭配圆形 BPM 旋钮（9999px）与锐利 6px 发光和弦垫。（规范档位：`none`）

## 动效语言
- 60fps HTML5 Canvas 透视激光地平线网格向观者平滑推进，推进速度与实时 BPM 地平线速度旋钮（60–160 BPM）严格成正比。
- 切片复古落日呈现细腻水平扫描呼吸光带，线框棕榈叶轻轻摇曳；在 prefers-reduced-motion 下优雅静止为锐利高完成度画面。
- 180ms cubic-bezier(0.22, 1, 0.36, 1) 利落霓虹按键点亮、旋钮指针顺滑扫动，以及与 Web Audio 和弦触发同步的实时频谱柱跃动。
- 所有区块在首屏绘制即完整可见（严禁 opacity: 0 或 clip-path 隐藏陷阱），全面遵循 prefers-reduced-motion。

## 品牌语气
梦幻、通电、迷离夜色且富有操作触感——清晰的合成器和弦排列、磁带广播呼号、谐振滤波遥测与霓虹海滨栈道暖意，严禁出现任何公历年份或年代字样。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/vaporwave-synth-sunset-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
