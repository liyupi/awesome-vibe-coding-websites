---
name: "音乐音频可视化"
name_en: "Music Audio Visualizer"
colors:
  midnight_stage: "#0B0820"
  electric_magenta: "#FF2E88"
  laser_cyan: "#29E3FF"
  frost_glass: "#161233"
  pure_chalk: "#F8FAFC"
typography:
  brand_wordmark_scene_titles: { family: "Space Grotesk", weights: [600, 700] }
  controls_shortcut_descriptions: { family: "Inter", weights: [400, 500, 600] }
  bpm_frequency_gains_key_caps: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "全出血 100dvh Three.js 舞台，配紧凑半透明顶部遥测/工具栏、播放前居中偏下的播放胶囊、可折叠频段混音器卡片与利落的 5 场景底部悬浮坞，在 1440×900 与 390×844 下零溢出完美贴合。"
radius: "14px 磨砂午夜 HUD 卡片；全圆角胶囊场景切换器与播放行动按钮。"
---

# 音乐音频可视化 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **午夜舞台** `#0B0820` — 深邃紫黑午夜 3D 舞台背景
- **电光洋红** `#FF2E88` — 主霓虹光环、低音爆闪与播放主按钮
- **激光青蓝** `#29E3FF` — 次级线框、中高频辉光与激活状态指示
- **霜雾玻璃** `#161233` — 半透明舞台 HUD 胶囊与混音器抽屉
- **纯净粉白** `#F8FAFC` — 锐利的高对比度文字排版与快捷键徽章

## 字体排版
- **品牌字标与场景标题** — Space Grotesk（OFL），字重 600/700。请自托管字体文件。
- **控件标签与快捷键说明** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **BPM、频段增益与键帽标识** — JetBrains Mono（OFL），字重 500/600。请自托管字体文件。

## 间距与圆角
- 间距：全出血 100dvh Three.js 舞台，配紧凑半透明顶部遥测/工具栏、播放前居中偏下的播放胶囊、可折叠频段混音器卡片与利落的 5 场景底部悬浮坞，在 1440×900 与 390×844 下零溢出完美贴合。
- 圆角：14px 磨砂午夜 HUD 卡片；全圆角胶囊场景切换器与播放行动按钮。

## 动效语言
- 在音频播放前，首帧即同步渲染绚丽发光的霓虹隧道。
- 由实时低/中/高频 FFT 频段驱动的 60fps 几何形变、隧道推进、星系径向扩张与液态铬表面置换。
- 开启「重拍自动切换」后，在节奏能量降落节点自动切换视觉场景。
- 尊重 `prefers-reduced-motion` 设置，柔化镜头晃动与脉冲幅度，同时保持音频电平表与场景切换完整可用。

## 视觉与图像风格
100% 程序化生成的 Three.js 霓虹 3D 几何体、发光粒子与金属着色器——零外部媒体文件。

## 品牌语气
电光午夜舞台视觉精密感——极简半透明 HUD 控件，让霓虹 3D 几何空间主宰整个视口。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/music-audio-visualizer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
