---
name: "3D 模块化户外雪松桑拿桶定制官网"
name_en: "3D Modular Tiny Sauna Barrel Studio"
rounded: "full"
colors:
  warm_birch_paper: "#F4EFE7"
  linen_drafting_card: "#FCF9F4"
  blackened_forge_steel: "#1C1E21"
  hearth_ember_clay: "#C2582C"
  oiled_red_cedar: "#B87A4B"
  nordic_pine_spruce: "#2E473D"
  limestone_hairline: "#DCD4C6"
  weathered_stone_ink: "#655F56"
typography:
  storefront_section_architectural_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  editorial_descriptions_controls_quote_drawer: { family: "Inter", weights: [400, 500, 600] }
  thermal_telemetry_dimensions_kw_ratings_pricing: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "舒展的北欧疗愈建筑版式居中约束在 max-w-[1380px]，桌面端左右留白 24px–32px，配利落 1px 石灰细线边框（#DCD4C6）与充裕纵向区块呼吸感（桌面端 72px–96px、移动端 48px）。桌面端首屏采用 60%/40% 左右分栏 3D 定制器，在 390x844 移动端干净转为纵向堆叠（顶部 ~370px 交互式 3D 桑拿视窗，下方配置面板），零水平溢出。"
radius: "14px 3D 户外桑拿舞台外框与建筑卡片、10px 配置选项砖块与木纹色块、9999px 氛围胶囊、机位预设胶囊与报价袋计数徽章。"
---

# 3D 模块化户外雪松桑拿桶定制官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖桦纸底** `#F4EFE7` — 带柔和矿物羊皮纸温润感的北欧疗愈主页面底色
- **亚麻制图卡** `#FCF9F4` — 抬升态定制侧栏、热力学实验工作台、材质展卡与滑出式报价抽屉表面
- **锻黑钢墨** `#1C1E21` — 主展示标题、工业黑化钢箍呼应色、主行动按钮与图纸线条墨色
- **炉火陶红** `#C2582C` — 标志性温暖炉火强调色，用于发光炉体状态、升温曲线描边与激活徽章
- **润油红雪松** `#B87A4B` — 西部红雪松木材色块基调与温暖舱内漫反射光晕点缀
- **北欧松林绿** `#2E473D` — 沉静北欧疗愈云杉绿，用于热效率认证指标、林间氛围胶囊与质保勾选
- **石灰细线** `#DCD4C6` — 利落 1px 工业制图边框、配置选项分隔线与剖面蓝图框线
- **风化石灰字** `#655F56` — 次级建筑规格说明、遥测单位标签与克制注释文案

## 字体排版
- **商店与区块建筑风标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **编辑正文、定制控件与报价抽屉界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **热力学遥测、尺寸、千瓦功率与价格数字** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：舒展的北欧疗愈建筑版式居中约束在 max-w-[1380px]，桌面端左右留白 24px–32px，配利落 1px 石灰细线边框（#DCD4C6）与充裕纵向区块呼吸感（桌面端 72px–96px、移动端 48px）。桌面端首屏采用 60%/40% 左右分栏 3D 定制器，在 390x844 移动端干净转为纵向堆叠（顶部 ~370px 交互式 3D 桑拿视窗，下方配置面板），零水平溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 Three.js WebGL PBR 户外雪松桑拿渲染 + 程序化 HTML5 Canvas 微距木纹材质卡 + 精致建筑 SVG 工程剖面蓝图与实时升温曲线图。零外部摄影图、零图库外链、零外部 HDRI/GLTF 文件。

## 形状与圆角
- 圆角规范：14px 3D 户外桑拿舞台外框与建筑卡片、10px 配置选项砖块与木纹色块、9999px 氛围胶囊、机位预设胶囊与报价袋计数徽章。（规范档位：`full`）

## 动效语言
- 实时 60fps Three.js 户外桑拿场景，雪松舱内暖色炉火余烬点光源轻缓呼吸、高温桑拿石泛起微红热辉、炉体或烟囱上方漂浮克制热浪微粒，切换造型、木色、玻璃后墙与庭院氛围时瞬时无闪烁更新。
- 4 组精选观察机位（3/4 Exterior、Panoramic Glass、Interior Hearth、Top Footprint）间采用 520ms 三次贝塞尔平滑过渡，指针拖拽时无缝交还阻尼 OrbitControls 掌控。
- 热力学遥测实验室内的实时 SVG 升温曲线插值：拖动户外环境温度滑块（-20°C 至 +25°C）或切换电热炉/燃木炉，实时重算并平滑演进 45 分钟升温曲线与 90°C 目标达温标记。
- 配置胶囊与材质色块提供利落 180ms 反馈（scale-[0.98] 按压微触感），取消静音后配合细腻 Web Audio 木质轻点与炉火暖声。
- 遵循 prefers-reduced-motion，暂停微弱火星/蒸汽粒子漂浮并收敛机位切换动画，同时保留完整 3D 拖拽旋转与定制交互。

## 品牌语气
静谧北欧疗愈暖纸编辑质感与精工黑化钢构件建筑美学交融：温润亚麻石纸、润泽红雪松木纹、炭火暖光与利落毫米级工程严谨度。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-modular-tiny-sauna-barrel-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
