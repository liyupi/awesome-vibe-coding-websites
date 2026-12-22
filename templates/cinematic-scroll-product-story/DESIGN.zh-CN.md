---
name: "电影感滚动产品故事"
name_en: "Cinematic Scroll Product Story"
colors:
  night: "#0A0B0D"
  charcoal: "#16181C"
  ash: "#24272D"
  bone: "#ECE6DC"
  haze: "#9A958C"
  dusk: "#E8894A"
  ember: "#B8532A"
  volt: "#C8FF2E"
  letterbox: "#000000"
typography:
  display_h1_h2_the_wordmark_spec_numbers_price_buttons_always_uppercase_condensed_tight_line_height: { family: "Barlow Condensed", weights: [600, 800] }
  text_lead_captions_body_faq_panel_copy: { family: "Manrope", weights: [400, 500, 600] }
  mono_eyebrows_scene_labels_timecode_stat_labels_rail_labels_uppercase_letter_spacing_0_18_0_24em: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "8px 基准单位。容器最大宽 1320px，桌面端左右内边距 48px、平板 32px、640px 以下 20px，12 列网格，列距 32px。电影舞台内部元素位于上下黑边（各 clamp(44px, 9vh, 96px)）之间及 120px 字幕带上方。常规区块垂直内边距 120px（640px 以下 80px）。参数数字、单位与标签紧凑组合，数字与标签间距 4px。"
radius: "电影场景与图像为直角（0）。细节注释卡片 16px，预订展示台与面板 24px。按钮与色板为胶囊或正圆（999px）。焦点环为 2px Volt 轮廓配 3px 偏移。"
---

# 电影感滚动产品故事 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暗夜黑** `#0A0B0D` — 页面与舞台背景，Volt 按钮上的文字色。
- **炭灰** `#16181C` — 预订展示台与面板、细节注释卡片、折叠面板表面色。
- **灰烬** `#24272D` — 页脚巨型字标、未激活轨道、微弱填充。
- **骨白** `#ECE6DC` — 标题、正文、字幕、图标、已选尺码填充色；6–18% 透明度用于细线、等高线与轨道。
- **薄雾灰** `#9A958C` — 次级文本、等宽标签、时间码、常见问题解答文字。
- **暮霞橙** `#E8894A` — 暖色高光：场景标签、晚霞光晕、光轨。严禁用于数字或 CTA。
- **余烬红橙** `#B8532A` — 场景底部与产品背后的深暖光晕。
- **伏特荧光绿** `#C8FF2E` — 唯一电光强调色，仅用于核心参数数字、进度填充（顶栏、路线、视角标尺、爬坡圆点）、价格与 CTA。
- **宽银幕黑** `#000000` — 顶部与底部电影画幅黑边。

## 字体排版
- **展示字体：H1、H2、字标、参数数字、售价、按钮——始终大写、窄体、紧凑行高** — Barlow Condensed（OFL），字重 600/800。请自托管字体文件。
- **正文字体：导语、字幕、正文、常见问题、面板文案** — Manrope（OFL），字重 400/500/600。请自托管字体文件。
- **等宽字体：眉标、场景标签、时间码、统计标签、标尺标签（大写，字距 0.18–0.24em）** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。容器最大宽 1320px，桌面端左右内边距 48px、平板 32px、640px 以下 20px，12 列网格，列距 32px。电影舞台内部元素位于上下黑边（各 clamp(44px, 9vh, 96px)）之间及 120px 字幕带上方。常规区块垂直内边距 120px（640px 以下 80px）。参数数字、单位与标签紧凑组合，数字与标签间距 4px。
- 圆角：电影场景与图像为直角（0）。细节注释卡片 16px，预订展示台与面板 24px。按钮与色板为胶囊或正圆（999px）。焦点环为 2px Volt 轮廓配 3px 偏移。

## 动效语言
- 单条 GSAP 主时间轴由 ScrollTrigger（scrub 0.8）在 1380 单位内驱动并钉住舞台，统一编排交叉叠化、视差图层、路线绘制、爬坡圆点与多视角切换。
- 场景交叉叠化重叠 40 单位：入场 autoAlpha 0 → 1 且 scale 1.04 → 1，退场至 0 与 0.98。
- 三层视差纵深：背景层位移最小（yPercent -6，scale 1.15 → 1.05），中景 -14，前景 -28 或更快。
- 字幕按每字 32ms 逐字打出并带闪烁方块光标，停留 1.6s，回滚重入场景时重新播放。
- 核心参数数字在场景激活时用 1.4s（power2.out）从 0 跳升至目标值，离开后复位。
- Lenis 平滑滚动（lerp 0.1）绑定至 ScrollTrigger 与 GSAP ticker。
- prefers-reduced-motion：禁用 Lenis、钉屏、打字机与数字计数——所有场景静态纵向堆叠并直接展示终值。

## 视觉与图像风格
暗调电影感：两张黄昏电影剧照（山脊公路、雨夜湿街）与四张同一台余烬橙单车在近黑背景与琥珀轮廓光下的棚拍图，出自同一套生成素材。其余由代码绘制（晚霞、山脊、雨丝、等高线地图、路线、海拔剖面、光轨、颗粒）。骑手均为远景无面孔剪影；画面无文字或标志。

## 品牌语气
电影质感、克制、笃定。使用电影字幕般的短句陈述与具体的时间、里程数字，不用感叹号，拒绝营销热词。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/cinematic-scroll-product-story · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
