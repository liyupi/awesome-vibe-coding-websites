---
name: "动感降价促销冲击动效"
name_en: "Kinetic Price Drop Discount Slam FX"
rounded: "full"
colors:
  void_obsidian: "#07090E"
  carbon_card_chassis: "#111520"
  recessed_slate_well: "#1A2030"
  precision_grid_hairline: "#263044"
  volt_acid_surge: "#B6FF3B"
  laser_coral_slash: "#FF4D6D"
  electric_sky_spark: "#38BDF8"
  solar_amber_burst: "#FFB703"
  pure_signal_white: "#F8FAFC"
  muted_telemetry_slate: "#94A3B8"
typography:
  oversized_offer_price_original_price_hero_brand_title: { family: "Space Grotesk Variable", weights: [600, 700] }
  promo_subline_perk_chips_studio_drawer_ui: { family: "Inter Variable", weights: [400, 500, 600] }
  discount_badge_tabular_numbers_timecode_code_snippets: { family: "JetBrains Mono Variable", weights: [500, 600, 700] }
spacing: "全视口 100vw x 100dvh 锁定零滚动陈列画布（h-[100dvh] w-screen overflow-hidden flex items-center justify-center）。优惠卡舞台在 16:9（桌面默认）、1:1 与 9:16（窄屏移动端 <= 640px 自动适配竖屏构图）下均占据 85%+ 视口面积，桌面端保持 >= 24px 安全边距、移动端保持 >= 14px 安全边距，并在底部为右下角控制胶囊预留清晰呼吸空间，确保在 390x844 移动端与 1440x900 桌面端绝无徽章、价格或按钮重叠。"
radius: "主优惠卡片容器 28px，[OFFER_BADGE] 悬浮胶囊、CTA 副标胶囊与右下角控制胶囊全圆角（9999px），Studio 弹出抽屉 18px。"
---

# 动感降价促销冲击动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **虚空玄黑** `#07090E` — 默认暗黑陈列舞台底色，令电光伏特冲击波与高亮排版鲜明跃出
- **碳黑卡身** `#111520` — 悬浮暗黑切角主优惠卡片表面，配细腻斜向镜面扫光
- **凹陷板岩** `#1A2030` — 精致内层价格托槽胶囊、权益微芯片底面与暗黑工作台控制按钮
- **精密网格线** `#263044` — 1px 精密切边描边、淡雅舞台坐标网格线与卡片边缘斜角
- **伏特酸绿** `#B6FF3B` — 默认 [ACCENT_COLOR]，驱动砸落优惠价辉光、扩散冲击波环与促销徽章
- **激光珊瑚** `#FF4D6D` — 高能量斜向划斩激光束，利落切过原价并迸射拖尾火星
- **电光天蓝** `#38BDF8` — 辅助俏皮几何彩屑火花色与可选强调色预设
- **炽阳琥珀** `#FFB703` — 辅助暖调几何爆发粒子色与可选强调色预设
- **纯净信号白** `#F8FAFC` — 高对比度产品标题、超大砸落优惠价填充与清晰激活文字
- **遥测冷灰** `#94A3B8` — 退让原价文本、精炼权益副标与时间码读数

## 字体排版
- **超大优惠价、原价与主产品标题** — Space Grotesk Variable（OFL），字重 600/700。请自托管字体文件。
- **促销副标、权益标签与 Studio 抽屉界面** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。
- **折扣徽章、等宽数字、时间码与代码片段** — JetBrains Mono Variable（OFL），字重 500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100vw x 100dvh 锁定零滚动陈列画布（h-[100dvh] w-screen overflow-hidden flex items-center justify-center）。优惠卡舞台在 16:9（桌面默认）、1:1 与 9:16（窄屏移动端 <= 640px 自动适配竖屏构图）下均占据 85%+ 视口面积，桌面端保持 >= 24px 安全边距、移动端保持 >= 14px 安全边距，并在底部为右下角控制胶囊预留清晰呼吸空间，确保在 390x844 移动端与 1440x900 桌面端绝无徽章、价格或按钮重叠。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高分屏 HTML5 Canvas 2D 动效图形：精密径向伏特网格、带多层投影与扫光高光的切角碳黑优惠卡、发光激光珊瑚斜斩光束、双层扩散同心冲击波光晕、确定性多形态俏皮几何火花粒子、利落胶囊徽章与锐利等宽数字排版。零位图、零外部链接。

## 形状与圆角
- 圆角规范：主优惠卡片容器 28px，[OFFER_BADGE] 悬浮胶囊、CTA 副标胶囊与右下角控制胶囊全圆角（9999px），Studio 弹出抽屉 18px。（规范档位：`full`）

## 动效语言
- 确定性 60fps renderAt(ctx, width, height, tSeconds, config) 时间轴按 6.0 秒无缝循环，并同步暴露于 window.__VF_RENDER_AT__(t)。页面初次加载直接从 t = 1.45s 顺畅起播（优惠价刚刚震撼落定，发光冲击波环、已划斩原价与四散火花瞬间呈现在首屏），同时 t = 0.0s–0.4s 阶段亦已呈现明亮清晰的优惠卡、产品标题与原价构图，确保 t = 0.4s–0.8s 任意时刻截图始终高光可读（绝不黑屏或过暗）。当开启 prefers-reduced-motion 时，静态呈现 t = 2.1s 完整画面。
- 开场高亮成画（0.0s 至 0.45s）：切角碳黑优惠卡、电光伏特地平线微光、[BRAND] 标题与醒目 [ORIGINAL_PRICE] 开场即清晰就位并以紧致弹性微幅定格（0.94 -> 1.0），确保 t = 0.4s 主画面一目了然。
- 动态斜向激光划斩（0.45s 至 0.90s）：一束炽亮激光珊瑚（#FF4D6D）斜向光束自左下向右上方飞速斩断 [ORIGINAL_PRICE]，沿途迸射 14 颗确定性高光拖尾火星，同时被斩断的原价利落缩放并退入左上角徽章位。
- 弹性降价砸落与冲击波爆发（0.90s 至 1.55s）：超大 [OFFER_PRICE] 自纵深疾速砸落并伴随清脆弹性过冲（scale 1.65 -> 0.92 -> 1.04 -> 1.0）与 4px 阻尼镜头微震，引爆双层向外扩散的 [ACCENT_COLOR] 同心冲击波环与 24 颗确定性放射几何火花（菱形、胶囊、圆点），同时将 [OFFER_BADGE] 胶囊弹出锁定于优惠价上方，并在手势解锁音效后奏响重击低音与清亮和弦。
- 高光定格巡游与循环衔接（1.55s 至 6.0s）：斜向全息镜面扫光两次优雅掠过碳黑卡片表面，电光边框轻柔呼吸、几何火花轻盈漂浮；5.45s 至 6.0s 各元素利落收束至平滑循环接缝并无缝回跳至 t = 0.0s。

## 品牌语气
灵动俏皮的动能张力融合电光伏特暗黑精密质感：醒目超大等宽价格、利落曜黑卡片反光、高对比霓虹酸绿与珊瑚红光束爆发，零冗余干扰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/kinetic-price-drop-discount-slam-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
