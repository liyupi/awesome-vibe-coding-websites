---
name: "音乐节网站"
name_en: "Music Festival Website"
colors:
  ink: "#12072B"
  raised: "#1F0F45"
  line: "#3B2470"
  flare: "#FF2D55"
  tangerine: "#FF6A13"
  sun: "#FFC800"
  volt: "#19F5C1"
  paper: "#FFF6E5"
  haze: "#C9BEE8"
  lake: "#2438C9"
  sunset_gradient: "linear-gradient(100deg, #FFC800 0%, #FF6A13 45%, #FF2D55 100%)"
typography:
  display_hero_headline_act_names_section_headings_prices_map_labels_uppercase_line_height_0_92_letter_spacing_0_005em: { family: "Anton", weights: [400] }
  text_body_buttons_table_cells_16px_base_line_height_1_55: { family: "Instrument Sans Variable", weights: [400, 500, 600, 700] }
  mono_times_stages_dates_small_uppercase_labels_at_12_to_13px_with_0_06em_tracking: { family: "DM Mono", weights: [400, 500] }
spacing: "8px 基础网格。桌面端左右边距 32px，移动端 16px。区块上下内边距桌面端 96px，移动端 64px。内容近似全宽排布，上限 1600px，呈现张贴海报感而非窄居中栏。高密度信息行距 8 至 12px。"
radius: "所有区块、照片、面板与表格均为 0 圆角；仅按钮、标签页与图例胶囊使用 9999px 全圆角。"
---

# 音乐节网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深紫墨 Ink** `#12072B` — 页面背景、深紫墨底色，以及日落渐变、暖阳黄与电光青表面上的文字色
- **抬升紫 Raised** `#1F0F45` — 面板、表格斑马行、场地图地面底色
- **细线紫 Line** `#3B2470` — 1px 边框、地图等高线、未激活进度条轨道
- **炽焰红 Flare** `#FF2D55` — 日落渐变炽热端、地图舞台区、周五主色调
- **橘橙色 Tangerine** `#FF6A13` — 日落渐变中段、美食区、日程表点缀、周六主色调
- **暖阳黄 Sun** `#FFC800` — 日落渐变明亮端、通栏日程表区块背景、第二梯队艺人名、露营区
- **电光青 Volt** `#19F5C1` — 唯一的电光强调色：播放按钮、激活筛选标签、选中态、焦点环、补水区、周日主色调
- **纸白 Paper** `#FFF6E5` — 深紫墨底上的主文字色、急救区
- **雾紫 Haze** `#C9BEE8` — 深紫墨底上的次级文字与元信息
- **湖蓝 Lake** `#2438C9` — 仅用于场地图中的湖泊
- **日落渐变 Sunset gradient** `linear-gradient(100deg, #FFC800 0%, #FF6A13 45%, #FF2D55 100%)` — 首屏大标题填充、跑马灯横幅、主购票按钮、压轴艺人名、收尾横幅。其上文字一律使用深紫墨 Ink

## 字体排版
- **展示字：首屏主标题、艺人名、区块标题、价格、地图标注。全大写，行高 0.92，字距 0.005em** — Anton（OFL），字重 400。请自托管字体文件。
- **正文字：正文、按钮、表格单元格。基准 16px，行高 1.55** — Instrument Sans Variable（OFL），字重 400/500/600/700。请自托管字体文件。
- **等宽字：时间、舞台、日期、12 至 13px 小号大写标签配 0.06em 字距** — DM Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：8px 基础网格。桌面端左右边距 32px，移动端 16px。区块上下内边距桌面端 96px，移动端 64px。内容近似全宽排布，上限 1600px，呈现张贴海报感而非窄居中栏。高密度信息行距 8 至 12px。
- 圆角：所有区块、照片、面板与表格均为 0 圆角；仅按钮、标签页与图例胶囊使用 9999px 全圆角。

## 动效语言
- 加载幕布扫过：全视口日落渐变幕布以顶部为原点，在 0.7s 内按 power4.inOut 将 scaleY 从 1 收缩至 0，完成后移除；全程不拦截指针事件。
- GSAP ScrollTrigger 滚动显影：带 data-reveal 的元素在 0.6s 内按 power3.out 从 y 28、opacity 0.2 过渡至终态，仅触发一次，错峰 0.05s。内容绝不可初始完全透明，以保证静态截图清晰可读。
- 跑马灯：复制双轨道执行 CSS translateX 从 0 至 -50%，28s 匀速无限循环，悬停暂停。
- 阵容筛选：GSAP Flip，0.6s power3.inOut，错峰 0.012s。离场艺人名淡出并缩放至 0.8；入场艺人名从 0.8 淡入。
- 场地图：加载时路径在 1.2s 内以 stroke-dashoffset 逐笔绘出，各区域以 back.out(1.6) 弹出，错峰 0.04s。
- 票价计算器汇总金额使用 GSAP 数值补间在 0.35s 内滚动至新数值。
- prefers-reduced-motion：取消加载幕布与滚动显影，跑马灯静止，Flip 替换为即时切换，地图直接完整呈现，首屏待机画布仅渲染一帧静图。访客点击播放后柱状条仍随音频跳动，但日轮脉动与火星粒子保持关闭。

## 视觉与图像风格
统一拍摄风格：黄金时刻下的暖调 35mm 纪实胶片摄影，高饱和橘红与品红天空、轻薄薄雾与细腻颗粒。全景画面不出现可辨认人脸，表演者逆光剪影且面部处于阴影中。艺人照片以双色调呈现：CSS grayscale(1) contrast(1.15) 叠加 mix-blend-mode: multiply 的日期色层（周五 Flare、周六 Tangerine、周日 Volt），并按艺人循环切换 object-position 为 20%、50%、80%，让三张摄影图呈现出丰富变化。图标来自 Lucide，场地图完全由代码绘制。

## 品牌语气
热烈、温暖、具体且带点幽默感，就像主办方亲手写就的海报。句子短促有力，给出真实落地信息，绝不官腔套话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/music-festival-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
