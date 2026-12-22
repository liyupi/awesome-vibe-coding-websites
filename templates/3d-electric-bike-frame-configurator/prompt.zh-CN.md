> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 电动自行车车架配置器

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余设计、布局与交互规范保持不变。

## 简介
为 [BRAND] 打造一款受博朗/迪特·拉姆斯工业美学启发的超清晰 Three.js 3D 定制电动自行车配置器，展示「[BIKE_MODEL]」（「[SPEC_TAG]」，[CURRENCY]）。以温暖建筑影棚浅灰（`#F2F1EE`）、哑光铝板（`#E6E5E0`）、工业石墨（`#15171A`）、信号朱红（`#D94524`）与电量翠绿（`#15803D`）为视觉基调，在带柔和阴影的影棚无影墙转台底座上呈现一台流畅的程序化 3D 电动自行车，支持阻尼旋转观察及可选的车轮/曲柄运转演示。核心特性包括：（1）3 种截然不同的参数化 3D 车架架构（`城市跨步车架`、`全路况砾石菱形车架`、`紧凑实用载货车架` 配加长后货架与重载轮胎）+ 车架尺码（`S / M / L / XL`，微调几何 Stack/Reach 尺寸并同步更新骑行贴合度指示）；（2）全维度机械与配件定制——6 款富有触感的 PBR 车架涂装（英伦赛车苔绿、原色拉丝铝合金、信号陶土、曜石碳纤、暖灰钛金属、哑光粉笔白）、坐垫与把套（`焦糖马鞍皮`、`炭黑 Alcantara`、`赤陶色`）、驱动系统（`碳纤维皮带 + 85Nm 中置电机` vs `55Nm 轮毂电机`）、电池组（`480Wh 隐藏内置` vs `720Wh 长续航` + 可选 `250Wh 增程水壶电池`）、轮胎（`城市光头胎`、`砾石黄边胎`、`全地形宽胎`）以及模块化功能件开关（`前部载物架`、`后部驮包架`、`全包哑光泥瓦`、`嵌入式光环 LED 照明`）；（3）**影棚日光 vs 城市暮色灯光切换**（切入富有戏剧性的暮色影棚模式后，车架嵌入式齐平 LED 前照灯束与红宝石尾灯条会真实点亮！）+ **核心组件标注热点**开关，指示电机、电池、皮带传动与液压碟刹转子；（4）**基于真实物理的续航、爬坡扭矩与骑行贴合度模拟器**——以真实滚阻 + 气动风阻 + 重力坡度功率物理公式，依据交互式骑手身高/体重、助力模式（`节能 / 巡航 / 爆发`）与路况地形（`平坦城市 / 起伏丘陵 / 陡峭山路`）实时测算精确助力续航（`km / mi`）、最大可攀爬坡度（`%`）、整车质量（`kg`）、电机扭矩（`Nm`）与 0–25 km/h 加速时间，并绘制交互式 SVG **续航-坡度关系曲线**；以及（5）实时定制报价 + 纯离线导出（2x 影棚规格海报 PNG、带尺寸标注的 2D 车架几何 SVG、JSON 配置存取以及 `@media print` 定制装车单 PDF）。

- 目标受众：电动自行车 DTC 品牌、工业产品设计师、城市出行创业团队以及追求定制骑行体验的买家。
- 核心目标：交付一款旗舰级工业设计 3D 载具配置器，将雕塑般的产品工艺、真实的续航/扭矩物理计算与清晰的转化报价融为一体。
- 语调风格：德国/北欧工业设计工作室风格：克制的哑光金属表面、清晰的工程标注，零廉价电竞霓虹。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 规划 14+ 模块化 TypeScript 文件，分布在 src/engine/（bikeModel.ts；cyclingPhysics.ts 真实气动 + 滚阻 + 重力爬坡功率物理计算精确 Wh/km、续航 km/mi、最大持续爬坡度 %、整车质量 kg 与骑手 Stack/Reach 人机工学贴合度；materialsPbr.ts 程序化拉丝铝合金、碳纤编织纹、黄边胎面与缝线皮革 CanvasTexture；bikeGeometry.ts 通过平滑 TubeGeometry/LatheGeometry/ExtrudeGeometry 雕琢比例精准的自行车架，含前叉叶片、把立、把套、雕塑感坐垫、牙盘与皮带轮、辐条轮圈、通风碟刹盘、前后货架、泥瓦及发光齐平 LED 光环前/尾灯；scene3d.ts 影棚无影墙阴影承接面、影棚日光与城市暮色双布光方案、平滑轮组运转测试开关及 3/4 主视角、正侧视图、驾驶舱特写、传动特写机位预设）、src/presets/（editions.ts 内置 4 套经典定制方案）、src/store/（bikeStore.ts 支持 50 步撤销/重做）、src/components/（TopBar.tsx、Viewport3D.tsx、ConfiguratorRail.tsx、RangePhysicsPanel.tsx、GeometrySvgSpec.tsx）以及 src/exporters/（exportBike.ts）。
  - 严格把控车架几何比例（轴距、约 71° 头管角、约 73° 座管角、五通下沉量、前叉偏移、坐垫与车把高度），使其呈现真正 €4,000 级欧洲工业设计电动自行车的精准工程质感！
  - 实现完整纯离线导出：2x 影棚规格海报 PNG（将高清 3D 渲染与衬线/无衬线型号印记、整备质量 kg、续航 km、扭矩 Nm 与价格合成一体）、2D 车架几何蓝图 SVG、JSON 配置保存/读取以及 `@media print` 定制委单 PDF。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 全面验证全部 3 种车架架构、PBR 涂装、货架/泥瓦、城市暮色 LED 灯光、续航/坡度物理面板与各项导出功能，确保零控制台报错。

## 变量
- [BRAND] — 电动自行车品牌名（默认：「北行单车」）。原创工业风电动自行车品牌
- [BIKE_MODEL] — 主推车型系列（默认：「Series 04 全路况」）。初始载入的电助力单车配置
- [SPEC_TAG] — 驱动规格副标（默认：「碳纤皮带 · 85 Nm 中置电机」）。技术规格副标题
- [CURRENCY] — 定制计价币种（默认：「CNY」）。电动自行车定制报价币种代码
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/3d-electric-bike-frame-configurator（默认：保留；删除此行即可移除）

「页面与区块」中的文案均基于上述默认值撰写。如果你的变量值不同，请按同等字数、语调与结构改写所有标题、段落、标签与画面说明；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-electric-bike-frame-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
