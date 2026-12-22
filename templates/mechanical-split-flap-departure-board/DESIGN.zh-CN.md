---
name: "机械翻页式出发信息板"
name_en: "Mechanical Split Flap Departure Board"
colors:
  gallery_wall_warm_slate: "#141619"
  anodized_chassis_black: "#0B0C0E"
  flap_tile_charcoal: "#1D2024"
  transit_ivory_ink: "#F4F1E8"
  signal_flap_amber: "#E8A229"
  status_flap_crimson: "#D94032"
typography:
  authentic_tall_condensed_split_flap_mechanical_character_drums: { family: "Oswald", weights: [500, 600, 700] }
  studio_preset_buttons_composer_controls_kiosk_labels: { family: "Inter", weights: [400, 500, 600] }
  column_counters_22_6_flip_speed_ms_step_active_row_rulers: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "首屏视觉绝对核心为居中机械翻页壁挂机箱（在 1440x900 视口中占据约 65% 首屏空间），其正下方紧贴利落紧凑的预设与实时编排控制台；在 390x844 移动端呈现按比例自适应缩放的叶片矩阵。"
radius: "精加工 10px 阳极氧化外框与利落 3px 机械翻页叶片。"
---

# 机械翻页式出发信息板 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **展墙暖岩灰** `#141619` — 建筑工作室背景墙面，衬托内嵌式显示机箱
- **阳极机箱黑** `#0B0C0E` — 包裹全部 6×22 翻页滚筒的深邃精铣机械外框
- **叶片炭灰** `#1D2024` — 单枚哑光翻页叶片表面，带利落的上下对开中缝线
- **交通象牙白** `#F4F1E8` — 高对比窄体大写机械翻页字符
- **信号叶片琥珀** `#E8A229` — 彩色状态叶片强调色、激活预设指示与「翻动信息板」主按钮
- **状态叶片绯红** `#D94032` — 登机/延误纯色状态叶片与机械硬件点缀

## 字体排版
- **原汁原味的修长窄体机械翻页字符滚筒** — Oswald（OFL），字重 500/600/700。请自托管字体文件。
- **工作室预设按钮、编排器控件与全屏展陈标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **列数计数器（`22 × 6`）、翻页速度（`ms/step`）、激活行标尺** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：首屏视觉绝对核心为居中机械翻页壁挂机箱（在 1440x900 视口中占据约 65% 首屏空间），其正下方紧贴利落紧凑的预设与实时编排控制台；在 390x844 移动端呈现按比例自适应缩放的叶片矩阵。
- 圆角：精加工 10px 阳极氧化外框与利落 3px 机械翻页叶片。

## 动效语言
- 逼真的 3D 自上而下铰链级联翻页动画，沿字符滚筒高速步进并带自然自左向右波浪延迟
- 折叠叶片边缘掠过细腻镜面高光，并可同步开启 Web Audio 机械翻页声效

## 视觉与图像风格
100% 纯硬件级 CSS 3D 机械翻页结构、内嵌边框六角螺丝与状态色块（零外部图片）。

## 品牌语气
中世纪欧洲铁路总站工业硬件美学——精铣深色阳极氧化铝边框、精密中缝铰链间隙、暖象牙白窄体交通字体，以及清脆的阳极氧化拨动开关。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mechanical-split-flap-departure-board · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
