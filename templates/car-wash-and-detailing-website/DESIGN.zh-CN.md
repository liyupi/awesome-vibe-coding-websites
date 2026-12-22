---
name: "洗车与汽车美容网站"
name_en: "Car Wash and Detailing Website"
colors:
  wet_black: "#0A0A0C"
  panel_black: "#121218"
  panel_raised: "#181820"
  candy_blue: "#2D7BFF"
  blue_glow: "#6FA8FF"
  foam_white: "#F4F7FB"
  foam_tint: "#E9F1FB"
  steel: "#8A94A6"
  hairline: "#23232C"
typography:
  display_headlines_prices_times_nav: { family: "Chakra Petch", weights: [600, 700] }
  body_paragraphs_controls_menus: { family: "Inter", weights: [400, 500, 600, 700] }
spacing: "区块间距桌面端 88px / 移动端 60px；区块标题采用 13px 加宽字距糖果电蓝眉标配 Chakra Petch 700 标题，字号 clamp(28px, 3.2vw, 44px)；卡片内边距 24px，间距 20px。"
radius: "汽车工业般顺滑倒角：卡片与标签 10px，胶囊形态 CTA；照片 10px 圆角并在画框顶边配 1px 电蓝边线。"
---

# 洗车与汽车美容网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **湿润漆黑** `#0A0A0C` — 页面主底色
- **面板深黑** `#121218` — 深色模式下的卡片与面板
- **抬升面板黑** `#181820` — 悬停与选中态面板
- **糖果电蓝** `#2D7BFF` — 电光强调色：CTA 按钮、激活标签、价格与滑块手柄
- **电蓝微光** `#6FA8FF` — 渐变尾端、高光扫光与深底链接
- **泡沫纯白** `#F4F7FB` — 深底主文字与亮色卡片点缀
- **泡沫淡蓝** `#E9F1FB` — 选中标签文字与礼品卡丝带
- **钢灰** `#8A94A6` — 深底次级文字
- **发丝线灰** `#23232C` — 深色界面中的细分隔线与卡片边框

## 字体排版
- **展示字体：标题、价格、时长与导航** — Chakra Petch（OFL），字重 600/700。请自托管字体文件。
- **正文：段落、控件与菜单** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与圆角
- 间距：区块间距桌面端 88px / 移动端 60px；区块标题采用 13px 加宽字距糖果电蓝眉标配 Chakra Petch 700 标题，字号 clamp(28px, 3.2vw, 44px)；卡片内边距 24px，间距 20px。
- 圆角：汽车工业般顺滑倒角：卡片与标签 10px，胶囊形态 CTA；照片 10px 圆角并在画框顶边配 1px 电蓝边线。

## 动效语言
- 通过 useInView 触发一次性淡入上浮（12px、450ms、50ms 错峰）——利落且有光泽感。
- 切换车型尺寸时价格在 180ms 内补间变化；回本洗车次数在 300ms 内计数过渡至新数值；悬停卡片时高光在 1200ms 内扫过。
- 拖拽滑块手柄时实时跟随指针，松手后以 200ms 弹簧回稳。
- 所有动效（包括扫光与水珠纹理动效）在 prefers-reduced-motion 下立即停用；禁止视差、滚轮劫持与自动播放媒体。

## 视觉与图像风格
同场拍摄的暗调高光汽车摄影：蓝光洗车工位中被白色泡沫覆盖的车身、镜面漆面反光、同机位的太阳纹与抛光修复漆面对比、一尘不染的真皮内饰精洗与自助吸尘工位——仅限通用车型，无车标、无车牌、无人物。

## 品牌语气
自信利落的赛道维修区口吻——简短、闪亮，聊起干净爱车时带点轻松乐趣。每项表述都立足工艺与设备，绝不使用天花乱坠的奇迹形容词。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/car-wash-and-detailing-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
