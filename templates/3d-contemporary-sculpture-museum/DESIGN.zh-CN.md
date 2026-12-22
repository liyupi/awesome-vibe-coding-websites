---
name: "3D 当代雕塑博物馆"
name_en: "3D Contemporary Sculpture Museum"
colors:
  museum_travertine: "#F3EFE6"
  gallery_paper: "#FAF8F3"
  deep_bronze_ink: "#211D18"
  ultramarine_exhibition: "#1E3AF0"
  gallery_terracotta: "#C95236"
  brushed_sculpture_brass: "#CFA14E"
  limestone_hairline: "#DDD6C8"
typography:
  museum_title_exhibition_name_artwork_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  curatorial_essays_controls_gallery_signage: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  gallery_room_numbers_01_05_dimensions_light_kelvin: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "1440x900 满幅 3D 建筑展厅视口，四周点缀半透明毛玻璃美术馆 HUD 控件（不遮挡日光中庭）；390x844 移动端优雅适配为可滑动底部装置卡与紧凑顶部光影切换栏。"
radius: "静谧美术馆几何比例：悬浮 HUD 卡片 14px，展品编号胶囊 999px，建筑轮廓棱角利落。"
---

# 3D 当代雕塑博物馆 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **美术馆洞石** `#F3EFE6` — 沐浴日光的建筑展厅墙面、地面漫射光与沉静 UI 底色
- **画廊宣纸白** `#FAF8F3` — 策展展签抽屉、平面图卡片与展览画册纸面
- **深青铜墨色** `#211D18` — 编辑衬线大标题、展台投影与主要正文文字
- **展览群青蓝** `#1E3AF0` — 当前装置编号徽章、平面图焦点圆点与导览提示色
- **展厅陶土红** `#C95236` — 温暖建筑点缀色、雕塑高光与光影模式指示器
- **拉丝雕塑黄铜** `#CFA14E` — 金属 3D 雕塑反光与细腻美术馆装饰标线
- **石灰岩细线** `#DDD6C8` — 1px 展厅分割线与轻盈 HUD 边框

## 字体排版
- **展馆名称、展览主题与雕塑作品标题** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **策展评述、控制按钮与展厅导视文字** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **展位编号（01-05）、作品尺寸与色温开尔文读数** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 满幅 3D 建筑展厅视口，四周点缀半透明毛玻璃美术馆 HUD 控件（不遮挡日光中庭）；390x844 移动端优雅适配为可滑动底部装置卡与紧凑顶部光影切换栏。
- 圆角：静谧美术馆几何比例：悬浮 HUD 卡片 14px，展品编号胶囊 999px，建筑轮廓棱角利落。

## 动效语言
- 点击雕塑或按下数字键 1–5 / 上一件与下一件时，Three.js 相机以丝滑三次缓动轨迹在中庭全景与 5 件雕塑之间优雅滑行。
- 动态装置保持令人沉醉的缓慢律动（缓缓自转的黄铜莫比乌斯环带、波浪式摆动的钟摆球阵、柔和呼吸的发光声学光环）与缓慢漂移的体积天窗光束。
- 在晨光天窗（修长温暖对角线阴影）、正午禅意（利落顶光建筑感）与夜场射灯（深邃洞石私密聚焦光斑）之间平滑过渡光影氛围。
- 完整遵循 prefers-reduced-motion，在冻结装置闲置旋转的同时保持相机导览切换干脆利落。

## 视觉与图像风格
100% 程序化 Three.js 日光粗野主义洞石美术馆中庭，包含内凹壁龛、格栅混凝土天窗光束、温润地面倒影、观展长凳以及陈列在石灰岩基座上的 5 件核心雕塑作品。

## 品牌语气
建筑级静谧感、策展学术知性、温润画廊日光、克制内敛的美术馆平面排版。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-contemporary-sculpture-museum · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
