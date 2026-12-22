---
name: "水族馆展区与门票网站"
name_en: "Aquarium Exhibits and Tickets Website"
colors:
  abyss: "#041220"
  deep: "#0B2740"
  line: "#16405E"
  foam: "#E8F4F8"
  mist: "#9DB9C9"
  glow: "#5FE9D6"
  zone_hues: "#FF9A62 #5FE9D6 #A8D46F #7C8CFF #F2C14E"
typography:
  display_headlines: { family: "Outfit", weights: [300, 600] }
  body: { family: "Inter", weights: [400, 500] }
  mono_times_depths_chips_captions: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "区块内边距桌面端 py-24 / 移动端 py-16；容器 max-w-[1160px] px-6；卡片内边距 p-6 至 p-8；首屏 min-h-[92vh]；纵向节奏严格遵循 8px 倍数。"
radius: "卡片与肖像画框 rounded-2xl（16px）；星期标签与时段按钮 rounded-full；步进器输入框 rounded-[10px]。"
---

# 水族馆展区与门票网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深渊蓝** `#041220` — 页面底色，午夜深海之水
- **深海青蓝** `#0B2740` — 卡片、选票面板与图注铭牌
- **水线蓝** `#16405E` — 极细线、卡片边框与页眉底边
- **浪沫白** `#E8F4F8` — 主文字与标题
- **海雾灰蓝** `#9DB9C9` — 次要文字、图注与脚注
- **荧光青** `#5FE9D6` — 生物冷光青强调色：链接、标签、时段状态与焦点环
- **展区标色** `#FF9A62 #5FE9D6 #A8D46F #7C8CFF #F2C14E` — 仅作展区标识：浅礁 / 浮游花园 / 海藻圣殿 / 暮光深渊 / 潮间石池，用于 3px 卡片顶边、色点及 8–22% 平面图填充

## 字体排版
- **展示 / 标题** — Outfit（OFL），字重 300/600。请自托管字体文件。
- **正文** — Inter（OFL），字重 400/500。请自托管字体文件。
- **等宽 / 时刻、水深、标签与图注** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：区块内边距桌面端 py-24 / 移动端 py-16；容器 max-w-[1160px] px-6；卡片内边距 p-6 至 p-8；首屏 min-h-[92vh]；纵向节奏严格遵循 8px 倍数。
- 圆角：卡片与肖像画框 rounded-2xl（16px）；星期标签与时段按钮 rounded-full；步进器输入框 rounded-[10px]。

## 动效语言
- 水光焦散层持续极缓慢漂移（90s 与 70s 反向循环，translate ±4%、rotate ±2deg）；绝不闪烁、脉冲或超过 0.16 不透明度。
- 首屏肖像在焦散层下方以 9s ease-in-out 周期上下轻浮 ±6px。
- 滚动显现：区块在 500ms 内向上淡入 24px，相邻元素错峰 60ms（Motion whileInView，once）。
- 切换星期筛选与点击时段时列表以 200ms 交叉淡变；所有按钮按下缩放至 0.96。
- prefers-reduced-motion 模式下：水光焦散与肖像浮动定格于静态渐变，显现元素直接呈现，点击交互状态保留。

## 视觉与图像风格
暗室水箱内部实拍风格水下摄影：每幅仅一位主角，由上方单一束光打亮，背景为深邃午夜蓝水体、微弱青色轮廓光与浮游微粒，以人物肖像质感拍摄海洋生物。严禁出现人物、潜水员、人手、可读标牌或标志。使用六张专属生成图片（见素材），不使用图库照片。

## 品牌语气
沉静而精准，宛如跟随一位优秀向导夜潜：短句凝练，具象描绘动物与水深，摒弃浮夸的自然纪录片腔调。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/aquarium-exhibits-and-tickets-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
