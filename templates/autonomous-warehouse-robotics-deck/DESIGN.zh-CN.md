---
name: "自主仓库机器人融资演示文稿"
name_en: "Autonomous Warehouse Robotics Deck"
colors:
  factory_graphite: "#0B0E11"
  machined_steel: "#141920"
  hairline_grid: "#242C37"
  safety_amber: "#F59E0B"
  lidar_cyan: "#06B6D4"
  signal_emerald: "#10B981"
  chalk_titanium: "#F1F5F9"
  slate_muted: "#94A3B8"
typography:
  display_headings_big_metrics: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy_narrative_bullets: { family: "Inter", weights: [400, 500, 600] }
  telemetry_readouts_cad_coordinates_slide_counter: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "视口锁定的 16:9 演示舞台（桌面端 aspect-video max-w-[1360px] 居中展示；390px 移动端提供整洁可滚动的 16:9 画框与无障碍滑动切换控件），内部保留充裕的 40px-56px 页边距与利落的 1px CAD 坐标边框。"
radius: "精密工业几何规范：遥测面板 4px 圆角、利落 2px 徽章以及清晰的 1px 琥珀/青色焦点环。"
---

# 自主仓库机器人融资演示文稿 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工厂石墨黑** `#0B0E11` — 16:9 演示画布主背景
- **机加工精钢灰** `#141920` — 浮起的遥测卡片、工程图版与表格表面
- **细线坐标格** `#242C37` — 1px 建筑感边框、CAD 细网格与坐标刻度
- **安全警示琥珀** `#F59E0B` — 主品牌强调色、活跃 AMR 标记、CTA 高亮与底部进度条
- **激光雷达青** `#06B6D4` — 次级遥测强调色、传感器扫描扇区与最优路径向量
- **信号翡翠绿** `#10B981` — 正向 ROI 指标、可用率 SLA 与安全校验通过状态
- **钛白粉笔灰** `#F1F5F9` — 高对比度主标题与正文墨色
- **静音岩板灰** `#94A3B8` — 次级标签、坐标轴注释与技术元数据

## 字体排版
- **展示标题与核心大数字指标** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **正文文案与叙事要点** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **遥测读数、CAD 坐标与页码计数器** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：视口锁定的 16:9 演示舞台（桌面端 aspect-video max-w-[1360px] 居中展示；390px 移动端提供整洁可滚动的 16:9 画框与无障碍滑动切换控件），内部保留充裕的 40px-56px 页边距与利落的 1px CAD 坐标边框。
- 圆角：精密工业几何规范：遥测面板 4px 圆角、利落 2px 徽章以及清晰的 1px 琥珀/青色焦点环。

## 动效语言
- 平滑的 220ms cubic-bezier(0.22,1,0.36,1) 幻灯片切换动效，伴随克制的水平位移；在 prefers-reduced-motion 下切换为即时切页
- 第 4 页内置持续运行的 requestAnimationFrame SVG 动画，呈现 12 台自主机器人沿货架巷道平稳穿行，激光雷达环脉动闪烁，切换调度预设时动态重新规划路线
- 拖动第 8 页 RaaS 回本周期计算器滑块时，各项数值读数平滑插值跳动

## 视觉与图像风格
100% 锐利的精密工程矢量 CAD 图纸、[BOT_MODEL] 等轴测 SVG 硬件剖面图、实时动态平面遥测地图与定制 SVG 图表——零图库照片、零外部位图。

## 品牌语气
精密工业工程——纪律严明、高信息密度却毫不杂乱、权威可信、辨识度极强。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/autonomous-warehouse-robotics-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
