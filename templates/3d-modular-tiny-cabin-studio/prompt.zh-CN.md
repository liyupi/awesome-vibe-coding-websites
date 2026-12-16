> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 模块化微型小屋工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造一个令人惊叹、具有 Kinfolk 专著级质感的 Three.js 3D 模块化微型小屋建筑工作室，展示 '[CABIN_MODEL]'（'[ORIGIN_LINE]'，[CURRENCY]）。整体风格采用温暖的北欧石亚麻色（`#F3F0EA`）、云杉炭黑（`#191E1C`）、风化耐候钢余烬色（`#B85532`）与松木鼠尾草绿（`#325849`），将一座细节丰富的离网建筑木屋置于雕塑感地形基座之上，周围环绕风格化的建筑常绿树、花岗岩巨石与砾石抵达平台。用户可自定义：(1) 4 种独特的建筑占地形态（28m² 独石工作室、42m² 高山阁楼 A 字架、56m² 悬挑玻璃亭、68m² 双舱庭院带木构连廊）；(2) 外部工艺与模块——4 种程序化 PBR 覆层（烧杉板炭化雪松、原生西伯利亚落叶松、风化耐候钢、哑光直立锁边锌）、屋顶几何（单坡棚顶 / 双坡 / 蝶形）、玻璃比例（标准 / 全景转角 / 落地幕墙带动态滑动露台门）、悬挑木平台（`None / Front / Wrap-Around + Cedar Soaking Tub!`）、屋顶双面太阳能阵列（`0–6.4 kW`），以及带温暖发光烟道与余烬的燃木壁炉；(3) **4 种氛围季节生态区**，全面改变整个灯光系统、地形地面材质、植被色调与室内暖光光晕（`Alpine Golden Hour`、`Nordic Pine Snow Twilight`、`Coastal Granite Mist`、`Autumn Birch Morning`），外加一键**室内剖切开关**，干净利落地抬升屋顶，露出温暖桦木内衬的精装室内（平台床、紧凑厨房、壁炉、橡木餐桌）！；(4) **实时建筑物理与交钥匙预制引擎**，计算墙体/屋顶热阻 R 值、被动房气密等级、年采暖 kWh、太阳能离网自给率 %、吊装/运输就绪度，以及逐项交钥匙工厂 + 基础定价；以及 (5) 同步的 2D 建筑平面与立面视图 + 离线导出（2x 建筑专著 PNG、2D 平面 SVG、JSON 构建存档/读取，以及 `@media print` 预制委托档案 PDF）。

- 受众：预制小屋建造商、豪华露营与精品酒店开发商、住宅建筑师，以及委托建造离网度假居所的land-owners。
- 目标：打造一个情感磁性的 3D 建筑配置器，具备氛围灯光生态区与透明的建筑物理 + 交钥匙定价，驱动即时买家询盘。
- 基调：北欧建筑专著：静谧的温暖、诗意的日光与暮光辉光、严谨的建筑科学遥测。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/ 下架构 14+ 个模块化 TypeScript 文件（cabinModel.ts、buildingPhysics.ts 计算精确的围护结构表面积、根据保温等级与玻璃占比计算复合 U 值和 R 值、跨气候区的年供暖负荷 kWh、屋顶太阳能发电量 kWh 与自给率 %，以及逐项列出的交钥匙预制 BOM；pbrMaterials.ts 程序化 CanvasTexture 炭化 Shou Sugi Ban 竖向木板、暖金色落叶松、直立锁边锌肋、Corten 锈蚀、桦木内饰胶合板与雪/苔藓/花岗岩地形贴图；cabinGeometry.ts 构建全部 4 种建筑占地轮廓，包含螺旋钢桩、倒角木框架、双层/三层反射玻璃、滑动露台门、雪松木甲板 + 浸泡浴缸、屋顶太阳能板、发光室内壁炉与温暖桦木室内家具；scene3d.ts 包含 4 套生物群系光照/天空/雾效装置、建筑针叶树/桦树、柔和阴影、平滑屋顶剖切抬升动画与相机预设）、src/presets/（editions.ts）、src/store/（cabinStore.ts 含 50 步撤销/重做）、src/components/（TopBar.tsx、Viewport3D.tsx、FloorplanElevation2D.tsx、ConfiguratorRail.tsx、CommissionDossierView.tsx）和 src/exporters/（exportCabin.ts）。
  - 打开时呈现标志性的 56m² Charred Cedar & Glass Pavilion，场景为 Alpine Golden Hour（温暖的长向定向阳光斜掠过竖向炭化木材，在悬挑雪松木甲板上投下清晰的松树阴影，温暖的琥珀色室内灯光透过全景玻璃柔和发光！）。
  - 实现完整的离线导出：2x 建筑专著 PNG 渲染（带低调的衬线体图注与 m²/R-Value/Price 信息条）、2D 平面图与立面图 `.svg`、JSON 配置保存/加载，以及 `@media print` 预制委托档案 PDF。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下，对全部 4 种小屋占地轮廓、全部 4 种季节性生物群系（含 Snow Twilight！）、Interior Roof Cutaway、Sliding Glass Door 开关以及导出功能进行全面验证，确保零控制台错误。

## 变量
- [BRAND] — Cabin studio 品牌（默认：“FjordHus”）。虚构的装配式建筑预制小屋品牌
- [CABIN_MODEL] — 默认小屋系列（默认：“Solvik 56 Pavilion”）。初始加载的模块化小屋标题
- [ORIGIN_LINE] — 工艺来源文案（默认：“Prefabricated · Nordic Timber”）。副标题工艺说明
- [CURRENCY] — 委托货币（默认：“USD”）。交钥匙定价的货币代码
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-modular-tiny-cabin-studio（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-modular-tiny-cabin-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
