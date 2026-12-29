---
name: "移动端三步引导卡片轮播指示器"
name_en: "Mobile Onboarding Card Carousel Dots"
rounded: "full"
colors:
  daylight_studio: "#F5F6F8"
  porcelain_surface: "#FFFFFF"
  frosted_well: "#EEF2F7"
  hairline_frost: "#E2E8F0"
  cobalt_bloom: "#2563EB"
  apricot_pulse: "#F97316"
  emerald_lift: "#10B981"
  obsidian_ink: "#0F172A"
  slate_copy: "#526077"
typography:
  slide_headlines_body_copy_pill_badges_cta_labels: { family: "Plus Jakarta Sans Variable", weights: [400, 500, 600, 700] }
  step_indicator_01_03_code_snippet_drawer: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "全视口居中弹性陈列舞台（min-h-[100dvh]，390px 移动端 px-4 py-6，1440px 桌面端 p-8），严格 0px 水平溢出。独立引导卡片限宽 max-w-[392px] w-full，内边距 22px，插画舞台高 244px，底部控制行高 60px，进度点、跳过、返回与下一步/CTA 控件触控热区均不小于 44px。"
radius: "引导卡片外框 32px（rounded-[32px]），色调插画舞台 24px（rounded-[24px]），功能标签胶囊全胶囊圆角（9999px），变形进度圆点与胶囊全胶囊圆角（9999px），圆形下一步 / 立即开启 CTA 按钮全胶囊圆角（9999px），角落 Controls/Code 胶囊全胶囊圆角（9999px）。"
---

# 移动端三步引导卡片轮播指示器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **柔雾日光舞台** `#F5F6F8` — 纯净零装饰清爽浅色陈列舞台背景
- **瓷白卡片底面** `#FFFFFF` — 独立引导卡片机身底色，配柔和多层陈列投影
- **霜灰凹槽** `#EEF2F7` — 非激活进度点轨道、插画浅底托与次级胶囊底色
- **细霜描边** `#E2E8F0` — 1px 精密卡片边缘与细腻内部分隔线
- **钴蓝绽放** `#2563EB` — 第 1 页情绪主色、激活胶囊圆点与进度环描边
- **杏橘跃动** `#F97316` — 第 2 页暖调主色、几何色带填充与激活点高亮
- **翡翠焕活** `#10B981` — 第 3 页完成态强调色、同步星轨脉动与对勾描边
- **曜墨正文** `#0F172A` — 高对比度分屏标题、下一步/立即开启主按钮填充与锐利图标
- **岩灰次文** `#526077` — 分屏说明正文、跳过链接与轻巧等宽步骤计数

## 字体排版
- **分屏主标题、说明正文、标签胶囊与行动按钮文案** — Plus Jakarta Sans Variable（OFL），字重 400/500/600/700。请自托管字体文件。
- **步骤指示器（01 / 03）与代码片段抽屉** — JetBrains Mono Variable（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口居中弹性陈列舞台（min-h-[100dvh]，390px 移动端 px-4 py-6，1440px 桌面端 p-8），严格 0px 水平溢出。独立引导卡片限宽 max-w-[392px] w-full，内边距 22px，插画舞台高 244px，底部控制行高 60px，进度点、跳过、返回与下一步/CTA 控件触控热区均不小于 44px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的原创动态 SVG 几何编辑插画，嵌套于柔雾色调舞台中，搭配层叠半透明玻璃卡片、精密 SVG 进度环与 Lucide 矢量图标。零位图与零外部文件。

## 形状与圆角
- 圆角规范：引导卡片外框 32px（rounded-[32px]），色调插画舞台 24px（rounded-[24px]），功能标签胶囊全胶囊圆角（9999px），变形进度圆点与胶囊全胶囊圆角（9999px），圆形下一步 / 立即开启 CTA 按钮全胶囊圆角（9999px），角落 Controls/Code 胶囊全胶囊圆角（9999px）。（规范档位：`full`）

## 动效语言
- 水平滑动拖拽与点击切换采用带方向感知的弹簧物理（stiffness 340、damping 30、mass 0.85），SVG 插画较文字领先 35ms 位移以营造柔和视差层次
- 每屏原创 SVG 插画以 60fps 持续运行轻柔环境几何循环（悬浮磨砂卡片栈、律动滑动胶囊条、流动 stroke-dashoffset 同步光弧）
- 激活态进度指示点通过 Motion 布局弹簧由 8x8px 圆点丝滑拉伸为 32x8px 对应当前分屏主色的胶囊条
- 圆形 SVG 进度环沿 33% -> 66% -> 100% 平滑插值 strokeDashoffset（380ms cubic-bezier(0.22, 1, 0.36, 1)），随后在第 3 页将 56px 圆形按钮通过布局弹簧无缝形变为 152px 宽的 [FINAL_CTA] 胶囊按钮
- 全部切换与环境插画循环严格遵循 prefers-reduced-motion，在减弱动效偏好下将连续循环切换为干脆利落的即时透明度与色彩状态

## 品牌语气
明亮通透、触感明快、亲和富有表现力、清晰克制。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-onboarding-card-carousel-dots · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
