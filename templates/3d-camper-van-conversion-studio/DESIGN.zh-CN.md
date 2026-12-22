---
name: "3D 露营车改装工作室"
name_en: "3D Camper Van Conversion Studio"
colors:
  topographic_sand: "#F4F1EA"
  warm_birch_panel: "#EAE4D7"
  chassis_carbon: "#171A1C"
  expedition_terracotta: "#C2592B"
  alpine_pine: "#2A5446"
  drafting_stone: "#D3CBB9"
typography:
  studio_brand_mark_section_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  module_catalog_inspector_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  axle_kg_loads_cog_coordinates_wh_power_autonomy_days_bom: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全幅 1440x900 改装工作室布局：顶部 52px 指令栏、左侧 260px 模块与饰面目录、中央分屏 3D 剖视 + 2D 重心平面视口、右侧 296px 选中模块 + 实时 GVWR 轴载平衡 + 离网自持 HUD。390x844 移动端在上方堆叠清晰的 46vh 3D/2D 切换画布，下方以标签页抽屉呈现模块、配重/电力与 BOM 清单。"
radius: "硬朗工业级克制规范：CAD 画布 2px、卡片与控件 6px、剖视模式与视角切换胶囊 999px。"
---

# 3D 露营车改装工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **等高线砂纸** `#F4F1EA` — 主工作区背景与 2D 蓝图底面
- **温润桦木板** `#EAE4D7` — 侧边栏、模块目录卡片与工程卡片
- **底盘碳黑** `#171A1C` — 主排版文字、车厢结构框架与高对比按钮
- **远征陶土** `#C2592B` — 当前选中态、重心准星强调色与主操作按钮
- **高山松绿** `#2A5446` — 正常 GVWR 配重平衡、太阳能发电曲线与电池健康徽章
- **制图石灰** `#D3CBB9` — 1px 建筑级细线与面板分隔线

## 字体排版
- **工作室品牌标识与区块标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **模块目录与检查器控件** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **轴载重 kg、重心坐标、Wh 功耗、自持天数与 BOM 清单** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：全幅 1440x900 改装工作室布局：顶部 52px 指令栏、左侧 260px 模块与饰面目录、中央分屏 3D 剖视 + 2D 重心平面视口、右侧 296px 选中模块 + 实时 GVWR 轴载平衡 + 离网自持 HUD。390x844 移动端在上方堆叠清晰的 46vh 3D/2D 切换画布，下方以标签页抽屉呈现模块、配重/电力与 BOM 清单。
- 圆角：硬朗工业级克制规范：CAD 画布 2px、卡片与控件 6px、剖视模式与视角切换胶囊 999px。

## 动效语言
- Three.js 相机在 3/4 剖视、车内漫游、车尾装备舱与车顶太阳能视角之间实现平滑阻尼运镜。
- 切换时触发车尾对开门与侧边遮阳篷的展开/收回动画。
- 任意编辑操作均触发实时重心十字准星平滑滑动及 24 小时电池 SOC 曲线即时重绘。

## 视觉与图像风格
100% 程序化 Three.js 远征厢车几何体、CanvasTexture 桦木/雪松/太阳能 PBR 贴图，以及锐利的 SVG 重心与电力遥测图表。

## 品牌语气
户外建筑级精密感、北欧远征工艺、清爽的技术遥测美学、零陈词滥调。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-camper-van-conversion-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
