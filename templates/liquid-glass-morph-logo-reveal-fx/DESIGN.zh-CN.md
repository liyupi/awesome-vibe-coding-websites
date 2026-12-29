---
name: "液态玻璃融聚标志揭示动效"
name_en: "Liquid Glass Morph Logo Reveal FX"
rounded: "full"
colors:
  obsidian_mirror_stage: "#05070D"
  smoked_mercury_core: "#0E1422"
  liquid_aurora_cyan: "#38BDF8"
  prismatic_orchid_violet: "#C084FC"
  iridescent_mint_sheen: "#6EE7B7"
  pure_specular_mercury: "#FFFFFF"
  porcelain_brand_ink: "#F8FAFC"
  liquid_silver_subtitle: "#94A3B8"
  warm_frosted_ivory: "#F4F5F8"
typography:
  sculpted_brand_wordmark_engraved_glass_monogram: { family: "Syne Variable", weights: [600, 700] }
  brand_subtitle_tagline_studio_drawer_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  timecode_scrubber_web_hyperframes_remotion_code_tabs: { family: "JetBrains Mono Variable", weights: [500, 600] }
spacing: "全视口锁定零滚动展台画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-4 pb-20 sm:p-8 sm:pb-24`）。液态玻璃徽章与品牌字标锁组在右下角控制胶囊上方的安全区域内严格水平与垂直光学居中，上下净空均衡对等（顶部留白 >= 40px，底部距控制胶囊 >= 72px）。窄视口（< 600px）采用竖屏感知自适应缩放，确保在 390x844 移动端液态玻璃徽章依然饱满有力（直径约 170px）、`[BRAND]` 字号保持 >= 32px 且左右安全边距充裕，零拥挤感。"
radius: "有机丝滑融球液态玻璃轮廓凝聚为连续超椭圆/多面棱镜容器、9999px 晶亮微露珠与紧凑右下角磨砂胶囊，16px 向上弹出 Studio 抽屉。"
---

# 液态玻璃融聚标志揭示动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜镜面展台** `#05070D` — 默认深邃暗夜极光展台画布，最大化晶亮水银玻璃对比度与地面焦散微光
- **烟熏水银核心** `#0E1422` — 半透明暗色折射玻璃内核，营造液态玻璃球真实的内部全反射景深
- **液态极光天青** `#38BDF8` — 默认 [TINT_PRIMARY]，驱动主菲涅尔边缘色散、焦散回光与扫光前沿
- **棱镜兰紫辉** `#C084FC` — 默认 [TINT_SECONDARY]，驱动次级光谱边缘色散与柔和极光环境辉光
- **虹彩薄荷微光** `#6EE7B7` — 斜向掠过玻璃焦散高光带中的细腻第三级虹彩过渡色
- **纯晶镜面水银** `#FFFFFF` — 锐利凸面玻璃穹顶月牙高光、锋利扫光核心与通透镌刻徽记高光
- **瓷白品牌主墨** `#F8FAFC` — 高对比 `[BRAND]` 展示字标与利落右下角浮动控件图标
- **液银辅灰** `#94A3B8` — 宽字距 `[TAGLINE]` 副标、等宽时间码与 Studio 抽屉辅助标签
- **暖调磨砂象牙** `#F4F5F8` — 除黑曜暗黑与透明 Alpha 外的可选明亮画廊展台底色预设

## 字体排版
- **雕塑感品牌字标与玻璃镌刻徽记** — Syne Variable（OFL），字重 600/700。请自托管字体文件。
- **品牌副标说明与 Studio 抽屉控件** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。
- **时间轴滑块时间码与 Web / HyperFrames / Remotion 代码标签页** — JetBrains Mono Variable（OFL），字重 500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口锁定零滚动展台画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-4 pb-20 sm:p-8 sm:pb-24`）。液态玻璃徽章与品牌字标锁组在右下角控制胶囊上方的安全区域内严格水平与垂直光学居中，上下净空均衡对等（顶部留白 >= 40px，底部距控制胶囊 >= 72px）。窄视口（< 600px）采用竖屏感知自适应缩放，确保在 390x844 移动端液态玻璃徽章依然饱满有力（直径约 170px）、`[BRAND]` 字号保持 >= 32px 且左右安全边距充裕，零拥挤感。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高清 HTML5 Canvas 2D 液态玻璃融球光学画面：解析标量场 smooth-min 融球求解器配逐像素拟真 3D 穹顶法线、菲涅尔青紫光学色散边缘、深色内部全反射环、镜面穹顶月牙高光、矢量镌刻几何徽章环与首字母、斜向光谱扫光带、环绕折射微露珠，以及柔和地面折射焦散光晕（透明 Alpha 模式下自动干净隐藏）。零外部图片。

## 形状与圆角
- 圆角规范：有机丝滑融球液态玻璃轮廓凝聚为连续超椭圆/多面棱镜容器、9999px 晶亮微露珠与紧凑右下角磨砂胶囊，16px 向上弹出 Studio 抽屉。（规范档位：`full`）

## 动效语言
- 确定性 60fps renderAt(ctx, width, height, tSeconds, config) 无缝 6.0 秒液态玻璃标志片头循环并挂载至 window.__VF_RENDER_AT__(t)。初始实时页面打开即停留在 t = 1.05s（完全凝聚的折射水银玻璃徽章与锐利 `[BRAND]` + `[TAGLINE]` 锁组正迎向斜向光谱高光掠过），首屏画面即刻醒目精致。在 t = 0.0s..0.85s 区间内，六颗晶亮折射水银玻璃液珠——自 t = 0.0s 起即清晰发光并由柔和液态表面张力颈部相连、于 t = 0.40s 强烈向心融聚（零空白开场！）——平滑凝聚成中央雕塑感玻璃容器，同时 `[MONOGRAM]`、`[BRAND]` 与 `[TAGLINE]` 于 t = 0.85s 彻底清晰锐利可读。启用 prefers-reduced-motion 时静态定格于 t = 1.05s。
- 斜向光谱镜面扫光（`t = 0.82s..1.85s` 及 `t = 3.25s..4.15s` 轻柔二次掠过）：一条锋利分层光学光泽（`#38BDF8` -> `#FFFFFF` -> `#C084FC`）斜向滑过已凝聚的玻璃容器并在右上倒角点亮锐利星芒，同时极低振幅谐波表面张力微颤令液态弯月面在停留段（`t = 0.85s..4.85s`）始终鲜活灵动。
- 弹性无缝液滴复散（`t = 4.85s..6.0s`）：表面张力轻柔舒展并将 6 颗晶亮水银液珠微幅外绽（约徽章半径的 `18-24%`，始终居中发光位于安全框内），字标柔和淡收并于 `t = 5.75s..6.0s = 0.0s` 顺滑折返速率，使循环接缝光学连贯、零黑屏零空帧。

## 品牌语气
流光液态水银暗夜极光气质：黑曜丝绒深邃景深、丝滑熔融玻璃表面张力、青紫菲涅尔光谱色散，以及从容克制的光学极简美学。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/liquid-glass-morph-logo-reveal-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
