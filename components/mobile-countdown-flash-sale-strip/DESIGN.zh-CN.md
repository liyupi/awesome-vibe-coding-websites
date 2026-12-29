---
name: "移动端限时闪购翻牌倒计时条"
name_en: "Mobile Countdown Flash Sale Strip"
rounded: "full"
colors:
  obsidian_stage: "#090A0E"
  tactical_matte_shell: "#12131A"
  split_flap_slate: "#1B1D28"
  carbon_trim: "#2A2730"
  flare_ember: "#FF5A1F"
  solar_amber: "#FBBF24"
  tactical_emerald: "#22C55E"
  warm_ivory_ink: "#FAF8F5"
  warm_slate_muted: "#9C96A3"
typography:
  strip_header_product_label_claim_deal_cta: { family: "Space Grotesk Variable", weights: [500, 600, 700] }
  split_flap_hh_mm_ss_digits_prices_stock_counters_code_drawer: { family: "JetBrains Mono Variable", weights: [500, 600, 700] }
spacing: "视口居中单舞台弹性画布（min-h-[100dvh]，390px 移动端 px-4 py-6，1440px 桌面端 p-8），严格 0px 水平溢出。闪购横条限宽 max-w-[432px] w-full，内边距 20px，顶栏、3D 翻牌计时块、库存进度条与价格/CTA 底部保持利落的 16px 垂直节奏。"
radius: "外框机身 26px（rounded-[26px]），翻牌数字卡 12px 并在中部留有 1px 铰链折痕，折扣与直播徽标全胶囊圆角（9999px），库存进度轨道全胶囊圆角（9999px），抢购按钮 16px，角落 Controls/Code 胶囊全胶囊圆角（9999px）。"
---

# 移动端限时闪购翻牌倒计时条 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **曜石舞台黑** `#090A0E` — 纯净零装饰暗黑陈列舞台背景
- **战术哑光壳** `#12131A` — 主闪购横条机身底面，带细腻暖调斜面边框
- **翻牌页岩灰** `#1B1D28` — 3D 铰链倒计时数字卡的上下半页表面
- **碳灰细边** `#2A2730` — 1px 精密发丝边框与微凹进度条底槽
- **炽焰脉冲橙** `#FF5A1F` — 核心战术紧迫感强调色，用于「立即抢购」按钮、直播圆点与进度条起始色
- **日耀琥珀金** `#FBBF24` — 温暖人文次级高亮，用于折扣标签、进度条高光与火焰微光
- **战术翡翠绿** `#22C55E` — 即时抢购成功确认闪光与实时脉动强调
- **暖象牙白** `#FAF8F5` — 核心倒计时数字、闪购特惠价与高对比度标签文字
- **暖岩次灰** `#9C96A3` — 单位标注（HRS/MIN/SEC）、划线原价与次级元数据

## 字体排版
- **横条顶栏、商品标题与抢购按钮** — Space Grotesk Variable（OFL），字重 500/600/700。请自托管字体文件。
- **翻牌 HH:MM:SS 数字、价格、库存计数与代码抽屉** — JetBrains Mono Variable（OFL），字重 500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：视口居中单舞台弹性画布（min-h-[100dvh]，390px 移动端 px-4 py-6，1440px 桌面端 p-8），严格 0px 水平溢出。闪购横条限宽 max-w-[432px] w-full，内边距 20px，顶栏、3D 翻牌计时块、库存进度条与价格/CTA 底部保持利落的 16px 垂直节奏。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的机械翻牌卡片与中轴铰链几何结构、径向炽焰边光、动态渐变进度条与锐利 Lucide 矢量图标，零位图与零外部链接。

## 形状与圆角
- 圆角规范：外框机身 26px（rounded-[26px]），翻牌数字卡 12px 并在中部留有 1px 铰链折痕，折扣与直播徽标全胶囊圆角（9999px），库存进度轨道全胶囊圆角（9999px），抢购按钮 16px，角落 Controls/Code 胶囊全胶囊圆角（9999px）。（规范档位：`full`）

## 动效语言
- HH:MM:SS 倒计时中每个发生变化的数字执行干脆的 3D 机械翻牌折叠动画（perspective 520px，上半页 150ms 内 rotateX 0 -> -90deg，下半页 170ms 弹簧 rotateX 90deg -> 0），铰链处伴随细腻高光投影
- 已抢库存进度条通过 Motion 弹簧（stiffness 260、damping 28）顺滑推进，叠加 2.6s 连续斜向扫光，末端火焰图标徽标呈柔和呼吸微光
- 点击「立即抢购」时按钮瞬压（scale 0.96），向外扩散炽焰脉冲橙（#FF5A1F）光环（scale 1 -> 1.28、opacity 0.6 -> 0、420ms），浮升 16px 的 +1 claimed 微提示并让实时买家数字平滑上滚
- 进入最后 60 秒时，倒计时卡片边框叠加 1000ms 节奏的炽焰脉冲橙紧迫感呼吸高亮
- 全部动效严格遵循 prefers-reduced-motion，在减弱动效偏好下关闭 3D 翻转、扫光与脉冲环，保留利落即时的数字与进度更新

## 品牌语气
紧迫而不失精致、富有机械感、暖调战术风、充满动能且利落干脆。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-countdown-flash-sale-strip · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
