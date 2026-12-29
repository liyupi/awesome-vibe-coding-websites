---
name: "移动端可拖拽三档吸附底部抽屉"
name_en: "Mobile Draggable Bottom Snap Sheet"
rounded: "full"
colors:
  studio_porcelain_canvas: "#F5F7FA"
  daylight_map_alabaster: "#EDF2F7"
  park_canopy_sage: "#DCEEE3"
  river_mist_blue: "#D6E8F8"
  frosted_sheet_glass: "#FFFFFF"
  hairline_rim_slate: "#DCE3ED"
  deep_obsidian_ink: "#0F172A"
  graphite_secondary: "#64748B"
  wayfind_cobalt: "#2563EB"
  courtyard_emerald: "#0E9F6E"
typography:
  venue_title_section_headings_and_detent_pill_controls: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  neighborhood_descriptions_quick_action_labels_and_stage_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  elevation_percentage_telemetry_distance_metrics_quiet_hour_values_and_tsx_css_code_snippets: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "全视口居中零装饰明亮工作室舞台（390px 移动端为 min-h-[100dvh] w-full flex items-center justify-center px-4 py-6，1440px 桌面端为 p-8），严格 0px 水平溢出。居中视口卡片限宽 w-full max-w-[392px] h-[640px] max-h-[82dvh] relative overflow-hidden，配利落 1px 玻璃外框；抽屉内部采用 20px 左右内边距、充裕的 48px 指针拖拽手柄区，档位跳跃胶囊、快捷操作按钮、地图标点与地址复制标签均不小于 44px 触控热区。"
radius: "视口容器卡片 28px（rounded-[28px]），底部抽屉顶部双角 26px（rounded-t-[26px]），拖拽握把全胶囊（9999px），档位切换槽与激活滑块全胶囊（9999px），场所快捷操作块 14px（rounded-[14px]），角落 Controls/Code 胶囊全胶囊（9999px）。"
---

# 移动端可拖拽三档吸附底部抽屉 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作室瓷白底** `#F5F7FA` — 纯净明亮的零装饰工作室舞台画布，干脆衬托居中移动视口卡片
- **日光地图雪花石** `#EDF2F7` — 移动视口卡片内柔和建筑感矢量街区地图基底色
- **绿荫公园鼠尾草** `#DCEEE3` — 矢量街区地图上明媚几何公园色块与庭院绿地
- **河湾浅雾蓝** `#D6E8F8` — 矢量地图中柔和蜿蜒的运河水带与水系轮廓
- **磨砂抽屉云白** `#FFFFFF` — 半透明底部抽屉表面（rgba(255,255,255,0.88) 配 backdrop-blur-2xl）与顶部高光描边
- **细钢边框灰** `#DCE3ED` — 1px 磨砂视口卡片外边框、抽屉顶部折射分隔线与触感芯片描边
- **深邃曜墨字** `#0F172A` — 地点主标题、区块标题、激活档位胶囊文字与 WCAG AAA 正文对比度
- **石墨次级灰** `#64748B` — 街区距离、步行用时、静谧时段标签与静息态拖拽条色
- **寻迹信号钴蓝** `#2563EB` — 活跃地图标点脉冲、主路线导航 CTA、路径弧线与聚焦档位强调色
- **庭院森意翡翠绿** `#0E9F6E` — 营业中实时状态圆点、低客流静谧柱条与地址复制成功提示徽章

## 字体排版
- **地点标题、区块标题与档位跳跃胶囊控件** — Plus Jakarta Sans Variable（OFL），字重 500/600/700。请自托管字体文件。
- **街区说明、快捷操作标签与舞台控件** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。
- **展开高度百分比遥测、距离数值、静谧时段数据与 TSX/CSS 代码片段** — JetBrains Mono Variable（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口居中零装饰明亮工作室舞台（390px 移动端为 min-h-[100dvh] w-full flex items-center justify-center px-4 py-6，1440px 桌面端为 p-8），严格 0px 水平溢出。居中视口卡片限宽 w-full max-w-[392px] h-[640px] max-h-[82dvh] relative overflow-hidden，配利落 1px 玻璃外框；抽屉内部采用 20px 左右内边距、充裕的 48px 指针拖拽手柄区，档位跳跃胶囊、快捷操作按钮、地图标点与地址复制标签均不小于 44px 触控热区。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的磨砂日光矢量界面：定制日光 SVG 街区等高线地图（含公园绿地、柔美运河弧带、虚线步行路线、脉动当前位置信标与 3 枚可点击地点标点）、简洁 SVG 氛围/客流柱状仪表以及 Lucide React 图标。零位图照片、零外部地图瓦片、零外部链接。

## 形状与圆角
- 圆角规范：视口容器卡片 28px（rounded-[28px]），底部抽屉顶部双角 26px（rounded-t-[26px]），拖拽握把全胶囊（9999px），档位切换槽与激活滑块全胶囊（9999px），场所快捷操作块 14px（rounded-[14px]），角落 Controls/Code 胶囊全胶囊（9999px）。（规范档位：`full`）

## 动效语言
- 在顶部手柄区按下拖拽时，通过 MotionValue（useMotionValue + useTransform）以 60fps 实时追踪 Y 轴位移，超出「全展」上限或低于「轻露」下限时施加对数级橡皮筋阻尼（0.28 衰减系数）
- 松手释放时结合 velocityY * 0.18s 预测落点高度，使干脆的上下甩动手势可轻松跨档切换，并经由物理弹簧优雅落定（默认 Snappy：stiffness 440、damping 36、mass 0.9；Silky：stiffness 280、damping 30；Elastic：stiffness 360、damping 24）
- 磨砂遮罩不透明度（0 -> 0.42）、背景模糊半径（0px -> 6px）以及底层地图缩放比例（1.00 -> 0.955）与抽屉实时 Y 轴 MotionValue 严格连续联动，零离散跳变
- 档位指示胶囊（「轻露 Peek」「半展 Half」「全展 Full」）通过 Motion 共享 layoutId 弹簧滑移（stiffness 500、damping 36）驱动激活磨砂胶囊，与拖拽目标档位实时同步
- 随抽屉高度跨过半展与全展阈值，渐进披露的内容模块平滑淡入并伴随 8px 轻盈位移，同时严格遵循 prefers-reduced-motion: reduce 呈现干净即时吸附

## 品牌语气
磨砂日光通透感、细腻手势物理、建筑感极简主义、静谧地图景深与丝滑连续插值。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-draggable-bottom-snap-sheet · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
