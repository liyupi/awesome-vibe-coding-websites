---
name: "在线生鲜配送商店"
name_en: "Online Grocery Delivery Store"
colors:
  white: "#FFFFFF"
  cream: "#FAFAF7"
  leaf: "#2DB34A"
  leafdark: "#187A2E"
  tomato: "#FF5A3C"
  tomatodark: "#D93A1E"
  banana: "#FFE066"
  ink: "#1B2420"
  muted: "#56635C"
  line: "#E6EAE6"
typography:
  display_headings_prices_wordmark: { family: "Baloo 2", weights: [600, 800] }
  body_ui: { family: "Nunito", weights: [400, 600, 700] }
  mono_units_weights_slot_times: { family: "DM Mono", weights: [400, 500] }
spacing: "页面容器 max-w-[1240px] px-6；商品卡片内边距 p-3、圆角 14px；区块内边距 py-16；严格 8px 节奏。"
radius: "卡片 14px；商品图格 12px；按钮 10px；标签与步进器 rounded-full。"
---

# 在线生鲜配送商店 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纯白** `#FFFFFF` — 页面底色与商品卡片
- **奶油白** `#FAFAF7` — 柔和面板底色
- **鲜叶绿** `#2DB34A` — 鲜叶绿：强调色、徽章与激活标签（搭配深墨文字）
- **深叶绿** `#187A2E` — 主按钮与免运费进度条（搭配纯白文字）
- **番茄红** `#FF5A3C` — 番茄红：徽章与醒目亮点（搭配深墨文字）
- **深番茄红** `#D93A1E` — 用于价格、已满标签等小字号醒目文本
- **香蕉黄** `#FFE066` — 香蕉黄：首屏主面板与搜索区背景（搭配深墨文字）
- **深墨黑** `#1B2420` — 主文字
- **柔和灰绿** `#56635C` — 次要文字
- **淡绿细线** `#E6EAE6` — 边框与分隔线

## 字体排版
- **展示 / 标题、价格与字标** — Baloo 2（OFL），字重 600/800。请自托管字体文件。
- **正文 / 界面** — Nunito（OFL），字重 400/600/700。请自托管字体文件。
- **等宽 / 规格、重量与配送时段** — DM Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：页面容器 max-w-[1240px] px-6；商品卡片内边距 p-3、圆角 14px；区块内边距 py-16；严格 8px 节奏。
- 圆角：卡片 14px；商品图格 12px；按钮 10px；标签与步进器 rounded-full。

## 动效语言
- 加入商品时，购物篮图标上的鲜叶绿计数角标跳动递增，卡片步进器从 scale 0.9 轻弹展开。
- 免运费进度条在 300ms 内平滑伸缩至新宽度。
- 切换货架或搜索词时，商品网格以 200ms 轻柔淡变；食谱页的「已加入购物篮」提示淡入淡出。
- 滚动显现：首屏文案与食谱卡片在 400ms 内向上淡入 20px（仅触发一次）；内容默认保持可见。
- prefers-reduced-motion 模式下：所有变化即时生效。

## 视觉与图像风格
纯白背景明亮棚拍商品摄影，素面包装无任何文字、品牌标签或 Logo。每件商品占据 3 × 3 大图中的一格并由代码裁切显示。另配一张门廊生鲜木箱实景生活照。

## 品牌语气
明快而务实：商品名简短直观、标价清晰，摒弃大卖场式浮夸口号。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/online-grocery-delivery-store · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
