---
name: "体素沙盒建造游戏"
name_en: "Voxel Sandbox Building Game"
colors:
  mint_turf: "#86E3CE"
  peach_sand: "#FFD3B6"
  coral_tile: "#FF8B94"
  buttercream_plaster: "#FFF3C4"
  lavender_stone: "#C9B6F2"
  glow_lantern: "#FFE066"
  lagoon_water: "#6ED3FF"
  plum_hud: "#1F1A2E"
typography:
  title_tool_labels: { family: "Fredoka", weights: [500, 600, 700] }
  coordinates_seed_shortcuts: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100vw × 100dvh 3D 画布，搭配利落的顶部栏、底部 12 格糖果材质快捷栏以及可折叠的世界/区域建造浮层。"
radius: "HUD 胶囊、快捷栏材质块与世界种子抽屉统一采用 10px 圆角。"
---

# 体素沙盒建造游戏 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **薄荷草皮绿** `#86E3CE` — 起伏柔和的粉彩草方块
- **蜜桃沙滩橙** `#FFD3B6` — 湖畔沙滩方块与温暖日落天光
- **珊瑚屋瓦红** `#FF8B94` — 小屋斜屋顶与底部快捷栏当前选中描边
- **奶油灰泥黄** `#FFF3C4` — 小屋外墙与明亮粉彩小径
- **薰衣草石紫** `#C9B6F2` — 崖壁、洞穴拱门与阶梯石砌结构
- **暖光灯笼黄** `#FFE066` — 配合动态 Three.js PointLights 在夜晚点亮场景的自发光方块
- **潟湖水波蓝** `#6ED3FF` — 可向相邻低处空气格局部流动的半透明水方块
- **梅子深紫 HUD** `#1F1A2E` — 半透明深梅子色 HUD 胶囊（rgba(31,26,46,0.82)），搭配洁白与蜜桃色点缀

## 字体排版
- **标题与工具标签** — Fredoka（OFL），字重 500/600/700。请自托管字体文件。
- **坐标、种子与快捷键** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：全屏 100vw × 100dvh 3D 画布，搭配利落的顶部栏、底部 12 格糖果材质快捷栏以及可折叠的世界/区域建造浮层。
- 圆角：HUD 胶囊、快捷栏材质块与世界种子抽屉统一采用 10px 圆角。

## 动效语言
- 顺滑的第一人称行走/跳跃重力与自由飞行移动，伴随清脆的方块放置/破坏反馈。
- 动态日落/日间/夜晚天空穹顶与平行光过渡，夜晚时发光灯笼自动提亮照耀村落。
- 遵循 prefers-reduced-motion 偏好，禁用细微的待机镜头晃动。

## 视觉与图像风格
100% 程序化生成的 Three.js 粉彩体素几何体，包含面剔除区块、顶点烘焙拐角环境光遮蔽、柔和暖调日落雾效、半透明水体与天空玻璃材质，以及发光小屋灯笼——零外部贴图。

## 品牌语气
轻快、富有触感的建筑微缩模型暖意——柔和黏土色系、利落的等宽工具栏与毫不费力的创作心流。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/voxel-sandbox-building-game · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
