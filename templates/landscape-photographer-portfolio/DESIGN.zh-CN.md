---
name: "风光摄影师作品集"
name_en: "Landscape Photographer Portfolio"
colors:
  night: "#0F0F10"
  nightsoft: "#19191B"
  warm: "#F5F1E8"
  stone: "#A8A39A"
  ochre: "#C9A227"
  line: "#2C2C2F"
typography:
  display_titles_and_pull_quotes: { family: "Cormorant Garamond", weights: [300, 500] }
  body_ui: { family: "Figtree Variable", weights: [400, 500] }
  mono_capture_details_index_counter_captions: { family: "IBM Plex Mono", weights: [400] }
spacing: "区块垂直内边距桌面端 py-24 / 移动端 py-16；容器 max-w-[1240px] px-6；画廊网格间距 24px；遵循 8px 节奏。"
radius: "棱角方正：图片、卡片与按钮均为 0px；详情面板为 4px。"
---

# 风光摄影师作品集 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **夜黑** `#0F0F10` — 页面主底色
- **柔夜** `#19191B` — 面板、卡片与购物车抽屉底色
- **暖白** `#F5F1E8` — 主文字及配夜黑字体的按钮底色
- **岩灰** `#A8A39A` — 辅助文字与拍摄参数
- **赭石金** `#C9A227` — 克制的点缀色：眉标、地图图钉、激活态与实底行动铭牌
- **细线** `#2C2C2F` — 1px 分割细线

## 字体排版
- **展示标题与引文** — Cormorant Garamond（OFL），字重 300/500。请自托管字体文件。
- **正文与界面** — Figtree Variable（OFL），字重 400/500。请自托管字体文件。
- **等宽字 / 拍摄参数、序号计数器与图注** — IBM Plex Mono（OFL），字重 400。请自托管字体文件。

## 间距与圆角
- 间距：区块垂直内边距桌面端 py-24 / 移动端 py-16；容器 max-w-[1240px] px-6；画廊网格间距 24px；遵循 8px 节奏。
- 圆角：棱角方正：图片、卡片与按钮均为 0px；详情面板为 4px。

## 动效语言
- 看图器：照片交叉淡入淡出 700ms；图注文字在照片稳定后延迟 300ms 淡入。
- 滚动显现：区块向上淡入 16px，时长 500ms，仅触发一次（Motion whileInView）；内容默认可见。
- 缩略图悬停：亮度由 80% 提亮至 100%，并在底部浮现 1px 赭石金细线（200ms）。
- prefers-reduced-motion：照片以 150ms 短淡入切换，关闭滚动显现与悬停动效。

## 视觉与图像风格
风格高度统一的风光摄影：低饱和自然色调、深邃暗部、柔和大气光影、水面长曝光、中画幅通透质感配细腻颗粒。风光照片中不出现人物；另配一张摄影师背影工作照。所有图片不得含文字、水印、Logo 或可识别的地标建筑。

## 品牌语气
安静而精准，像长途徒步后在山屋里写下的图注：地名、天气与光线，不喊宏大口号。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/landscape-photographer-portfolio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
