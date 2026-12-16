> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 电动自行车车架配置器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造一个极致清晰、受 Braun/Dieter-Rams 启发的 Three.js 3D 定制电动自行车配置器，展示 '[BIKE_MODEL]'（'[SPEC_TAG]'，[CURRENCY]）。整体置于温暖的建筑工作室浅灰（`#F2F1EE`）、哑光铝面板（`#E6E5E0`）、工业石墨（`#15171A`）、信号朱红（`#D94524`）与电池电量翠绿（`#15803D`）之中，将一辆流畅的程序化 3D 电动自行车置于带柔和阴影的影棚无缝背景展台上，配有阻尼转台环绕与细微的可选车轮/曲柄驱动动画。功能包括：(1) 3 种截然不同的参数化 3D 车架架构（`Urban Step-Through`、`All-Road Gravel Diamond`、`Compact Utility Cargo`，后者带加长后货架与重型轮胎）+ 车架尺寸（`S / M / L / XL`，细微调整几何 stack/reach 与骑行者适配指示）；(2) 完整的机械与配件定制——6 种触感 PBR 车架饰面（British Racing Moss、Raw Brushed Alloy、Signal Clay、Obsidian Carbon、Warm Titanium、Matte Chalk）、坐垫与握把（`Tan Saddle Leather`、`Charcoal Alcantara`、`Terracotta`）、传动系统（`Carbon Belt + Mid-Drive 85Nm` 对比 `Hub-Drive 55Nm`）、电池组（`480Wh Integrated` 对比 `720Wh Long-Range` + 可选 `250Wh Range Extender Bottle`）、轮胎（`Urban Slick`、`Gravel Tanwall`、`All-Terrain Wide`），以及模块化硬件开关（`Front Porteur Rack`、`Rear Pannier Rack`、`Full Matte Fenders`、`Integrated Halo LED Lighting`）；(3) **工作室日光 vs 城市黄昏光照切换**（切换到戏剧性的暮色工作室模式，集成式齐平 LED 前灯光束与 Ruby 尾灯条将逼真点亮！）+ **组件标注热点**开关，指出电机、电池、皮带传动与液压碟刹盘；(4) **真实基于物理的续航、爬坡扭矩与骑行者适配模拟器**——真实滚动阻力 + 空气阻力 + 重力坡度功率物理，计算精确助力续航（`km / mi`）、最大可爬坡度（`%`）、整车总重量（`kg`）、电机扭矩（`Nm`）以及 0–25 km/h 冲刺时间，覆盖可交互的骑行者身高/体重、助力模式（`Eco / Tour / Boost`）与地形（`Flat City / Rolling Hills / Steep Alpine`）控件，并配有可交互的 SVG **续航 vs 地形坡度曲线**；以及 (5) 实时定制报价 + 离线导出（2x 工作室规格海报 PNG、带尺寸标注的车架几何 SVG、JSON 配置保存/加载，以及 `@media print` 定制配置单 PDF）。

- 受众：E-bike DTC 品牌、工业产品设计师、城市出行初创公司与定制自行车买家。
- 目标：交付一款旗舰级工业设计 3D 车辆配置器，将雕塑级产品工艺与真实的续航/扭矩物理以及清晰的转化定价相结合。
- 基调：德国/北欧工业设计工作室：克制的哑光表面、清晰的工程标注、零花哨的游戏霓虹。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/（bikeModel.ts、cyclingPhysics.ts 真实空气动力学 + 滚动 + 重力爬坡功率物理，计算精确的 Wh/km、续航 km/mi、最大可持续爬坡坡度 %、整车质量 kg 与骑行者 stack/reach 人体工学适配、materialsPbr.ts 程序化拉丝合金、碳纤维编织、棕边轮胎胎面与缝线皮革 CanvasTextures、bikeGeometry.ts 通过平滑的 TubeGeometry/LatheGeometry/ExtrudeGeometry 塑造真实比例的自行车车架，包含前叉叶片、把立、座舱握把、雕塑感坐垫、曲柄组 + 皮带环、辐条轮圈、通风刹车盘、货架、挡泥板与发光的齐平 LED 光环前灯/尾灯、scene3d.ts 影棚 cyclorama 阴影捕捉器、Studio Day 与 Urban Dusk 灯光装置、平滑车轮旋转测试开关与相机预设 Hero 3/4、Side Profile、Cockpit Close-Up、Drivetrain）、src/presets/（editions.ts 含 4 款签名配置）、src/store/（bikeStore.ts 含 50 步撤销/重做）、src/components/（TopBar.tsx、Viewport3D.tsx、ConfiguratorRail.tsx、RangePhysicsPanel.tsx、GeometrySvgSpec.tsx）和 src/exporters/（exportBike.ts）中架构 14+ 个模块化 TypeScript 文件。
  - 确保自行车车架比例（轴距、头管角度 ~71°、座管角度 ~73°、五通下沉量、前叉偏移量、坐垫与车把高度）看起来像真实的 €4,000 欧洲工业电动自行车一样具有真实的工程感！
  - 实现完整的离线导出：2x Studio Spec Poster PNG（将清晰的 3D 渲染与衬线/无衬线字体型号印章、重量 kg、续航 km、扭矩 Nm 与价格合成）、2D Frame Geometry SVG、JSON 构建保存/加载，以及 `@media print` Custom Commission PDF。
  - 在 Playwright 中以 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 进行全面验证，覆盖全部 3 种车架架构、PBR 饰面、货架/挡泥板、Urban Dusk LED 灯光、Range/Grade 物理面板和导出功能，且控制台零错误。

## 变量
- [BRAND] — 电动自行车品牌名（默认：“VeloNord”）。虚构的工业风电动自行车品牌
- [BIKE_MODEL] — 主推车型系列（默认：“Series 04 All-Road”）。默认加载的电动自行车配置
- [SPEC_TAG] — 传动系统标语（默认：“Carbon Belt · 85 Nm Mid-Drive”）。技术规格副标题
- [CURRENCY] — 佣金货币（默认：“USD”）。电动自行车定价的货币代码
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-electric-bike-frame-configurator（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-electric-bike-frame-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
