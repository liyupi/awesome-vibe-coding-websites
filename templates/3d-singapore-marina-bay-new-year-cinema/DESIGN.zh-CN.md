---
name: "3D 新加坡滨海湾跨年光影影院"
name_en: "3D Singapore Marina Bay New Year Cinema"
rounded: "full"
colors:
  warm_obsidian_bay_night: "#070910"
  bayfront_midnight_slate: "#0E1422"
  champagne_firework_gold: "#EBC67D"
  festive_vermilion: "#DE443B"
  holographic_aqua_laser: "#4AE3D6"
  amber_lantern_pearl: "#F5B15A"
  warm_alabaster_ivory: "#F8F3E6"
  muted_mist_silver: "#A4AAB8"
typography:
  cinematic_masthead_holographic_wish_headlines_2x_poster_display: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  director_console_controls_wish_sphere_studio_inputs_mobile_drawer: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  dynamic_midnight_countdown_water_curtain_numerals_lens_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏铺满 100vw x 100dvh WebGL 海湾影院视口，悬浮磨砂玻璃控制台桌面端 20px、移动端 12px 安全边距，保留至少 68% 开阔无遮挡的中央海湾视野。"
radius: "未来奢华玻璃构型：悬浮导演控制台与许愿球工坊采用 14px 圆角，套曲与 4 镜头按钮采用 10px 圆角，倒计时胶囊与释放键采用 999px 圆角，配 1px rgba(235, 198, 125, 0.25) 香槟金细描边。"
---

# 3D 新加坡滨海湾跨年光影影院 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖黑曜石海湾夜空** `#070910` — 主热带暗夜苍穹、远景天际线剪影背景与深邃电影暗角。
- **滨海午夜岩蓝** `#0E1422` — 磨砂导演 HUD 玻璃表面、精致建筑幕墙竖框与深色镜面海湾波谷。
- **香槟烟花金** `#EBC67D` — 空中花园楼顶烟花爆裂、悬挑天台灯带、漂浮许愿球光环、激活态 HUD 胶囊与 1px 细描边。
- **庆典朱红** `#DE443B` — 喜庆牡丹与冠冕楼顶礼花、节庆激光扫光、「排练午夜」核心按钮强调与录制中红点提示。
- **全息冰青激光** `#4AE3D6` — 编排精密的空中花园体积激光锥、全息水幕倒计时光雾数字与双螺旋长桥灯肋。
- **琥珀珠光灯影** `#F5B15A` — 半透明许愿球温润内芯微光、三塔露台窗格暖光矩阵与莲花滨水展馆上照光束。
- **暖雪花石膏象牙** `#F8F3E6` — 满足 WCAG AA 对比度的 HUD 字体、清晰漂浮球祝福字样与喷泉水雾高光。
- **静谧薄雾银** `#A4AAB8` — 次级镜头焦段遥测、漂浮许愿球计数标示与低调落款正文。

## 字体排版
- **电影级主标题、全息祝福标题与 2x 海报展示字** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **导演控制台控件、许愿球工坊输入与移动端抽屉** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **动态午夜倒计时、水幕数字与镜头遥测** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏铺满 100vw x 100dvh WebGL 海湾影院视口，悬浮磨砂玻璃控制台桌面端 20px、移动端 12px 安全边距，保留至少 68% 开阔无遮挡的中央海湾视野。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的 Three.js WebGL 滨海湾夜景：三塔悬挑空中花园、十瓣莲花滨水展馆、发光双螺旋桥、18+ 座环湾高塔、28+ 颗漂浮发光许愿球、自定义 GLSL 喷泉全息水幕、16 道体积激光锥、楼顶烟花及镜面海湾倒影着色器。

## 形状与圆角
- 圆角规范：未来奢华玻璃构型：悬浮导演控制台与许愿球工坊采用 14px 圆角，套曲与 4 镜头按钮采用 10px 圆角，倒计时胶囊与释放键采用 999px 圆角，配 1px rgba(235, 198, 125, 0.25) 香槟金细描边。（规范档位：`full`）

## 动效语言
- 首帧即璀璨开场：三塔悬挑空中花园携莲花展馆与双螺旋桥熠熠生辉，16 道体积激光扫过夜空，全息水幕投映倒计时，28 颗漂浮许愿球与楼顶烟花首帧齐放。
- 同步 10 秒排练午夜激光喷泉高潮：点击「排练午夜」锁定全息水幕自 10 至 1 倒数，激光锥汇聚成穹顶并伴随合成器渐强，归零爆发全平台扇形烟花与全湾许愿球金光浪潮。
- 互动释放许愿球与点击夜空发射：支持实时向海湾释放定制发光许愿球、4 套光影烟火套曲切换、3 档节奏调节，以及点击夜空任意点发射空中花园楼顶礼花。
- 4 种导演镜头模式（滨海步道、许愿球漂流、空中花园平台、海湾航拍；快捷键 1–4）支持 950ms 阻尼三次缓动运镜与拖拽环视，完整遵循 prefers-reduced-motion。

## 品牌语气
未来热带海湾电影美学，暖黑曜石与香槟金交织的暗夜奢华，辅以澄澈冰青全息激光点缀——建筑感十足、诗意而璀璨，拒绝廉价卡通或视觉杂乱。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-singapore-marina-bay-new-year-cinema · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
