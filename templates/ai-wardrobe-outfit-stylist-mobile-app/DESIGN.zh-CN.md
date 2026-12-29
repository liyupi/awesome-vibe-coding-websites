---
name: "AI 胶囊衣橱穿搭造型移动应用"
name_en: "AI Wardrobe Outfit Stylist Mobile App"
rounded: "full"
colors:
  porcelain_blush: "#FBF7F4"
  warm_oat_container: "#F2E9E2"
  pure_silk_card: "#FFFFFF"
  rose_clay_tint: "#F7DED5"
  sage_mist_tint: "#DFEFE5"
  butter_marigold_tint: "#FBF0CE"
  plum_espresso_ink: "#21171B"
  warm_plum_stone: "#625057"
  deep_mulberry_plum: "#6B274F"
  persimmon_coral: "#DF5636"
  botanical_teal: "#1C6E63"
typography:
  expressive_tonal_headings_and_greeting: { family: "Bricolage Grotesque", weights: [500, 600, 700, 800] }
  soft_rounded_app_ui_and_labels: { family: "DM Sans", weights: [400, 500, 600, 700] }
  cost_per_wear_figures_temperatures_and_stats: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "真正的端到端全视口响应式应用壳层（min-h-screen w-full，严禁包裹在居中手机外框中）：移动端（<768px）两侧内边距 16px，并在固定底部标签栏上方预留 84px 安全底距；桌面端（>=1024px）左侧固定 248px 导航栏，右侧展开宽裕的 max-w-[1160px] 流式多栏造型工作台，卡片间距 24px。"
radius: "色调主卡片与底部抽屉顶角 28px，服饰预览磁贴 20px，导航指示胶囊、天气/场合筛选芯片与主按钮 9999px 全圆角胶囊。"
---

# AI 胶囊衣橱穿搭造型移动应用 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瓷釉浅粉** `#FBF7F4` — 主全视口应用画布背景
- **暖燕麦容器** `#F2E9E2` — 桌面端左侧导航栏、移动端底部标签栏底板与次级色调胶囊
- **纯丝白卡片** `#FFFFFF` — 浮层服饰卡片、穿搭槽位与底部弹出抽屉
- **玫瑰陶土浅底** `#F7DED5` — 激活场合与造型和谐度摘要的富有表现力色调高亮卡
- **鼠尾草雾绿** `#DFEFE5` — 单次穿着成本价值标签、体感天气胶囊与打包完成高亮
- **奶油万寿菊** `#FBF0CE` — 低频单品唤醒横幅与配色点缀容器
- **梅子深咖墨** `#21171B` — 主展示标题、单品名称与满足 WCAG AAA 对比度的正文文字
- **暖梅岩灰** `#625057` — 次级面料标签、穿着次数与辅助说明文字
- **深桑葚紫红** `#6B274F` — 首屏主表现力强调色：激活导航胶囊、「随机换搭」按钮与主悬浮操作钮
- **柿红珊瑚** `#DF5636` — 首屏辅表现力强调色：已记录穿着徽章、激活气温暖环与收藏心标
- **植物青黛** `#1C6E63` — 单次穿着成本效率分与可持续利用率进度条

## 字体排版
- **富有表现力的色调标题与问候语** — Bricolage Grotesque（OFL），字重 500/600/700/800。请自托管字体文件。
- **柔和圆润的应用界面与标签** — DM Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **单次穿着成本数字、气温与统计指标** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：真正的端到端全视口响应式应用壳层（min-h-screen w-full，严禁包裹在居中手机外框中）：移动端（<768px）两侧内边距 16px，并在固定底部标签栏上方预留 84px 安全底距；桌面端（>=1024px）左侧固定 248px 导航栏，右侧展开宽裕的 max-w-[1160px] 流式多栏造型工作台，卡片间距 24px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 定制精细纯代码 SVG 服饰插画，由 GarmentArt.tsx 渲染（14 种具备翻领、明线、口袋、柔光层次与实时 HEX 填色的精致衣物配饰矢量图），搭配自绘 SVG 天气符号与动态 SVG 衣橱色盘轮。零外部图片或图库照片。

## 形状与圆角
- 圆角规范：色调主卡片与底部抽屉顶角 28px，服饰预览磁贴 20px，导航指示胶囊、天气/场合筛选芯片与主按钮 9999px 全圆角胶囊。（规范档位：`full`）

## 动效语言
- 激活导航胶囊高亮、底部抽屉上滑与单品槽位切换采用 240ms cubic-bezier(0.22, 1, 0.36, 1) 弹性缓动。
- 「随机换搭」「今日穿搭 +1」「锁定单品」与打包勾选胶囊具备利落的 scale 0.96 按压反馈。
- 单次穿着成本色轮与打包搭配率进度条拥有顺滑 SVG 描边动画，并在 prefers-reduced-motion 下优雅降级为瞬时状态。

## 品牌语气
温暖、富有表现力、轻盈愉悦且兼顾编辑美感的随身造型搭档，色调克制清晰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ai-wardrobe-outfit-stylist-mobile-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
