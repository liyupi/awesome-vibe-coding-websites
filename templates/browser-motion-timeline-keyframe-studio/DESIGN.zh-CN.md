---
name: "浏览器关键帧动效时间轴工作室"
name_en: "Browser Motion Timeline Keyframe Studio"
rounded: "none"
colors:
  obsidian_void: "#06070B"
  frosted_night_glass: "#0E111A"
  electric_cyan_beam: "#22D3EE"
  hyper_violet_plasma: "#8B5CF6"
  keyframe_amber_gold: "#F59E0B"
  signal_emerald: "#10B981"
  starlight_ink: "#F1F5F9"
  cool_slate_muted: "#94A3B8"
  glass_specular_border: "#1E2436"
typography:
  studio_wordmark_preset_titles_and_kinetic_canvas_typography: { family: "Space Grotesk", weights: [400, 500, 600, 700] }
  compact_ide_panel_controls_layer_names_and_inspector_labels: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  smpte_timecode_frame_counter_cubic_bezier_coordinates_and_keyframe_numbers: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "桌面端采用零浪费全视口精密工作站布局（56px 顶栏、260px 左侧图层栏、带 20px 暗色衬框的弹性居中画布视口、324px 右侧属性检查器与贝塞尔曲线面板、256px 底部多轨时间轴台，外加 28px 底部状态条）。在 390px 移动端无缝切换为纵向触控工作区，保持 12px 外边距、零横向溢出与 >=44px 触控热区。"
radius: "建筑感暗色玻璃几何体系：外层工作区卡片与导出弹窗 12px 圆角、嵌套检查器模块与贝塞尔视口 8px 圆角、工具栏按钮与预设胶囊 6px 圆角、时间轴关键帧采用旋转 45deg 的 10px×10px 锐利菱形。"
---

# 浏览器关键帧动效时间轴工作室 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **曜石虚空黑** `#06070B` — 主全视口工作室外壳底色与画布舞台外框背景
- **暗夜磨砂玻璃** `#0E111A` — 半透明 IDE 停靠面板、图层栈、属性检查器卡片与时间轴台面
- **电光光学青** `#22D3EE` — 主未来感强调色、选中高亮边框、变换操控器、播放头指针与曲线高亮
- **等离子超紫** `#8B5CF6` — 辅助发光强调色、激活关键帧跨度条渐变、贝塞尔切线控制柄与主导出按钮光晕
- **关键帧琥珀金** `#F59E0B` — 选中态菱形关键帧、激活曲线 P2 控制柄与高可视度指标/警示高亮
- **信号翡翠绿** `#10B981` — 实时 60fps 引擎锁定指示灯、自动打关键帧激活胶囊与导出完成提示
- **星光柔白** `#F1F5F9` — 高对比主界面标签、画布动力学标题与数值读数
- **冷静岩板灰** `#94A3B8` — 次级标签、时间轴标尺刻度数字与未激活图标描边（深色玻璃 WCAG AA 对比度）
- **玻璃高光边框** `#1E2436` — 利落 1px 结构停靠分割线、时间轴轨道线与面板边缘细线

## 字体排版
- **工作室品牌标、预设标题与画布动力学标题** — Space Grotesk（OFL），字重 400/500/600/700。请自托管字体文件。
- **紧凑型 IDE 面板控件、图层名称与检查器标签** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **SMPTE 时间码、帧数计数器、三次贝塞尔坐标与关键帧数值** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：桌面端采用零浪费全视口精密工作站布局（56px 顶栏、260px 左侧图层栏、带 20px 暗色衬框的弹性居中画布视口、324px 右侧属性检查器与贝塞尔曲线面板、256px 底部多轨时间轴台，外加 28px 底部状态条）。在 390px 移动端无缝切换为纵向触控工作区，保持 12px 外边距、零横向溢出与 >=44px 触控热区。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码程序化绘制的高 DPI HTML5 Canvas 动态图形与精密矢量 SVG 工作室界面：发光几何徽章、径向等离子光晕球、磨砂玻璃 SaaS UI 卡片、动态数据计数器、动力学拆分排版、画布矢量变换操控器以及交互式 SVG 三次贝塞尔缓动曲线。零外部图片、零图库素材、零虚假手机或电脑硬件边框。

## 形状与圆角
- 圆角规范：建筑感暗色玻璃几何体系：外层工作区卡片与导出弹窗 12px 圆角、嵌套检查器模块与贝塞尔视口 8px 圆角、工具栏按钮与预设胶囊 6px 圆角、时间轴关键帧采用旋转 45deg 的 10px×10px 锐利菱形。（规范档位：`none`）

## 动效语言
- 真实 60fps requestAnimationFrame 播放循环驱动所有图层的确定性关键帧插值，平滑推进发光青色时间轴播放头指针与实时时间码读数。
- 画布直觉式变换操控器拖拽（平移 X/Y、等比四角缩放、顶部棒棒糖柄旋转），提供 60fps 即时视觉反馈与可选自动打关键帧（Auto-Key）菱形写入。
- 交互式 SVG 三次贝塞尔曲线编辑，拖拽 P1/P2 控制柄实时更新当前关键帧区段缓动函数，同时由发光示踪光点沿曲线循环演绎速度变化。
- 丝滑的时间轴关键帧菱形拖拽并支持帧吸附、悬停/选中磁性光环反馈与细腻弹簧玻璃切换；完整支持 prefers-reduced-motion，开启时自动在极具表现力的峰值主帧优雅暂停。

## 品牌语气
高精度暗色磨砂玻璃创意 IDE 风格——触感利落、未来感鲜明、专业硬核却上手直观，在深邃曜石玻璃底色上以电光青与等离子紫光学高光点亮核心操作，零营销废话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/browser-motion-timeline-keyframe-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
