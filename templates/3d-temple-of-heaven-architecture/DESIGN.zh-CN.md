---
name: "3D 天坛建筑"
name_en: "3D Temple of Heaven Architecture"
colors:
  celestial_cobalt: "#133B8C"
  palace_vermilion: "#9E211D"
  imperial_marble: "#EFECE4"
  dougong_gold: "#DFB454"
  malachite_azure: "#1F6B68"
  winter_slate: "#0F1827"
typography:
  monument_title_architectural_monograph_headings_annotations: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  camera_tabs_atmosphere_pills_cutaway_slider_export_studio: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  architectural_metrics_38m_height_28_pillars_3_tiers_cutaway: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全屏无边距 1440x900 3D 建筑舞台，顶部配精致的 50px 磨砂黑曜石顶栏（`[MONUMENT_TITLE]`、5 个机位胶囊、4 个氛围胶囊、`结构标注`、`导出影片`），底部配轻盈悬浮坞栏（`自动导览`、**`木构 X 光剖面` 滑块**、`冬日飞雪`、`古琴声景`），为建筑主体保留 >=80% 完全无遮挡视口。在 390x844 移动端整洁自适应。"
radius: "博物馆图志级精密质感：14px 深色玻璃条、999px 鎏金描边胶囊按钮、纤细极细分割线。"
---

# 3D 天坛建筑 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **天际钴蓝** `#133B8C` — 三重琉璃瓦屋面与激活态强调色
- **宫廷朱红** `#9E211D` — 28 根大漆木柱、隔扇门与仪礼点缀
- **皇家白玉** `#EFECE4` — 三层祈谷坛、汉白玉栏板与清晰浅色文字
- **斗拱鎏金** `#DFB454` — 鎏金宝顶、龙纹斗拱与主高亮色
- **孔雀石青** `#1F6B68` — 檐下彩画梁枋与室内藻井饰边
- **冬暮墨蓝** `#0F1827` — 磨砂玻璃 HUD 表面与暮色天空背景

## 字体排版
- **古建标题、建筑图志标题与结构标注** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **机位标签、氛围胶囊、剖面滑块与导出工作室** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **建筑测量参数（通高 38m、28 根柱、3 层坛台、剖切百分比）** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：全屏无边距 1440x900 3D 建筑舞台，顶部配精致的 50px 磨砂黑曜石顶栏（`[MONUMENT_TITLE]`、5 个机位胶囊、4 个氛围胶囊、`结构标注`、`导出影片`），底部配轻盈悬浮坞栏（`自动导览`、**`木构 X 光剖面` 滑块**、`冬日飞雪`、`古琴声景`），为建筑主体保留 >=80% 完全无遮挡视口。在 390x844 移动端整洁自适应。
- 圆角：博物馆图志级精密质感：14px 深色玻璃条、999px 鎏金描边胶囊按钮、纤细极细分割线。

## 动效语言
- 实时平滑的建筑剖面切开动画，展现内部 28 柱榫卯木构骨架与鎏金藻井穹顶。
- 随风飘散的冬日雪花、暮色中温暖摇曳的宫灯火光，以及动态定向日光/天空氛围过渡。
- 在中轴御道、三重飞檐、白玉丹陛、木构剖面与穹顶曼陀罗之间丝滑阻尼运镜。

## 视觉与图像风格
100% 纯程序化 Three.js PBR 钴蓝琉璃陶瓷瓦、汉白玉雕花栏板、朱红木柱、彩画斗拱，以及 2 倍高清图版 PNG 导出。

## 品牌语气
皇家博物馆建筑图志风格：严谨的仪礼对称感、深邃的钴蓝与朱红威仪、沉静典雅的象牙白排版，以及宁和空灵的声景氛围。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-temple-of-heaven-architecture · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
