---
name: "Vibe 动效转场套件"
name_en: "Vibe Motion Transitions Kit"
colors:
  nle_obsidian: "#090A0E"
  chassis_slate: "#12141C"
  rail_graphite: "#1E2230"
  studio_snow: "#F4F5F8"
  playhead_amber: "#F59E0B"
  keyframe_cyan: "#38BDF8"
typography:
  animated_kinetic_titles_studio_brand: { family: "Space Grotesk", weights: [600, 700] }
  catalog_tabs_inspector_labels_buttons: { family: "Inter", weights: [400, 500, 600] }
  timecode_00_02_40_60_fps_easing_math_code_export: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "1440x900 专业非编（NLE）三栏工作台：48px 顶部工具栏、270px 左侧预设目录栏、宽阔的中央影院舞台 + 104px 底部时间轴擦洗条、320px 右侧参数检视与代码导出面板。移动端 390x844 将实时舞台与时间轴置顶，下方采用标签页抽屉承载预设列表与代码面板。"
radius: "利落的广电几何圆角：10px 影院视口、8px 预设卡片、6px 工具栏控件。"
---

# Vibe 动效转场套件 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **非编黑曜石** `#090A0E` — 工作台主背景与影院舞台周边底色
- **机身深岩灰** `#12141C` — 左侧预设目录栏、时间轴底座与参数检视面板表面
- **轨道石墨灰** `#1E2230` — 面板边框、激活轨道底槽与细腻分隔线
- **演播室雪白** `#F4F5F8` — 主界面文字与画布主标题墨色
- **播放头琥珀黄** `#F59E0B` — 时间轴播放头指针、激活状态徽章与导出 WebM 主按钮
- **关键帧天青** `#38BDF8` — 缓动曲线、实时遥测读数与节拍标记

## 字体排版
- **动态大字标题与工作室品牌标识** — Space Grotesk（OFL），字重 600/700。请自托管字体文件。
- **预设目录标签页、检视器标签与按钮** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **时间码（00:02.40 / 60 FPS）、缓动数学参数与导出代码** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 专业非编（NLE）三栏工作台：48px 顶部工具栏、270px 左侧预设目录栏、宽阔的中央影院舞台 + 104px 底部时间轴擦洗条、320px 右侧参数检视与代码导出面板。移动端 390x844 将实时舞台与时间轴置顶，下方采用标签页抽屉承载预设列表与代码面板。
- 圆角：利落的广电几何圆角：10px 影院视口、8px 预设卡片、6px 工具栏控件。

## 动效语言
- 全部 24 款预设均由纯时间确定性 Canvas2D 引擎驱动，稳定保持 60fps 丝滑动画。
- 零延迟双向拖拽时间轴（前进与回溯），每一帧即时重绘且画面 100% 一致。
- 无缝 3 片段序列拼接器，实时连播「片头标题 -> 转场 -> 数据卡片」。

## 视觉与图像风格
100% 程序化 Canvas2D 几何绘制、动态字体排版、模拟着色器与胶片颗粒效果，以及锐利矢量界面。

## 品牌语气
专业广电级非编（NLE）精密质感：锐利深色界面、琥珀色播放头、丝滑 60fps 画布清晰度与即开即用的高效工具感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/vibe-motion-transitions-kit · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
