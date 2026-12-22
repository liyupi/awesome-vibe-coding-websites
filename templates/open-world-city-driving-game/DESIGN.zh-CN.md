---
name: "开放世界城市驾驶游戏"
name_en: "Open World City Driving Game"
colors:
  night_ink: "#141821"
  paper: "#F4EFE4"
  lilac: "#6E5B8A"
  zenith: "#1B2440"
  fog_plum: "#4C4568"
  mint: "#3DDCB5"
  clay: "#C47A6A"
  window_gold: "#F2C56B"
  lamp: "#F6E2A8"
  asphalt: "#2C3140"
  sidewalk: "#6E675C"
  park: "#3E6B52"
  lane: "#E7D7A8"
  brake: "#E07A5F"
typography:
  title_card_name_and_clubhouse_sign: { family: "Fraunces Variable", weights: [600, 700] }
  hud_buttons_help_and_signs: { family: "Outfit Variable", weights: [400, 500, 600] }
  clock_lap_timer_and_speed: { family: "IBM Plex Mono", weights: [500] }
spacing: "采用 4 px 基准网格。桌面端 HUD 内边距 16 px，组件簇间距 8 px，标题卡片内边距 28 px。移动端内边距 10 px 加上安全区（safe-area）边距，组件簇间距 8 px。按钮尺寸不小于 44 px；虚拟摇杆与油门键（GAS）不小于 72 px。画面中央区域保持无控件遮挡。"
radius: "标题卡片 20 px，HUD 胶囊 14 px，按钮 12 px，触控手柄按钮为全圆。3D 世界造型保持低多边形切面感，仅车轮、街灯灯泡、人物头部与喷泉采用圆形。"
---

# 开放世界城市驾驶游戏 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **夜墨蓝** `#141821` — 页面背景、HUD 胶囊底色、纸面上的文字、深色共享车涂装
- **暖纸白** `#F4EFE4` — 标题卡片、轻提示、路牌底色、浅色车身涂装、人行横道
- **丁香紫** `#6E5B8A` — 黄昏地平线、傍晚初始半球天空光
- **天顶蓝** `#1B2440` — 天空顶部、渲染器清屏色、夜晚雾气目标色
- **雾梅紫** `#4C4568` — 黄昏雾气颜色
- **薄荷绿** `#3DDCB5` — 共享车条纹、主按钮、当前激活圈速门、角色围巾、小地图玩家标记
- **陶土红** `#C47A6A` — 指定屋顶与雨棚、一辆共享车车身、邻里刹车灯相近色系涂装
- **窗暖金** `#F2C56B` — 点亮的窗户与当前差事目标点
- **街灯暖黄** `#F6E2A8` — 街灯灯泡与玩家驾驶车辆的大灯
- **沥青灰** `#2C3140` — 道路路面
- **人行道灰** `#6E675C` — 地面平面与路缘石
- **公园绿** `#3E6B52` — 口袋公园草坪与部分树冠
- **车道米黄** `#E7D7A8` — 车道虚线、货箱、停车位矩形线框
- **刹车珊瑚红** `#E07A5F` — 刹车灯与单次逆行轻提示

## 字体排版
- **标题卡片名称与俱乐部招牌** — Fraunces Variable（OFL），字重 600/700。请自托管字体文件。
- **HUD、按钮、帮助与路牌文字** — Outfit Variable（OFL），字重 400/500/600。请自托管字体文件。
- **时钟、圈速计时器与车速表** — IBM Plex Mono（OFL），字重 500。请自托管字体文件。

## 间距与圆角
- 间距：采用 4 px 基准网格。桌面端 HUD 内边距 16 px，组件簇间距 8 px，标题卡片内边距 28 px。移动端内边距 10 px 加上安全区（safe-area）边距，组件簇间距 8 px。按钮尺寸不小于 44 px；虚拟摇杆与油门键（GAS）不小于 72 px。画面中央区域保持无控件遮挡。
- 圆角：标题卡片 20 px，HUD 胶囊 14 px，按钮 12 px，触控手柄按钮为全圆。3D 世界造型保持低多边形切面感，仅车轮、街灯灯泡、人物头部与喷泉采用圆形。

## 动效语言
- 固定物理模拟步长为 1/60 秒，累积时间上限 0.05 秒，以最新状态渲染；装饰性动画使用帧间隔 delta。
- 标题镜头以约 20 秒为周期按 0.09 弧度正弦值缓缓摇移。追尾镜头采用指数平滑阻尼。车轮依据行驶距离滚动。驾驶车辆过弯时车身侧倾最大 3 度。不使用镜头抖动。
- 黄昏进度 duskT 是单一的 0 到 1 混合值，在未暂停游玩 150 秒内线性推进，同步作用于天空、雾气、日光、亮灯窗户与街灯，达到 1 后保持不变。在标题卡片、公告板、帮助或暂停状态下不推进。
- 关卡门与目标点在 1.2 秒内于 1 到 1.06 之间脉冲缩放。轻提示在 160 ms 内淡入。按钮按下时在 80 ms 内变暗。
- 开启 prefers-reduced-motion 时，冻结标题镜头漂移、云片移动、喷泉微动、关卡门脉冲与人物摇摆，UI 切换直接瞬时到位；保留步行、驾驶、车流与缓慢黄昏过渡，因为这些是核心玩法。

## 视觉与图像风格
整个街区完全由原创 Three.js 基础几何体绘制，使用 MeshLambertMaterial 并开启 flatShading true，不使用 roughness，不使用任何贴图、HDRI 或外部下载模型。首屏呈现 3D 街区实景与暖纸白标题卡片并置，绝非纯色背景上的排版文字。人物均为几何造型：无五官球形头部、方盒大衣与简洁双腿，大衣配色各异，纯属虚构且不影射任何真人。不使用任何照片。

## 品牌语气
温暖、本土且富有趣味。简洁自然的表达、具象的地名以及邻里汽车俱乐部的礼貌风度。玩家是受人欢迎的会员，借用俱乐部车辆，将包裹或鲜花送到邻里门口。

---
灵感来源：One-prompt open-world city driving demo（作者 @XFreeze） — https://www.tweaktown.com/news/113703/forget-gta-6-ahem-grok-4-7-made-a-gta-style-game-from-one-prompt-as-musk-boasts-of-ai-developing-photo-realistic-games/index.html
— VibeFather 原创提示词 · https://vibefather.ai/t/open-world-city-driving-game · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
