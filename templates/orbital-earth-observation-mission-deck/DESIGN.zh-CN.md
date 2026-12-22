---
name: "轨道对地观测任务演示模板"
name_en: "Orbital Earth Observation Mission Deck"
colors:
  leo_obsidian: "#07090E"
  telemetry_slate: "#0F141F"
  hairline_grid: "#1E293B"
  starlight_white: "#F8FAFC"
  orbital_cyan: "#38BDF8"
  kapton_gold: "#EAB308"
typography:
  monumental_slide_titles_mission_designation: { family: "Space Grotesk", weights: [500, 600, 700] }
  mission_briefs_science_narrative_speaker_notes: { family: "Inter", weights: [400, 500, 600] }
  slide_indices_01_10_wavelengths_nm_km_swaths_db_link_budgets: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "居中呈现利落的 16:9 宽屏演示舞台，精准适配 1440x900 桌面端且零裁切、零内部滚动条；390x844 移动端切换为响应式纵向幻灯片流；支持 @media print 横向一页一帧打印输出。"
radius: "遥测卡片采用 2px-4px 技术仪器微圆角，悬浮演讲者 HUD 采用 8px 圆角。"
---

# 轨道对地观测任务演示模板 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **低轨黑曜石** `#07090E` — 深空轨道暗背景，作为主幻灯片底色
- **遥测深石板** `#0F141F` — 抬升式仪器遥测面板与悬浮 HUD 控制栏
- **坐标细网格** `#1E293B` — 1px 任务坐标系网格线
- **星光纯白** `#F8FAFC` — 锐利幻灯片大标题与主要遥测数值
- **轨道大气青** `#38BDF8` — 大气层蓝边高光、激活轨道平面与顶部进度条
- **卡普顿隔热金** `#EAB308` — 光学硬件高光、热控提示与光谱特征标记

## 字体排版
- **宏大幻灯片标题与任务代号** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **任务简报、科学阐述与演讲者备注** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **页码（01 / 10）、波长（nm）、公里幅宽与 dB 链路预算** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：居中呈现利落的 16:9 宽屏演示舞台，精准适配 1440x900 桌面端且零裁切、零内部滚动条；390x844 移动端切换为响应式纵向幻灯片流；支持 @media print 横向一页一帧打印输出。
- 圆角：遥测卡片采用 2px-4px 技术仪器微圆角，悬浮演讲者 HUD 采用 8px 圆角。

## 动效语言
- 利落的 280ms 切页交叉淡入过渡（遵循 prefers-reduced-motion）
- 在第 04 页切换星座规模时，SVG 轨道星下点轨迹与成像幅宽平滑更新

## 视觉与图像风格
三张由 VibeFather 使用 Nano Banana 生成的高分辨率轨道与洁净室光学载荷摄影，下载至本地 public/images/ 目录并通过相对路径 ./images/ 引用，辅以精密矢量轨道力学与光谱波段 SVG 图表。

## 品牌语气
航天测控中心级精密感——凝练克制、技术深厚、在深空黑曜底色上熠熠生辉，彻底摒弃俗套科幻浮夸风。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/orbital-earth-observation-mission-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
