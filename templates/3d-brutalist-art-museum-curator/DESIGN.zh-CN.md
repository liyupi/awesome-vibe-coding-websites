---
name: "3D 粗野主义美术馆策展空间"
name_en: "3D Brutalist Art Museum Curator"
colors:
  sunlit_concrete: "#DCD9D2"
  shadow_concrete: "#8E8C86"
  monolith_ink: "#1B1C1E"
  solar_shaft: "#F5C77A"
  terracotta_accent: "#C85A32"
  linen_placard: "#F6F4EF"
typography:
  museum_masthead_exhibition_title: { family: "Cormorant Garamond", weights: [500, 600] }
  camera_tabs_curation_controls_drawers: { family: "Inter", weights: [400, 500, 600] }
  solar_azimuth_kelvin_warmth_3200k_tour_timecode: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全出血 1440x900 建筑舞台：极净 50px 顶栏（`[MUSEUM_NAME]`、5 组机位、`策展空间`、`导出影片`）、无遮挡 3D 混凝土主厅，以及底部悬浮的 `太阳轨迹` + `射灯色温` + `空间环境音` 控制坞。移动端 390x844 将天光主厅完整构图呈现于触控控件上方。"
radius: "建筑极简主义比例：4px 展厅按钮、10px 整块式控制条。"
---

# 3D 粗野主义美术馆策展空间 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **沐光清水灰** `#DCD9D2` — 模板浇筑清水混凝土受光面高光
- **影筑混凝土** `#8E8C86` — 背光整体墙面与凹陷建筑几何体
- **方碑墨黑** `#1B1C1E` — 极简悬浮控制栏与展览标识底色
- **天光琥珀金** `#F5C77A` — 斜射天窗阳光光束与太阳轨迹激活指示器
- **陶土赭红** `#C85A32` — 展厅核心画作颜料点缀与导出光影巡游主按钮
- **亚麻展签白** `#F6F4EF` — 深色 HUD 控制栏上清晰易读的文字标签

## 字体排版
- **美术馆馆名与展览标题** — Cormorant Garamond（OFL），字重 500/600。请自托管字体文件。
- **机位切换、策展控件与抽屉界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **太阳方位角、色温开尔文值（3200K）与巡游时间码** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：全出血 1440x900 建筑舞台：极净 50px 顶栏（`[MUSEUM_NAME]`、5 组机位、`策展空间`、`导出影片`）、无遮挡 3D 混凝土主厅，以及底部悬浮的 `太阳轨迹` + `射灯色温` + `空间环境音` 控制坞。移动端 390x844 将天光主厅完整构图呈现于触控控件上方。
- 圆角：建筑极简主义比例：4px 展厅按钮、10px 整块式控制条。

## 动效语言
- 持续 60fps 漂浮的光束浮尘微粒与柔和的室内水池倒影涟漪。
- 用户拖动太阳轨迹滑块时，实时扫过极具戏剧张力的明暗阴影与体积光束。
- 5 组建筑摄影机位之间优雅平滑的镜头滑移过渡。

## 视觉与图像风格
100% 程序化 Three.js 混凝土建筑、动态阴影贴图、体积光平面与 Canvas2D 现代主义画作。

## 品牌语气
诗意粗野主义静谧感：沉静的混凝土几何体量、戏剧化的斜射天光、澄明水面倒影与瑞士网格展陈排版。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-brutalist-art-museum-curator · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
