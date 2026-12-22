---
name: "移动端漫画条漫阅读器应用"
name_en: "Mobile Comic Webtoon Reader App"
colors:
  ink_black: "#0E1014"
  surface_panel: "#171A21"
  newsprint_warm: "#F4EFE6"
  paper_text: "#F3F4F6"
  vermilion_accent: "#EF5B3C"
  cyan_rim: "#38BDF8"
typography:
  series_titles_chapter_headers_dramatic_comic_display: { family: "Space Grotesk", weights: [600, 700] }
  speech_bubbles_synopses_reader_comments: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  episode_numbers_ep_01_scroll_auto_scroll_speed: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "无边框移动优先 PWA，在 390x844 移动端全屏无边铺满，在 1440x900 桌面端以 max-w-[440px] 居中呈现（绝无假 iPhone 边框/刘海）；「发现/书架」视图配清爽的 60px 底部导航栏，「剧集阅读器」内为全屏轻触显隐控制栏。"
radius: "连载缩略图与评论抽屉采用 10px 圆角，漫画分镜框采用利落的 2px-4px 圆角。"
---

# 移动端漫画条漫阅读器应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **午夜墨黑** `#0E1014` — 默认午夜墨色沉浸式漫画画布
- **浮层面板** `#171A21` — 抬升的连载卡片、底部导航栏与 HUD 浮层面板
- **暖调新闻纸** `#F4EFE6` — 可选的暖调新闻纸日间阅读模式
- **纸白文字** `#F3F4F6` — 深色模式下的高对比度主文字排版
- **朱红强调** `#EF5B3C` — 当前话数徽章、点赞红心与阅读进度条
- **青蓝轮廓光** `#38BDF8` — SVG 漫画画作中的科幻氛围高光

## 字体排版
- **作品标题、章节抬头与戏剧化漫画展示字** — Space Grotesk（OFL），字重 600/700。请自托管字体文件。
- **对话气泡、剧情简介与读者评论** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **话数编号（EP.01）、滚动百分比与自动滚动倍速** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：无边框移动优先 PWA，在 390x844 移动端全屏无边铺满，在 1440x900 桌面端以 max-w-[440px] 居中呈现（绝无假 iPhone 边框/刘海）；「发现/书架」视图配清爽的 60px 底部导航栏，「剧集阅读器」内为全屏轻触显隐控制栏。
- 圆角：连载缩略图与评论抽屉采用 10px 圆角，漫画分镜框采用利落的 2px-4px 圆角。

## 动效语言
- 轻触画面即可平滑隐藏/唤出半透明顶部与底部阅读器 HUD
- 可选基于 requestAnimationFrame 的自动滚动巡航模式（关闭 / 0.5x / 1x / 2x），支持随时手动暂停
- 竖屏条漫滚动时伴随细腻的点赞心形弹跳与进度条实时追踪

## 视觉与图像风格
风格鲜明、层次丰富的原创多格 SVG 图像小说画作（层叠暮色天际线、细密雨丝、发光列车车窗、人物剪影、对话气泡、动感速度线，以及全部 4 部目录作品的定制封面艺术）。零外部图片 URL。

## 品牌语气
电影感独立漫画编辑美学——锐利的黑白墨色对比、张弛有度的分镜留白节奏，以及零通用线框占位符。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-comic-webtoon-reader-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
