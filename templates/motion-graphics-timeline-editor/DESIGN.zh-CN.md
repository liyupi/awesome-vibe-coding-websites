---
name: "动态图形时间轴编辑器"
name_en: "Motion Graphics Timeline Editor"
colors:
  suite_obsidian: "#0C0E12"
  control_graphite: "#151820"
  crisp_signal_white: "#F4F6FA"
  playhead_coral: "#F45B49"
  clip_cobalt: "#3B82F6"
  mint_transport: "#10B981"
typography:
  studio_wordmark_composition_headlines: { family: "Space Grotesk", weights: [500, 600, 700] }
  inspector_fields_track_names_template_cards: { family: "Inter", weights: [400, 500, 600] }
  smpte_timecodes_00_02_06_duration_ms_x_y_scale_easing_curve_values: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "1440x900 专业非线性编辑工作台布局：顶部 50px 指令栏、中部左右分栏（左侧 68% 舞台预览区配锐利安全框参考线与画幅胶囊，右侧 32% 图层属性与缓动曲线检查器）、底部停靠 240px 通栏多轨关键帧时间轴（带播控条与可刷帧时间码标尺）。移动端（390x844）顶部展示利落 16:9/9:16 预览舞台与播放/进度条，下方采用清晰标签页切换时间轴轨道 / 图层编辑 / 模板与导出。"
radius: "专业创作套件几何规范：时间轴片段条与数值输入框 4px、播控按键 6px、画框视口 10px。"
---

# 动态图形时间轴编辑器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **剪辑室曜石** `#0C0E12` — 主影院视口外围与时间轴轨道槽底色
- **控台石墨** `#151820` — 顶部栏、图层检查器与时间轴表头外框
- **信号纯白** `#F4F6FA` — 主界面标签、时间码数字与激活图标
- **播放头珊瑚** `#F45B49` — 纵向时间轴播放头、激活关键帧菱形与录制指示灯
- **片段钴蓝** `#3B82F6` — 选中时间轴片段高亮与缓动曲线路径
- **播控薄荷** `#10B981` — 播放/渲染成功提示与实时 FPS 状态圆点

## 字体排版
- **工作室字标与合成标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **检查器字段、轨道名称与模板卡片** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **SMPTE 时间码（00:02:06）、时长 ms、X/Y/缩放与缓动曲线参数** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 专业非线性编辑工作台布局：顶部 50px 指令栏、中部左右分栏（左侧 68% 舞台预览区配锐利安全框参考线与画幅胶囊，右侧 32% 图层属性与缓动曲线检查器）、底部停靠 240px 通栏多轨关键帧时间轴（带播控条与可刷帧时间码标尺）。移动端（390x844）顶部展示利落 16:9/9:16 预览舞台与播放/进度条，下方采用清晰标签页切换时间轴轨道 / 图层编辑 / 模板与导出。
- 圆角：专业创作套件几何规范：时间轴片段条与数值输入框 4px、播控按键 6px、画框视口 10px。

## 动效语言
- 丝滑 60fps Canvas2D 多层动态图形播放，融合真实弹簧物理与动态遮罩揭示效果。
- 沿时间码标尺拖动珊瑚红播放头时，5 条时间轴轨道实现即时逐帧联动刷帧。
- 交互式 SVG 缓动曲线可视化器，实时预览 Spring / Ease-Out Expo / Ease-In-Out / Linear 时间节奏。

## 视觉与图像风格
100% 实时程序化 Canvas2D 动态图形合成、动态 UI 指标卡片、网格背景与关键帧时间轴界面。

## 品牌语气
电影调色间般的克制秩序、精准播放头触感、醒目利落的动态字体清晰度。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/motion-graphics-timeline-editor · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
