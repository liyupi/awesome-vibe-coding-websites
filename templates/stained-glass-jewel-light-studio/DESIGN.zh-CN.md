---
name: "彩绘玻璃宝石光影工坊"
name_en: "Stained Glass Jewel Light Studio"
rounded: "full"
colors:
  deep_leaded_obsidian: "#0B0D11"
  leaded_mullion_charcoal: "#111317"
  cut_stone_chamber_slate: "#1A1E26"
  warm_vellum_ivory: "#F5F1E8"
  silvered_tracery_mist: "#B8B3A6"
  backlit_jewel_ruby: "#DC2626"
  cobalt_sapphire_glass: "#2563EB"
  cathedral_emerald_glass: "#059669"
  luminous_amber_gold: "#D97706"
  lead_came_hairline: "#272B35"
typography:
  architectural_lapidary_display_serif: { family: "Cinzel", weights: [400, 500, 600, 700] }
  glassworks_atelier_body_serif: { family: "Lora", weights: [400, 500, 600] }
  solar_azimuth_optics_mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "在 max-w-[1280px] 容器内构建宏伟的 12 列建筑画廊版式，配戏剧化暗室框景、24px–32px 铅框面板内边距与庄重 76px–100px 纵向区块节律（390px 移动端 48px）。"
radius: "穹顶建筑几何：尖拱长窗与纯圆 9999px 玫瑰花窗嵌入锐利 2px–4px 凿石矩形窗棂与平直铅框控制板。"
---

# 彩绘玻璃宝石光影工坊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深铅黑曜石** `#0B0D11` — 主暗室石材画布背景，为背光彩绘玻璃营造戏剧化剧场级明暗对比
- **铅条炭黑** `#111317` — 厚重 H 型铅条窗棂、结构暗框、吸顶导航栏与主建筑暗色面板
- **凿石暗岩灰** `#1A1E26` — 抬升态建筑档案卡、折射控制托盘与工坊规格面板底面
- **暖羊皮纸象牙白** `#F5F1E8` — 主高对比 Cinzel 标题与通透正文墨色（在 #0B0D11 与 #111317 上达 WCAG AAA）
- **银灰窗棂雾** `#B8B3A6` — 沉静 Lora 工坊随笔、矿物氧化笔记与次级建筑元数据（在 #111317 上达 WCAG AA+）
- **背光红宝石** `#DC2626` — 氯化金矿质红宝石彩窗片、绯红地面焦散光束与玫瑰中心纹章强调色
- **钴蓝宝石玻璃** `#2563EB` — 深氧化钴穹顶蓝玻璃片、暗夜背光气场与主结构花窗切面
- **教堂祖母绿** `#059669` — 氧化铜植物翠绿长窗片、拱肩宝石嵌片与光学标定指示色
- **流光琥珀金** `#D97706` — 银染琥珀玻璃高光、太阳方位角游标与璀璨主行动按钮填充（配 #0B0D11 黑曜文字）
- **铅条发丝暗线** `#272B35` — 锐利 1px–1.5px 铅焊拼缝线，界定石材卡片、控制台与建筑窗框

## 字体排版
- **建筑碑刻展示衬线体** — Cinzel（OFL），字重 400/500/600/700。请自托管字体文件。
- **玻璃工坊正文衬线体** — Lora（OFL），字重 400/500/600。请自托管字体文件。
- **太阳方位角与光学等宽体** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1280px] 容器内构建宏伟的 12 列建筑画廊版式，配戏剧化暗室框景、24px–32px 铅框面板内边距与庄重 76px–100px 纵向区块节律（390px 移动端 48px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的背光彩绘玻璃光学艺术：高清交互式 HTML5 Canvas 与 SVG 几何玫瑰花窗、尖拱三叶长窗、棱镜八角星徽与现代主义高窗网格，嵌入 #111317 铅条窗棂并背光照亮红宝石（#DC2626）、钴蓝（#2563EB）、祖母绿（#059669）与琥珀金（#D97706）玻璃纹理，伴随实时彩色焦散光束投射、离线 PNG 导出与 3 幅彩绘玻璃工艺图解——零外部照片、零付费生图。

## 形状与圆角
- 圆角规范：穹顶建筑几何：尖拱长窗与纯圆 9999px 玫瑰花窗嵌入锐利 2px–4px 凿石矩形窗棂与平直铅框控制板。（规范档位：`full`）

## 动效语言
- 指针与滑块实时驱动 60fps 太阳方位角焦散投射，丝滑偏移背光彩绘玻璃切面高光与地面光柱。
- 可选舒缓静谧的日影巡游扫光，循环晨昏日照角度；在 prefers-reduced-motion 下优雅定格为用户可控预设态。
- 宝石配色切换与悬停铅框微光点亮采用克制 240ms cubic-bezier(0.22, 1, 0.36, 1) 过渡。
- 所有区块在首屏绘制即完整可见，严禁使用 opacity: 0 或 clip-path IntersectionObserver 隐藏陷阱。

## 品牌语气
璀璨、庄严、建筑感与匠心奢华并存——礼赞口吹矿质色料玻璃、手工锡焊 H 型铅条、窑烧描线与流转日光，严禁出现真实建筑古迹名或公历年份。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/stained-glass-jewel-light-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
