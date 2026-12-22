---
name: "全息集换式卡牌展示"
name_en: "Holographic Trading Card Showcase"
colors:
  midnight_trench: "#0B0F2B"
  abyssal_panel: "#131940"
  holo_cyan: "#45F0FF"
  holo_magenta: "#FF4FD8"
  etched_gold: "#FFC94D"
  starlight_mist: "#F2F6FF"
typography:
  display_series_headings: { family: "Syne", weights: [700, 800] }
  body_lore_controls: { family: "Inter", weights: [400, 500, 600] }
  card_numbers_depth_foil_codes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "展陈级节奏——64px 吸顶午夜顶栏、1240px 最大容器宽度、64px 舒展区块间距，以及富有实体收藏手感的 2:2.8 标准卡牌纵横比。"
radius: "实体卡牌采用 14px 圆角配双层内烫箔边框；面板与按钮采用 10px 圆角。"
---

# 全息集换式卡牌展示 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **午夜海沟蓝** `#0B0F2B` — 深海主题主页面背景底色
- **深渊面板蓝** `#131940` — 卡册插槽、开包舞台、卡组构筑栏与详情卡片底色
- **全息荧光青** `#45F0FF` — 主生物荧光强调色、激活标签与青色全息折射光
- **全息霓虹品红** `#FF4FD8` — 棱镜高光、隐秘稀有徽章与虹彩箔面偏移光
- **蚀刻鎏金** `#FFC94D` — 神话卡边框、烫金工艺点缀与预订高亮色
- **星光微雾白** `#F2F6FF` — 高对比度主体文字排版色

## 字体排版
- **主视觉与系列大标题** — Syne（OFL），字重 700/800。请自托管字体文件。
- **正文、图鉴志异与界面控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **卡牌编号、水深读数与烫箔代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：展陈级节奏——64px 吸顶午夜顶栏、1240px 最大容器宽度、64px 舒展区块间距，以及富有实体收藏手感的 2:2.8 标准卡牌纵横比。
- 圆角：实体卡牌采用 14px 圆角配双层内烫箔边框；面板与按钮采用 10px 圆角。

## 动效语言
- 跟随指针或触控坐标实时响应的 3D 透视卡牌倾斜（±16deg），移出时以柔和弹性平滑回正。
- 开包仪式编排——金属顶封锯齿撕开动画 → 5 张卡扇形展开 → 3D Y 轴翻牌揭晓 → 明亮的青色/金色稀有卡光效闪烁。
- 在 prefers-reduced-motion 下将卡牌锁定为平面状态，呈现静谧无动画的静态虹彩箔面渐变。

## 视觉与图像风格
12 款纯代码多层 SVG 定制绘制的生物荧光深海生物（流光鹦鹉螺、棱镜管水母、余烬鮟鱇、星云栉水母、漩涡海天使、鎏金热泉蟹、幽灵玻璃鱿、欧泊海龙、霜甲等足虫、星光小飞象章鱼、海沟带鱼、天鹅绒海笔），逐一匹配 6 种原创 CSS 光学烫箔层。

## 品牌语气
充满奇幻探索气息的海洋学珍奇陈列馆——精准水深读数、深海生物荧光志异，以及收藏级印制工艺术语。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/holographic-trading-card-showcase · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
