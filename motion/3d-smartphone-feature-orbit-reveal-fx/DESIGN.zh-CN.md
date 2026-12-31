---
name: "3D 智能手机卖点环绕揭示动效"
name_en: "3D Smartphone Feature Orbit Reveal FX"
rounded: "full"
colors:
  deep_studio_obsidian: "#07090E"
  anodized_graphite_stage: "#111622"
  glacier_optical_cyan: "#38BDF8"
  brushed_champagne_titanium: "#E8C99B"
  frosted_glass_ink: "#F8FAFC"
  silver_telemetry_mist: "#94A3B8"
  translucent_slate_glass: "#161E2E"
  deep_chassis_carbon: "#0B101B"
typography:
  kinetic_caption_headline_feature_metric_numerals: { family: "Space Grotesk Variable", weights: [500, 600, 700] }
  feature_card_titles_micro_descriptions_controls_ui: { family: "Inter Variable", weights: [400, 500, 600] }
  brand_kicker_spec_tags_timecode_code_export: { family: "JetBrains Mono Variable", weights: [500, 600] }
spacing: "全视口锁定零滚动影棚画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`），居中严格锁定 16:9 或 9:16 比例并与右下角控制胶囊保持 `>= 76px` 安全间距。16:9 横屏下主标题居顶部 8%-20%、3D 机身居中于 24%-88%、三张磨砂玻璃卖点卡片分布于左上/中右/左下外侧通道并保持 `>= 24px` 净空；9:16 竖屏下标题居顶部 7%-19%、3D 机身居 23%-66%、三张卖点徽章卡片错落排布于 69%-91%，全程零重叠。"
radius: "3D 钛金属玻璃机身 26px 比例圆角，磨砂玻璃卖点卡片 14px 倒角配 1px 高光边框，悬浮播放胶囊 9999px 全圆角，展开抽屉 16px 圆角。"
---

# 3D 智能手机卖点环绕揭示动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深邃影棚黑曜石** `#07090E` — 默认零边框暗房舞台底色，为钛金属倒角轮廓光与磨砂玻璃卡片提供强烈电影级反差
- **阳极石墨舞台** `#111622` — 可选深金属质感影棚舞台预设以及悬浮玻璃抽屉面板底色
- **冰川光学青** `#38BDF8` — 默认 [ACCENT_COLOR]，点亮 OLED 屏幕谐波网格、边缘镜面扫光与卖点引线锚点
- **拉丝香槟钛金** `#E8C99B` — 辅助暖调金属硬件高光，沿 3D 挤出钛金属边框斜面游走反射
- **磨砂玻璃纯白** `#F8FAFC` — 高对比度主字色，用于动态主标题与醒目的特性指标大号数字
- **银灰遥测雾** `#94A3B8` — 用于品牌眉标、卖点卡片精炼说明、细线引线描边与紧凑胶囊时间码
- **半透岩灰玻璃** `#161E2E` — 半透明磨砂玻璃卖点卡片本体，叠加清晰发光的顶部高光描边
- **深邃机身碳黑** `#0B101B` — 位于动态斜向扫光反光层之下的内嵌无品牌 OLED 玻璃面板

## 字体排版
- **动态主标题与特性指标数字** — Space Grotesk Variable（OFL），字重 500/600/700。请自托管字体文件。
- **特性卡片标题、精炼说明与控制面板界面** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。
- **品牌眉标、规格标签、时间码与代码导出** — JetBrains Mono Variable（OFL），字重 500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口锁定零滚动影棚画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`），居中严格锁定 16:9 或 9:16 比例并与右下角控制胶囊保持 `>= 76px` 安全间距。16:9 横屏下主标题居顶部 8%-20%、3D 机身居中于 24%-88%、三张磨砂玻璃卖点卡片分布于左上/中右/左下外侧通道并保持 `>= 24px` 净空；9:16 竖屏下标题居顶部 7%-19%、3D 机身居 23%-66%、三张卖点徽章卡片错落排布于 69%-91%，全程零重叠。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 透视 3D 硬件绘制：倒角拉丝钛金属玻璃机身、多层挤出金属边框明暗、动态斜向镜面扫光、发光无品牌 OLED 谐波界面、柔和地面影棚反光、三张磨砂玻璃视差卖点卡片与克制的确定性散景微光，零外部图片与品牌 Logo。

## 形状与圆角
- 圆角规范：3D 钛金属玻璃机身 26px 比例圆角，磨砂玻璃卖点卡片 14px 倒角配 1px 高光边框，悬浮播放胶囊 9999px 全圆角，展开抽屉 16px 圆角。（规范档位：`full`）

## 动效语言
- 确定性 60fps renderAt(ctx, width, height, tSeconds, config) 6.0 秒无缝循环，同步挂载 window.__VF_RENDER_AT__(t)。默认实时起播与 prefers-reduced-motion 均直接定格/启于 t = 1.80s 高光峰值帧（3D 机身呈 3/4 轮廓光角、斜向扫光掠过玻璃、三张卖点卡片 100% 清晰展现）。
- 阶段 1（t = 0.00s 至 1.15s — 轮廓光环绕切入与镜面扫光）：机身自 -32deg 平滑旋至 -16deg（俯仰 +8deg -> +5deg），香槟钛金轮廓高光与冰川青斜向扫光划过面板，三张磨砂玻璃卡片按 cubic-bezier(0.22, 1, 0.36, 1) 视差向外分离并拉出细线引线。
- 阶段 2（t = 1.15s 至 4.65s — 高光主秀环绕与轻盈视差悬浮）：机身连续慢动作偏航巡游（-16deg -> +18deg -> +6deg），侧边金属反光带同步流动，三张卖点卡片保持 100% 清晰度伴随轻柔景深微悬浮（+/- 6px 水平、+/- 4px 垂直），KPI 数值全程恒定。
- 阶段 3（t = 4.65s 至 6.00s — 无缝环绕复位）：机身伴随暖金轮廓闪光从 +6deg 回旋至 -32deg，三张卡片轻柔内收且不消失为空白黑屏，精准衔接 t = 6.00s === 0.00s。

## 品牌语气
电影级工业设计发布会视觉：深邃影棚黑曜石对比度、拉丝香槟钛金属精密质感、折射感磨砂玻璃视差景深、冷冽冰川青光学高光与克制的瑞士技术排版。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-smartphone-feature-orbit-reveal-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
