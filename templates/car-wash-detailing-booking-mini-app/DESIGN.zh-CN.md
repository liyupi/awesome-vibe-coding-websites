---
name: "洗车精洗预约小程序"
name_en: "Car Wash Detailing Booking Mini-App"
rounded: "full"
colors:
  anodized_obsidian: "#0A0C0F"
  machined_slate: "#12161C"
  brushed_graphite: "#1A2029"
  hydro_ceramic_cyan: "#00D2FF"
  signal_bay_amber: "#F59E0B"
  clear_coat_emerald: "#22C55E"
  alabaster_ink: "#F1F5F9"
  steel_telemetry: "#94A3B8"
  cnc_hairline: "#252E3B"
typography:
  display_app_headers: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_interactive_controls: { family: "Inter", weights: [400, 500, 600] }
  prices_bay_telemetry_ticket_codes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "<=640px 移动端采用紧凑原生节奏，左右 16px 屏边距、卡片纵间距 12px、点击热区 >=44px、底部固定 68px 导航栏。>640px 桌面端采用居中双栏建筑感展示舞台（max-w-1160px，48px 栏间距），围绕 396px x 812px 移动视口框架与 420px 场景控制面板保留舒展留白。"
radius: "精密机加工几何体系：主服务卡片与底部抽屉 16px、车型选择块与工位时段格 12px、状态胶囊与切换开关 9999px、桌面端无品牌视口框 36px。"
---

# 洗车精洗预约小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **阳极黑曜** `#0A0C0F` — 移动端主画布与深邃工坊背景色
- **精工暗板** `#12161C` — 抬升态套餐卡片、底部抽屉与桌面端控制台表面
- **拉丝石墨** `#1A2029` — 交互标签胶囊、时段格子与凹陷遥测槽
- **疏水冰青** `#00D2FF` — 选中高亮、镀晶轮廓流光与主行动按钮强调色
- **工位信号琥珀** `#F59E0B` — 工位运行徽章、热门标识与特快提示辅助强调色
- **质检清漆翠绿** `#22C55E` — 已完成洗护步骤勾选、空闲工位状态点与质检通过标识
- **雪花仪墨** `#F1F5F9` — 高对比度标题、价格与主操作文字
- **钢灰遥测** `#94A3B8` — 次级说明文字、工位参数标签与单位后缀
- **CNC 细缝线** `#252E3B` — 1px 精密卡片描边、分割线与建筑感框体接缝

## 字体排版
- **展示标题与顶栏** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **正文与交互控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **价格、工位遥测与单号** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：<=640px 移动端采用紧凑原生节奏，左右 16px 屏边距、卡片纵间距 12px、点击热区 >=44px、底部固定 68px 导航栏。>640px 桌面端采用居中双栏建筑感展示舞台（max-w-1160px，48px 栏间距），围绕 396px x 812px 移动视口框架与 420px 场景控制面板保留舒展留白。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制，零外部图片请求：采用精密技术蓝图风格 SVG 侧视轮廓呈现流线轿车、巡航 SUV 与运动轿跑（附带发光冰青色疏水涂层线条）、交互式 HTML5 Canvas 陶瓷疏水水珠与光泽巡检仪、确定性几何 SVG 洗车核销二维码矩阵以及 Lucide 矢量图标。

## 形状与圆角
- 圆角规范：精密机加工几何体系：主服务卡片与底部抽屉 16px、车型选择块与工位时段格 12px、状态胶囊与切换开关 9999px、桌面端无品牌视口框 36px。（规范档位：`full`）

## 动效语言
- 车型分段切换栏与底部导航栏下方使用 180ms cubic-bezier(0.22, 1, 0.36, 1) 滑动指示胶囊
- 打开预约确认单、加购配置、全屏二维码或添加车辆弹窗时，触发 240ms 阻尼底部抽屉上滑与背景遮罩淡入
- 实时工位遥测顶部内嵌 60fps HTML5 Canvas 镀晶疏水水珠与漆面光泽模拟，并在 prefers-reduced-motion 环境下自动静默暂停
- 每次在轿车、SUV、轿跑之间切换时，沿选中车型轮廓路径触发细腻的 SVG stroke-dashoffset 高光扫掠

## 品牌语气
工业级精密感、触觉反馈清晰、沉稳克制且零冗余——宛如为日常移动端预约量身定制的汽车仪表遥测面板。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/car-wash-detailing-booking-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
