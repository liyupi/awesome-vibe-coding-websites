---
name: "隐形矫治口腔诊所官网"
name_en: "Clear Aligner Dental Clinic Site"
rounded: "full"
colors:
  porcelain_daylight: "#F7F8FA"
  frosted_alabaster: "#FFFFFF"
  mist_veil: "#EDF1F5"
  mineral_teal: "#0E5A58"
  champagne_brass: "#B88B4A"
  deep_obsidian: "#121C22"
  slate_mineral: "#4D5E66"
  frost_seam: "#D7E0E6"
typography:
  editorial_luxury_display_section_headings: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  ui_controls_body_copy_clinical_details: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  week_counters_measurements_financing_math: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "8px 建筑节律。桌面端主容器 max-w-1240px，左右边距 32px，区块纵向留白 88px。移动端（<=640px，按 390x844 验证）左右边距 16px，清晰单列纵排，滑块、标签与按钮触控目标 >=44px，零横向溢出。"
radius: "柔润磨砂建筑圆角：首屏玻璃展示窗与主模拟器托盘 24px，套餐卡片与预约弹窗 18px，输入框与门店卡片 12px，主 CTA 按钮与病例标签 9999px。"
---

# 隐形矫治口腔诊所官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **日光瓷白** `#F7F8FA` — 明净温和的诊所主画布与平静建筑底色
- **轻透雪膏白** `#FFFFFF` — 半透明磨砂玻璃卡片、套餐对比栏、计算器面板与预约弹窗
- **薄雾轻灰** `#EDF1F5` — 牙弓模拟器内凹托盘、轻柔指标胶囊与交替区块柔和底色
- **矿石深青** `#0E5A58` — 核心临床奢雅强调色，用于主按钮、激活牙弓轨迹、滑块进度与临床认证图标
- **香槟微金** `#B88B4A` — 温润轻奢辅助强调色，用于主推套餐描边、矫治力矢量、阶段里程碑与评分星标
- **深黑曜石** `#121C22` — 高对比衬线大标题、价格数字与主要正文字色
- **矿灰石板** `#4D5E66` — 次级临床说明、FAQ 解答、营业时间与底部注释
- **霜凝细缝** `#D7E0E6` — 精细 1px 半透明玻璃分隔线、对比表线与输入框描边

## 字体排版
- **奢雅编辑展示标题与区块大字** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **界面控件、正文与临床说明** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **周次计数、毫米级参数与分期演算** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：8px 建筑节律。桌面端主容器 max-w-1240px，左右边距 32px，区块纵向留白 88px。移动端（<=640px，按 390x844 验证）左右边距 16px，清晰单列纵排，滑块、标签与按钮触控目标 >=44px，零横向溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创纯代码临床美学图形，零图库照片或外部网络请求：内嵌轻微 Canvas 扫描光束与发光 SVG 上牙弓隐形牙套蓝图的首屏卡片、高精度交互式上下牙弓排齐演进 SVG 可视化、几何瓷感临床医师肖像徽章卡、交互式 SVG 社区交通与门店定位图以及 Lucide 矢量图标。

## 形状与圆角
- 圆角规范：柔润磨砂建筑圆角：首屏玻璃展示窗与主模拟器托盘 24px，套餐卡片与预约弹窗 18px，输入框与门店卡片 12px，主 CTA 按钮与病例标签 9999px。（规范档位：`full`）

## 动效语言
- 拖拽第 1 周至第 24 周进度滑块（或开启 60fps 自动演进）时，实时连续插值驱动 SVG/Canvas 牙齿位置、旋转角度与半透明牙套轮廓
- 病例预设、分期期数与门店定位卡采用 180ms cubic-bezier(0.22, 1, 0.36, 1) 顺滑胶囊切换
- 3D 口扫面诊预约弹窗采用 240ms 阻尼柔雾淡入与 12px 轻柔上浮
- 首屏建筑光学卡片内置轻柔 HTML5 Canvas 光学扫描光束，在 prefers-reduced-motion 开启时优雅暂停

## 品牌语气
宁静、具备临床权威感、令人安心且富于建筑精致感——如同一间洒满自然光的私人正畸美学诊室，把每一步原理讲清讲透，杜绝焦虑营销话术。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/clear-aligner-dental-clinic-site · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
