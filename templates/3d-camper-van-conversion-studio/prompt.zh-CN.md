> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D Camper Van Conversion Studio

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 构建一个超复杂、工业设计级的三维露营车改装与离网改装工作室，预载 '[BUILD_TITLE]'（[WHEELBASE_CLASS]，[CURRENCY]）。以温暖的地形图羊皮纸色、探险橄榄绿、阳极氧化钛和篝火陶土色为框架，它融合四种同步模式：分屏工作室（Three.js 3D 剖切 + 2D 平面图与重量重心叠加）、全 3D 剖切展厅、离网电力与用水自主实验室，以及改装厂 BOM 与建造规格。用户可在 3 种通用轴距外壳（Compact 144WB、Long 170WB、Extended 170EXT）之间选择，切换外观剖切（Full Shell / Side Cutaway / Open Interior + 动画后双开门与可展开侧遮阳篷），放置/替换/旋转 20 个吸附网格内饰与车顶模块（固定平台床、可转换餐区、雪松板条天花板、带胡桃木砧板的电磁炉厨房、85L 冰箱、紧凑湿浴淋浴、400Ah–800Ah LiFePO4 电池组、400W–800W 车顶太阳能阵列、120L 轮拱水箱、柴油舱暖器、装备车库滑出托盘），对照 GVWR 限值实时监控前/后/左/右轴重量分布，并配有真实的 2D 重心十字准线，模拟每日电器 Wh 消耗与太阳能 + 交流发电机充电在 Sun/Cloudy/Winter 配置下的表现，切换 4 种材质调色板（Baltic Birch & Felt、Charred Cedar & Matte Black、Desert Bamboo & Brass、Alpine Aluminum & Wool），并导出 2x PNG 渲染图、带尺寸标注的 2D SVG 平面图、JSON 配置和可打印的改装厂建造表。

- 受众：定制露营车改装厂、DIY 越野改装者、户外装备品牌和探险车辆买家。
- 目标：将令人惊叹的 Three.js 剖切工业设计与真实的重量平衡和离网电力工程计算器相结合，让买家感到已准备好委托建造。
- 基调：户外建筑级精度、北欧探险工艺、干净的技术遥测、零陈词滥调。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/space-grotesk（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/（vanModel.ts、physicsCoG.ts 根据每个模块的 kg 质量和 xyz 质心计算精确的前/后/左/右轴载荷及 GVWR 安全余量、powerWaterSim.ts 建模 24 小时 Wh 电池 SOC 曲线、按季节的太阳辐照度、发电机驱动小时数与淡水天数、materialsPbr.ts 程序化生成桦木/胡桃木/毛毡/花纹钢板/太阳能电池 CanvasTextures、scene3d.ts）、src/presets/（builds.ts 包含 4 个完整探险改装方案和 20 个目录模块）、src/store/（vanStore.ts 支持 50 步撤销/重做）、src/components/（TopBar.tsx、ModuleCatalog.tsx、Viewport3D.tsx、BlueprintCoG2D.tsx、ElectricalWaterLab.tsx、InspectorPanel.tsx、BuildSheetView.tsx）和 src/exporters/（exportVan.ts）中架构 14+ 个 TypeScript 模块。
  - 在 src/engine/scene3d.ts 中，构建一个流畅雕塑感的通用高顶探险厢式车底盘（轮拱、带胎面花纹肋的全地形轮胎、前排驾驶舱座椅、带单晶硅太阳能板的行李架、后梯、侧遮阳篷、铰链后门），并对驾驶员/乘客侧壁和车顶进行清晰的剖切裁剪/隐藏，使木条内饰、屠夫块厨房台面、编织床垫、电池柜和暖色 LED 筒灯在第 1 帧就呈现博物馆级效果。
  - 在 src/components/BlueprintCoG2D.tsx 中，渲染交互式 2D 俯视厢式车平面图，显示轮拱、前排驾驶舱、可拖拽吸附模块、外部毫米尺寸，以及随模块移动动态变化的实时计算重心（Center-of-Gravity）标线。
  - 在 src/components/ElectricalWaterLab.tsx 中，渲染实时 24 小时荷电状态（%）SVG 面积图 + 太阳能/发电机/电器 Wh 瀑布分解图 + 交互式电器使用滑块（Induction、Fridge、Starlink-style Sat Dish、Heater、Laptop、Roof Fan）和自主天数读数。
  - 实现离线导出：2x 工作室 PNG 渲染、带尺寸标注和 CoG 标记的 2D SVG 厢式车平面图、JSON 构建保存/加载，以及可打印的 @media print 改装商构建表和 BOM。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下，跨剖切模式、后门动画、模块放置、电气实验室和导出功能进行全面验证，确保零控制台错误。

## 变量
- [BRAND] — 改装工作室名称（默认：“Vandra Upfitters”）。虚构的越野改装品牌
- [BUILD_TITLE] — 默认改装方案名称（默认：“170WB Nordic Expedition”）。初始加载的厢式车布局名称
- [WHEELBASE_CLASS] — 底盘轴距标签（默认：“Long 170WB High-Roof”）。通用厢式车轴距类别（不含汽车厂商品牌）
- [CURRENCY] — 改装清单货币（默认：“USD”）。用于 BOM 定价的货币代码
- [CREDIT] — 在页脚保留一个小号“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-camper-van-conversion-studio（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-camper-van-conversion-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
