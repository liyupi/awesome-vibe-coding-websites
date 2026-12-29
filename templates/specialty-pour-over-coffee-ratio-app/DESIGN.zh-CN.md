---
name: "精品手冲咖啡粉水比与计时应用"
name_en: "Specialty Pour Over Coffee Ratio App"
rounded: "full"
colors:
  warm_glazed_stoneware: "#F5EFE6"
  kiln_porcelain: "#FFFBF5"
  roasted_walnut: "#3B2316"
  kiln_terracotta: "#C84B24"
  botanical_sage: "#2E6F52"
  caramel_crema: "#B97A28"
  muted_espresso_ink: "#6E5849"
  filter_paper_seam: "#DFD3C3"
typography:
  warm_editorial_serif_app_wordmark_active_brew_title_recipe_headings: { family: "Fraunces", weights: [500, 600, 700] }
  navigation_labels_extraction_compass_prescriptions_tasting_notes: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  live_countdown_clock_02_45_water_weights_256_g_ratios_1_16_temps_93_c_grind_clicks: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "原生视口级 PWA 间距：390x844 移动端 16px 边距配 76px 底部标签栏留白且零横向溢出；1440x900 桌面端展开为 232px 烤胡桃木左导航栏（768–1023px 收敛为 76px 图标栏）与 max-w-[1280px] 双栏冲煮舞台。"
radius: "温润陶艺器物弧度：主工作卡片 18px、内部指标瓷砖 12px、滤杯胶囊与主操作按钮 999px 全圆角，辅以 1px #DFD3C3 细描边。"
---

# 精品手冲咖啡粉水比与计时应用 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **温润窑釉陶土** `#F5EFE6` — 主体暖调陶瓷日光应用画布底色
- **窑烧瓷白** `#FFFBF5` — 抬升冲煮工作卡、旋钮盘、配方卡片与手账卡片底色
- **烤胡桃深棕** `#3B2316` — 桌面左侧导航栏、Fraunces 主展示标题与高对比度正文墨色
- **窑火陶土红** `#C84B24` — 激活环形闷蒸/注水进度弧、「开始冲煮」按钮、移动端选中态与罗盘标记
- **植物鼠尾草绿** `#2E6F52` — 萃取风味罗盘黄金甜区靶环、平衡风味徽章与研磨校准胶囊
- **焦糖油脂金** `#B97A28` — 闷蒸阶段高亮、烘焙度标签与冲煮水温徽章
- **柔和浓缩棕灰** `#6E5849` — 次级标签、微米估算值、风味副标与未激活导航图标（WCAG AA 对比度）
- **原浆滤纸细线** `#DFD3C3` — 锐利 1px 结构描边与注水阶段细分隔线

## 字体排版
- **温暖衬线品牌字标、当前冲煮标题与配方标题** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **导航标签、风味罗盘调参处方与品鉴笔记正文** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **实时倒计时（02:45）、目标注水量（256 g）、粉水比（1:16）、水温（93 °C）与研磨刻度** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：原生视口级 PWA 间距：390x844 移动端 16px 边距配 76px 底部标签栏留白且零横向溢出；1440x900 桌面端展开为 232px 烤胡桃木左导航栏（768–1023px 收敛为 76px 图标栏）与 max-w-[1280px] 双栏冲煮舞台。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的触感矢量工艺图形：4 款建筑剖面风格 SVG 滤杯几何示意图、交互式环形粉水比/计时表盘、实时累计注水重量曲线、二维萃取风味罗盘坐标系及陶瓷滤杯 [BRAND] 徽标。

## 形状与圆角
- 圆角规范：温润陶艺器物弧度：主工作卡片 18px、内部指标瓷砖 12px、滤杯胶囊与主操作按钮 999px 全圆角，辅以 1px #DFD3C3 细描边。（规范档位：`full`）

## 动效语言
- 平滑的 SVG 环形 stroke-dashoffset 计时进度弧与实时累计注水重量曲线，顺滑滑过闷蒸、脉冲注水与尾段滴滤
- 触感弹性按压阻尼（按压态 scale 0.97，160ms cubic-bezier(0.22, 1, 0.36, 1)），覆盖步进键、滤杯胶囊与「开始冲煮」按钮
- 计时运行期间当前注水阶段四周呈现柔和陶土红呼吸光环，开启 prefers-reduced-motion 时干净关闭

## 品牌语气
北欧暖调窑陶与烤胡桃木工艺美学——原色陶釉表面、沉稳胡桃深棕主调、陶土红闷蒸动效、植物鼠尾草绿甜区指引，配以利落等宽冲煮遥测数字。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/specialty-pour-over-coffee-ratio-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
