---
name: "第一人称滑雪游戏"
name_en: "First-Person Ski Run Game"
colors:
  fresh_powder: "#F7FBFF"
  glacier_blue: "#7EC8E3"
  alpine_pine: "#1F4D3A"
  summit_slate: "#0F2233"
  blue_piste: "#2563EB"
  red_piste: "#E11D48"
  black_diamond: "#18181B"
typography:
  mountain_title_speed_readout_trick_callouts: { family: "Barlow Condensed", weights: [600, 700, 800] }
  controls_trail_map_run_summary: { family: "Inter", weights: [400, 500, 600] }
  stopwatch_vertical_meters_gate_splits: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "全屏 100dvh Three.js 高山视口，搭配紧凑磨砂玻璃顶部遥测栏、首帧不遮挡视线的山顶出发胶囊以及响应式底部操控条（移动端额外提供左/右/俯身加速/跳跃触控垫）。"
radius: "14px 磨砂峰顶 HUD 卡片；全圆角胶囊式蓝/红/黑雪道切换徽章。"
---

# 第一人称滑雪游戏 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **新降粉雪白** `#F7FBFF` — 阳光雪道地形、高光与清爽 HUD 卡片
- **冰川天青** `#7EC8E3` — 高山晴空、冰爽点缀、幽灵轨迹与速度仪表
- **高山冷杉绿** `#1F4D3A` — 实例化常青松树林道与深邃森林点缀
- **峰顶石板蓝** `#0F2233` — 磨砂半透明 HUD 边框与高对比度文字
- **蓝道标志蓝** `#2563EB` — 初级冰川巡航雪道标识与旗门
- **红道标志红** `#E11D48` — 中级松林脊线雪道标识与观光缆车轿厢
- **黑钻玄墨** `#18181B` — 专家级冰壁骤降标识与陡坡警示

## 字体排版
- **雪山标题、时速读数与特技播报** — Barlow Condensed（OFL），字重 600/700/800。请自托管字体文件。
- **操控说明、雪道地图与滑降总结** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **秒表计时、垂直落差米数与旗门分段** — JetBrains Mono（OFL），字重 500/600/700。请自托管字体文件。

## 间距与圆角
- 间距：全屏 100dvh Three.js 高山视口，搭配紧凑磨砂玻璃顶部遥测栏、首帧不遮挡视线的山顶出发胶囊以及响应式底部操控条（移动端额外提供左/右/俯身加速/跳跃触控垫）。
- 圆角：14px 磨砂峰顶 HUD 卡片；全圆角胶囊式蓝/红/黑雪道切换徽章。

## 动效语言
- 动态第一人称镜头随刻滑立刃倾侧滚转，俯身收姿时视角微俯，跃上自由式跳台时划出酣畅凌空弧线。
- 高空缆车轿厢沿张紧钢缆在雪道上方持续滑行，晨光中的雪粒微光熠熠闪烁。
- 立刃刻滑转弯时激起弧形程序化雪浪喷雾粒子。
- 遵循 prefers-reduced-motion，在保持完整可玩性的同时柔和化镜头滚转幅度与粒子密度。

## 视觉与图像风格
100% 程序化 Three.js 3D 高山地形、白雪皑皑的远方群峰、实例化松树林、红色缆车轿厢、山谷木屋村舍、发光青色幽灵滑雪者，以及清爽的代码绘制 SVG 雪道地图。

## 品牌语气
清冽明媚的高山竞技感——清新凛冽的山顶空气、清爽的冰川蓝遥测界面与一目了然的蓝/红/黑雪道分级标识。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/first-person-ski-run-game · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
