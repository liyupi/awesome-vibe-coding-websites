---
name: "落沙物理玩具"
name_en: "Falling Sand Physics Toy"
colors:
  dark_slate_canvas: "#15171C"
  studio_porcelain: "#F6F7F9"
  lab_ink: "#15171C"
  molten_lava: "#FF4D1A"
  alpine_water: "#3B9EFF"
  neon_acid: "#B8FF2E"
typography:
  brand_wordmark_scene_titles: { family: "Space Grotesk", weights: [600, 700] }
  material_labels_tooltips: { family: "Inter", weights: [400, 500, 600] }
  particle_counter_fps_brush_size: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "清透浅色顶部仪表栏、居中通宽深板岩灰模拟画布，以及符合人体工学的 16 元素调色盘 + 画笔 / 场景控制区，在 1440×900 与 390×844 下均完整适配。"
radius: "14px 深色模拟画布外框配 1px 板岩细线边框；全部 16 种元素采用触感胶囊色块。"
---

# 落沙物理玩具 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深板岩模拟画布** `#15171C` — 高对比度的元胞自动机模拟反应舱
- **实验室瓷白** `#F6F7F9` — 清透浅色页面外壳与工具栏表面
- **实验墨黑** `#15171C` — 高对比度文字与当前工具描边
- **炽热熔岩橙** `#FF4D1A` — 鲜活熔岩、火焰与高温热力高亮
- **高山溪水蓝** `#3B9EFF` — 灵动水流与水系反应像素
- **霓虹强酸绿** `#B8FF2E` — 腐蚀性强酸像素与活跃反应徽章

## 字体排版
- **品牌字标与场景标题** — Space Grotesk（OFL），字重 600/700。请自托管字体文件。
- **元素标签与提示说明** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **粒子计数器、FPS 与画笔尺寸** — JetBrains Mono（OFL），字重 500/600。请自托管字体文件。

## 间距与圆角
- 间距：清透浅色顶部仪表栏、居中通宽深板岩灰模拟画布，以及符合人体工学的 16 元素调色盘 + 画笔 / 场景控制区，在 1440×900 与 390×844 下均完整适配。
- 圆角：14px 深色模拟画布外框配 1px 板岩细线边框；全部 16 种元素采用触感胶囊色块。

## 动效语言
- 首帧即已奔涌流动的连续 60fps 涌现式粒子物理仿真。
- 在相邻指针事件之间平滑插值绘制笔触，确保快速挥笔依然绘出连贯无断层的粒子流。
- 一键切换实时温度热力图色带视图，直观对比炽热熔融热点与冰蓝低温区。
- 在 prefers-reduced-motion 偏好下温和降低仿真步进频率，同时保持单步演进与完整绘制响应灵敏。

## 视觉与图像风格
100% 实时像素级锐利 HTML5 Canvas ImageData 元胞自动机画面，每颗微粒均具备鲜活的微色差质感。

## 品牌语气
富有触感的科学实验室极简风——清透浅色仪表工具栏与绚丽发光的元素像素形成强烈视觉对比。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/falling-sand-physics-toy · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
