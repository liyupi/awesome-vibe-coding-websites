---
name: "阳台园艺日照模拟与植物养护小程序"
name_en: "Home Plant Balcony Sunlight Mini-App"
rounded: "full"
colors:
  warm_herbarium_paper: "#F6F1E7"
  alabaster_ceramic: "#FDFBF7"
  sunbeam_oat: "#EFE6D4"
  forest_ink: "#1F2A22"
  dried_sage_slate: "#5E6B60"
  living_moss_green: "#2E6B4E"
  solar_amber: "#D99B26"
  terracotta_clay: "#B85D3B"
typography:
  botanical_view_titles_plant_names_sunlight_hero_callout_and_symptom_headings: { family: "Fraunces", weights: [500, 600, 700] }
  care_task_pills_soil_mix_descriptions_remedy_steps_and_navigation_labels: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  lux_readings_daily_sun_hours_pot_cm_sizes_soil_mix_and_simulated_sun_clock_06_00_20_00: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "390px 移动外壳内保持舒展温润的 4px 标本册节奏：屏幕左右留白 16px，卡片间距 12px，雪花瓷卡片内边距 14px，所有朝向按钮、每日养护开关、花架植物卡、叶片诊断格与底栏热区均 >=44px。桌面端（>640px）采用 40px 舞台留白，将 410px 植物养护总览侧栏与 390px 极简移动展台以 52px 间距居中并排。"
radius: "SVG 日照弧线模拟器卡与植物档案抽屉 22px，花架盆栽卡与诊断详情面板 16px，北/东/南/西朝向胶囊、每日喷雾/浇水/施肥任务标签与光区标识 9999px，桌面建筑风移动外壳圆角 36px。"
---

# 阳台园艺日照模拟与植物养护小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖纸标本麻** `#F6F1E7` — 移动外壳与晨光桌面展台的温润植物标本纸主底色
- **雪花瓷白** `#FDFBF7` — 轻透悬浮的雪花石膏瓷卡片、花架图鉴卡、诊断面板与底部导航底面
- **晨光燕麦** `#EFE6D4` — 柔和植物沙色底面，用于配土比例条、光区提示条与卡片内凹区
- **深林墨绿** `#1F2A22` — Fraunces 杂志标题、植物名、等宽 Lux 遥测数值与 WCAG AA 正文墨色
- **干鼠尾草灰** `#5E6B60` — 次级拉丁学名、浇水周期、光照标签与未选中导航图标
- **鲜苔青绿** `#2E6B4E` — 核心主操作按钮、已完成养护对勾、健壮状态胶囊与底栏激活胶囊
- **晴光琥珀** `#D99B26` — 交互式 SVG 太阳光球、金色光束渐变、直射时长仪表与强光高亮
- **红陶泥色** `#B85D3B` — 红陶花盆器物点缀、待浇水徽章、紧急叶斑警示与换盆就绪提示

## 字体排版
- **页面标题、植物名称、日照主标题与症状名称** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **养护任务胶囊、配土说明、修复步骤与底部导航标签** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **照度 Lux 读数、日均直射时长、盆径 cm、配土百分比与模拟日光时钟（06:00–20:00）** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：390px 移动外壳内保持舒展温润的 4px 标本册节奏：屏幕左右留白 16px，卡片间距 12px，雪花瓷卡片内边距 14px，所有朝向按钮、每日养护开关、花架植物卡、叶片诊断格与底栏热区均 >=44px。桌面端（>640px）采用 40px 舞台留白，将 410px 植物养护总览侧栏与 390px 极简移动展台以 52px 间距居中并排。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创纯代码绘制的植物美学 SVG 矢量艺术与 Lucide 图标，零外部图片请求。包含 [BRAND] 晴叶几何 SVG 徽标、交互式 SVG 窗口日照弧线与阳台建筑剖面模拟器（虚线抛物日轨、晴光琥珀太阳球、动态斜射光束照亮外沿护栏/窗台居中/散射阴棚三光区）、6 盆红陶与雪花瓷盆栽 SVG 植物插画（甜罗勒、琴叶榕、直立迷迭香、银斑绿萝、垂吊留兰香、矮生橄榄苗），以及 6 枚清晰区分的叶片病症诊断 SVG 图标（发黄叶脉、焦枯叶尖、细密白丝斑点、徒长节间、软塌下垂、粘腻油斑）。

## 形状与圆角
- 圆角规范：SVG 日照弧线模拟器卡与植物档案抽屉 22px，花架盆栽卡与诊断详情面板 16px，北/东/南/西朝向胶囊、每日喷雾/浇水/施肥任务标签与光区标识 9999px，桌面建筑风移动外壳圆角 36px。（规范档位：`full`）

## 动效语言
- 拖动日照时间滑块时，SVG 金色太阳球沿抛物线轨迹丝滑移动，半透明阳光光束实时斜扫阳台剖面图。
- 切换北/东/南/西窗户朝向时，峰值 Lux、日照时长曲线与花架光区标签在 240ms ease-out 内平滑重算。
- 勾选每日喷雾/浇水/施肥胶囊时，鲜苔青绿对勾触发 180ms 清脆落印并推进当日养护进度条。
- 展开植物换盆档案或切换叶片症状诊断卡时，面板在 220ms cubic-bezier(0.22, 1, 0.36, 1) 内平滑过渡，零抖动。
- 所有日光光晕与过渡动效均严格遵循 prefers-reduced-motion: reduce。

## 品牌语气
被阳光晒暖的植物标本册质感，温和、克制、富有触感，兼具实用园艺精度与零杂乱视觉呼吸感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/home-plant-balcony-sunlight-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
