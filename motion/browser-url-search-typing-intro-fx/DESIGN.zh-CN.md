---
name: "浏览器搜索栏打字片头动效"
name_en: "Browser URL Search Typing Intro FX"
rounded: "full"
colors:
  frosted_daylight_sky: "#F3F6FB"
  pure_optical_glass: "#FFFFFF"
  daylight_cobalt: "#2563EB"
  atmosphere_azure_bloom: "#DBEAFE"
  lavender_mist_tint: "#EDE9FE"
  obsidian_slate_ink: "#0F172A"
  calm_graphite_body: "#475569"
  slate_dusk_stage: "#0B1120"
typography:
  hero_headline_brand_display: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  search_query_supporting_copy: { family: "Inter", weights: [400, 500, 600] }
  domain_url_timecode_code_mono: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "全视口 100vw x 100dvh 锁定零滚动工作室画布；搜索栏与展开后的首屏构图干净占据 85%+ 视口面积，适配 16:9（默认）、1:1 与 9:16 画幅，桌面端安全边距 >= 24px、移动端 >= 12px，确保在 1440x900 与 390x844 下零裁切。"
radius: "磨砂搜索/网址胶囊与搜索按钮 9999px，展开首屏结果横幅 24px，自动补全建议条 14px，右下角悬浮控制胶囊 9999px，可折叠 Studio 抽屉 16px。"
---

# 浏览器搜索栏打字片头动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **磨砂日光晴空** `#F3F6FB` — 默认通透宁静工作空间画布底色，叠合细腻空气光晕
- **纯净光学玻璃** `#FFFFFF` — 半透明玻璃搜索胶囊、自动补全提示条与展开后的首屏结果卡片表面
- **日光钴蓝强调** `#2563EB` — 主搜索 CTA 按钮底色、闪烁输入光标、点击涟漪与验证徽章强调色
- **晴空湛蓝光晕** `#DBEAFE` — 悬浮搜索胶囊下方的柔和径向环境辉光与展开扩散光环
- **淡紫薄雾微晕** `#EDE9FE` — 次级轻柔氛围光晕，在浅色画布上勾勒精致光学层次
- **深岩板岩墨色** `#0F172A` — 清晰键入查询词、展开的 [HERO_HEADLINE] 与主要界面标签文字
- **宁静石墨正文** `#475569` — 辅助 [HERO_SUBLINE]、域名路径文案与柔和控件图标色
- **暮岩暗夜舞台** `#0B1120` — 深色磨砂工作空间备选背景预设，适配暗色发布宣传视频

## 字体排版
- **首屏主标与品牌展示体** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **搜索查询与正文无衬线** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **域名、时间码与代码等宽体** — JetBrains Mono（OFL），字重 500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100vw x 100dvh 锁定零滚动工作室画布；搜索栏与展开后的首屏构图干净占据 85%+ 视口面积，适配 16:9（默认）、1:1 与 9:16 画幅，桌面端安全边距 >= 24px、移动端 >= 12px，确保在 1440x900 与 390x844 下零裁切。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制的高清 DPR HTML5 Canvas 磨砂光学玻璃 UI 艺术：柔和日光径向氛围光晕、极细建筑校准点阵、多层玻璃胶囊悬浮阴影、镜面高光描边、程序化几何 [BRAND] 标志与纯净定制矢量指针，零外部图片且零商标浏览器或操作系统窗口外壳。

## 形状与圆角
- 圆角规范：磨砂搜索/网址胶囊与搜索按钮 9999px，展开首屏结果横幅 24px，自动补全建议条 14px，右下角悬浮控制胶囊 9999px，可折叠 Studio 抽屉 16px。（规范档位：`full`）

## 动效语言
- 基于 8.0 秒无缝循环的 60fps 确定性 renderAt(t) 时间轴；首次加载从 t = 2.8s 键入后段流畅续播并自然衔接到指针点击与首屏横幅展开（开启 prefers-reduced-motion 时定格在 t = 5.5s）。
- 舞台登场（0.0s 至 0.9s）：磨砂光学玻璃搜索胶囊自 +28px 轻盈上滑并携柔和阻尼弹性缩放（0.90 -> 1.01 -> 1.0）与斜向玻璃镜面扫光。
- 确定性逐字输入（0.9s 至 3.4s）：[SEARCH_QUERY] 携带确定性微节奏偏移逐字键入，伴随闪烁细线光标，并在 45% 进度后浮现域名匹配建议条（[DOMAIN]）。
- 指针滑入与触感点击（3.4s 至 4.35s）：纯净几何箭头指针沿三次贝塞尔轨迹滑向搜索按钮，触发悬停提亮、t = 3.95s 时的 0.94 按下阻尼与 [ACCENT_COLOR] 同心点击涟漪。
- 平滑展开与复位（4.35s 至 7.1s）：径向日光光晕扩散，搜索胶囊上滑停靠为网址栏（https://[DOMAIN]），下方磨砂首屏结果横幅依次展现 [BRAND]、[HERO_HEADLINE] 与 [HERO_SUBLINE]；7.1s 至 8.0s 柔和复位。

## 品牌语气
通透克制的磨砂日光宁静工作空间极简美学——澄澈光学玻璃表面、沉稳钴蓝强调色、精致排版层级与微机械触感打磨。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/browser-url-search-typing-intro-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
