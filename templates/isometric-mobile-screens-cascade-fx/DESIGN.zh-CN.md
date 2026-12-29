---
name: "等距移动端界面瀑布动效"
name_en: "Isometric Mobile Screens Cascade FX"
rounded: "full"
colors:
  frosted_daylight_mist: "#F2F6FC"
  optical_slab_glass: "#FFFFFF"
  luminous_cobalt_mesh: "#2563EB"
  electric_mint_yield: "#10B981"
  prism_violet_mesh: "#7C3AED"
  specular_cyan_beam: "#06B6D4"
  deep_slate_ink: "#0F172A"
  graphite_micro_label: "#475569"
  luminous_midnight_stage: "#080D1A"
typography:
  brand_lockup_screen_headlines: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  micro_ui_labels_studio_drawer: { family: "Inter", weights: [400, 500, 600] }
  balances_metrics_timecode_code: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "全视口 100vw x 100dvh 锁定无滚动工作室画布，对角等距 6 屏瀑布与悬浮品牌标题占 85%+ 视口面积，在 16:9（默认）、1:1 与 9:16 比例下保持桌面端 >= 24px、移动端 >= 12px 安全边距，390px 窄屏标题居上、矩阵居下零裁切。"
radius: "无边框倒角光学玻璃面板 22px，内部微界面卡片 12px，状态胶囊与右下角控制条 9999px，工作台抽屉 16px。"
---

# 等距移动端界面瀑布动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **磨砂日光雾** `#F2F6FC` — 默认轻盈磨砂日光工作室背景，叠加柔和金融科技网格光晕
- **光学玻璃板** `#FFFFFF` — 6 块悬浮移动界面面板的通透屏面与倒角高光
- **流光钴蓝网** `#2563EB` — 主金融科技强调色、活跃折线、虚拟卡辉光与主图表段
- **电光薄荷益** `#10B981` — 正向 [METRIC_DELTA] 胶囊、转账完成环与储蓄进度条
- **棱镜紫罗兰** `#7C3AED` — 次级流光网格光晕与虚拟储备卡全息渐变流光
- **镜面青光束** `#06B6D4` — 斜向掠过 6 屏等距矩阵的光学边缘高光扫光带
- **深海岩灰墨** `#0F172A` — 锐利 [BRAND] 标题、主数值读数与屏幕模块标题色
- **石墨微标签** `#475569` — 图表注释、副标题 [HERO_SUBTITLE] 与次要控制图标色
- **流光午夜暗底** `#080D1A` — 可选深色流光金融科技背景预设，适配暗调预告片

## 字体排版
- **品牌标题与屏幕主标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **微界面标签与工作台抽屉** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **余额数字、指标、时间码与代码** — JetBrains Mono（OFL），字重 500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100vw x 100dvh 锁定无滚动工作室画布，对角等距 6 屏瀑布与悬浮品牌标题占 85%+ 视口面积，在 16:9（默认）、1:1 与 9:16 比例下保持桌面端 >= 24px、移动端 >= 12px 安全边距，390px 窄屏标题居上、矩阵居下零裁切。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 等距玻璃与金融科技界面视觉：通透磨砂日光径向网格光晕（#2563EB、#7C3AED、#06B6D4、#10B981）、6 块等距挤压倒角光学玻璃 UI 面板、6 套移动端微交互界面与斜向镜面扫光，零外部图片与商用手机硬件轮廓。

## 形状与圆角
- 圆角规范：无边框倒角光学玻璃面板 22px，内部微界面卡片 12px，状态胶囊与右下角控制条 9999px，工作台抽屉 16px。（规范档位：`full`）

## 动效语言
- 确定性 60fps renderAt(t) 8.0 秒无缝循环；初始加载从 t = 2.45s 实时开播（6 屏已成阵并进入微动画与斜向扫光高光帧）；prefers-reduced-motion 模式静止于 t = 4.35s。
- 错峰等距瀑布入场（0.0s–1.85s）：6 块倒角悬浮玻璃面板沿对角线弹性落位至 3x2 纵深墙，侧厚与地面柔影同步舒展。
- 实时程序化微界面编排（1.85s–7.15s）：6 块屏同步演绎余额样条曲线至 [PRIMARY_METRIC]、支出占比环、虚拟卡全息流光、即时换汇脉冲、储蓄金库进度条与收益热力矩阵。
- 斜向光学边缘扫光（2.0s–6.8s）：青白镜面流光带每轮两次斜掠整组 6 屏矩阵，点亮倒角玻璃棱边并伴随轻盈 3D 纵深呼吸。
- 无缝循环复位（7.15s–8.0s）：面板轻缓抬升并平滑过渡接回 t = 0.0s。

## 品牌语气
磨砂日光光学玻璃融合流光金融科技精密感：层叠半透明倒角面板、通透网格光晕、锐利等宽微界面工艺与丝滑扫掠光学高光。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/isometric-mobile-screens-cascade-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
