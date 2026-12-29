---
name: "3D 香港维多利亚港跨年盛典"
name_en: "3D Hong Kong Victoria Harbour New Year"
rounded: "full"
colors:
  warm_obsidian_night: "#08090F"
  harbour_midnight_slate: "#101522"
  champagne_firework_gold: "#E8C47B"
  festive_vermilion: "#DC4238"
  amber_harbour_glow: "#F4A94F"
  jade_ferry_lantern: "#2AA882"
  warm_alabaster_ivory: "#F8F2E4"
  muted_mist_silver: "#A7A298"
typography:
  cinematic_masthead_wish_headlines_2x_poster_display: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  director_console_controls_wish_studio_inputs_mobile_drawer: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  dynamic_midnight_countdown_skyscraper_led_numerals_lens_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏铺满 100vw x 100dvh WebGL 维港全景视口，悬浮磨砂玻璃控制台在桌面端保留 20px、移动端保留 12px 安全边距，保持至少 68% 宽阔通透的中央视野。"
radius: "建筑感暗夜奢华玻璃构型：悬浮导演控制台与天际线祝福工坊采用 14px 圆角，烟花套曲与 4 镜头按钮采用 10px 圆角，倒计时胶囊采用 999px 圆角，辅以 1px rgba(232, 196, 123, 0.25) 香槟金细描边。"
---

# 3D 香港维多利亚港跨年盛典 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖黑曜石夜空** `#08090F` — 维港主暗夜天幕、层叠山脊远景剪影与深邃电影暗角底色。
- **维港午夜岩蓝** `#101522` — 磨砂导演 HUD 玻璃面板、深邃海面波谷、大厦幕墙结构暗框与花岗岩码头基座。
- **香槟烟花金** `#E8C47B` — 三层金色瀑布烟花、摩天楼冠顶建筑泛光、LED 幕墙倒计时数字、激活态 HUD 胶囊与 1px 细描边。
- **庆典朱红** `#DC4238` — 喜庆菊花与牡丹高空礼花、大厦玻璃幕墙节庆流光、核心「排练午夜」按钮强调色与录制中红点指示。
- **琥珀海港暖光** `#F4A94F` — 摩天大楼璀璨窗格灯光矩阵、复古渡轮客舱暖窗、海滨长廊球形街灯与垂柳礼花拖尾。
- **翡翠渡轮灯影** `#2AA882` — 经典双层渡海小轮下层船身翡翠涂装点缀、航道浮标微光倒影与翡翠交响套曲光效。
- **暖雪花石膏象牙** `#F8F2E4` — 满足 WCAG AA 对比度的 HUD 字体、清晰 LED 点阵祝福字样、星光垂柳尖芒与渡轮上层甲板饰线。
- **静谧薄雾银** `#A7A298` — 次级镜头焦段遥测、机位提示、音频状态副标与克制底栏落款。

## 字体排版
- **电影级主标题、祝福标题与 2x 海报展示字** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **导演控制台控件、祝福工坊输入与移动端抽屉** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **动态午夜倒计时、摩天楼 LED 数字与镜头遥测** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏铺满 100vw x 100dvh WebGL 维港全景视口，悬浮磨砂玻璃控制台在桌面端保留 20px、移动端保留 12px 安全边距，保持至少 68% 宽阔通透的中央视野。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的 Three.js WebGL 维港两岸摩天楼与动态 Canvas2D LED 倒计时祝福幕墙、星光山脊、翡翠经典双层渡海小轮、7 艘烟花驳船、自定义 GLSL 海浪反射着色器、楼顶探照激光及 GPU 三层金色瀑布与空中礼花。

## 形状与圆角
- 圆角规范：建筑感暗夜奢华玻璃构型：悬浮导演控制台与天际线祝福工坊采用 14px 圆角，烟花套曲与 4 镜头按钮采用 10px 圆角，倒计时胶囊采用 999px 圆角，辅以 1px rgba(232, 196, 123, 0.25) 香槟金细描边。（规范档位：`full`）

## 动效语言
- 首帧即璀璨开场：两岸 32 座摩天大楼点亮暖光窗格与同步 LED 幕墙，楼顶光束扫过夜雾，经典双层渡轮巡航，三层金色瀑布与高空礼花在首帧同步绽放。
- 同步 10 秒排练午夜终场：点击「排练午夜」锁定摩天楼幕墙从 10 至 1 同步倒数，汇聚楼顶光束与渐强和声，归零引爆全岸祝福幕墙、双倍金色瀑布与七艘驳船礼花大高潮。
- 互动烟花编排与点击夜空发射：支持 4 套烟花交响套曲、3 档节奏调节、一键七船齐射，以及点击维港夜空任意点即时发射驳船礼花并同步激起海浪倒影闪光。
- 4 种导演镜头模式（九龙码头、渡轮船首、山顶俯瞰、维港航拍；快捷键 1–4）采用 950ms 阻尼三次缓动运镜，渡轮船首自带波浪起伏，完整遵循 prefers-reduced-motion。

## 品牌语气
宏伟的香港维港海滨电影质感，暖黑曜石与香槟金交织的暗夜奢华、精密建筑美学与恢弘烟火交响张力——雅致、璀璨、富有氛围感，拒绝廉价卡通或视觉杂乱。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-hong-kong-victoria-harbour-new-year · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
