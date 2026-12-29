---
name: "建筑蓝图正交立面绘制动效"
name_en: "Blueprint Orthographic Draw Motion"
rounded: "none"
colors:
  cyanotype_prussian_blue: "#0A2540"
  deep_drafting_cobalt: "#071B30"
  technical_chalk_white: "#F0F7FF"
  drafting_grid_hairline: "#3B6C9E"
  luminous_cad_cyan: "#38BDF8"
  pale_blueprint_ice: "#BAE6FD"
  revision_amber_signal: "#FBBF24"
  muted_blueprint_steel: "#7FA8CE"
typography:
  architectural_elevation_heading_cantilever_pavilion_section_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  controls_popover_labels_presets_action_capsule: { family: "Inter", weights: [400, 500, 600] }
  cad_dimension_readouts_14_400_mm_4_800_mm_scale_1_50_crosshair_coordinates_code_drawer: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "全出血 100vw x 100dvh 氰版普鲁士蓝（#0A2540）制图纸，零滚动与常驻工具栏。1440x900 桌面端 1px 网格与坐标图框围合居中 820px x 340px 悬挑展亭正交立面及左下工程图签；390x844 竖屏移动端等比占约 88% 宽（胶囊上方预留 >= 76px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。"
radius: "0px 锐利直角 CAD 制图线与图签框；右下角悬浮胶囊 999px；控制/导出弹层 14px；预设与输入框 6px。"
---

# 建筑蓝图正交立面绘制动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **氰版普鲁士蓝** `#0A2540` — 全出血 100dvh 正统氰版建筑晒图纸背景舞台
- **深钴制图暗边** `#071B30` — 克制蓝图纸缘暗角以及深蓝控制弹层玻璃底面
- **制图粉白墨线** `#F0F7FF` — 1.5px 锐利现代展亭正交结构主线、尺寸箭头与展示主标题
- **正交网格细蓝** `#3B6C9E` — 精细 1px 主次制图网格线与结构虚线定位轴
- **发光 CAD 青光** `#38BDF8` — 发光制图十字准线光束、激活轴线高亮、动态刻度锁点与激活胶囊按钮
- **淡蓝图纸冰青** `#BAE6FD` — 次级玻璃幕墙竖梃线、45 度斜向剖面填充与细腻立面阴影线
- **修订琥珀信号** `#FBBF24` — 重点技术修订引线节点圆点与已核验基准标点高亮
- **钢蓝坐标浅灰** `#7FA8CE` — 边栏图框坐标索引（A1–H6）、标高基准刻度与辅助技术参数

## 字体排版
- **建筑立面主标题与分区标识** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **控制弹层标签、预设按钮与悬浮胶囊** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **CAD 尺寸读数、十字准线坐标与代码抽屉** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全出血 100vw x 100dvh 氰版普鲁士蓝（#0A2540）制图纸，零滚动与常驻工具栏。1440x900 桌面端 1px 网格与坐标图框围合居中 820px x 340px 悬挑展亭正交立面及左下工程图签；390x844 竖屏移动端等比占约 88% 宽（胶囊上方预留 >= 76px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 氰版普鲁士蓝 CAD 建筑制图：1px 主次网格、现代悬挑展亭正交立面、发光青色十字准线、动态尺寸箭头与修订标注。零外部矢量或商标。

## 形状与圆角
- 圆角规范：0px 锐利直角 CAD 制图线与图签框；右下角悬浮胶囊 999px；控制/导出弹层 14px；预设与输入框 6px。（规范档位：`none`）

## 动效语言
- 严格由流逝秒数 t 驱动的确定性 60fps 7.5 秒无缝循环（450 帧，支持 0.5x–2.0x 变速），经由 renderBlueprintFrame(ctx, w, h, t, config) 计算并暴露 window.__vfSeek(t)。
- 关键第 0 帧即刻精工成图（0.00s–1.20s）：t = 0.00s 时 1px 网格、完整展亭立面、主结构轴与工程图签皆已锐利成图。
- 水平轴准线扫掠与跨度锁位（0.00s–2.60s）：发光青色十字准线携毫米坐标自轴 A 扫至轴 E 并绘出顶部 14,400 mm 尺寸箭头。
- 竖向标高扫掠与剖面揭示（2.60s–5.00s）：准线沿右侧开间垂直扫描，拉出 4,800 mm 标高箭头、45 度剖面线与修订标注引线。
- 遥测静驻与无痕回环（5.00s–7.50s）：扫描光脉冲轻掠屋脊后准线返航复位至 t = 0.00s；遵循 prefers-reduced-motion: reduce 时静停于 t = 5.40s。

## 品牌语气
精密建筑氰版蓝图工程美学——深沉普鲁士蓝晒图纸、纤毫毕现的 1px 白色制图墨线、发光青色 CAD 十字准线遥测以及克制规整的等宽工程排印。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/blueprint-orthographic-draw-motion · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
