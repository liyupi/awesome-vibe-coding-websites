> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 露营车改装工作室

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [BRAND] 打造一座高度复杂、工业设计级的 3D 露营车改装与离网定制工作室，默认预载「[BUILD_TITLE]」（[WHEELBASE_CLASS]，[CURRENCY]）。整体采用温润等高线羊皮纸色、远征橄榄绿、阳极氧化钛灰与营火陶土色作为视觉基调，融合四大同步工作模式：分屏工作室（Three.js 3D 剖视模型 + 2D 平面图与重心 CoG 叠加层）、全屏 3D 剖视展厅、离网电力与水务自持实验室，以及改装清单 BOM 与建造规格书。用户可在 3 种通用轴距厢体（紧凑型 144WB、长轴 170WB、加长型 170EXT）间切换，切换车体外观剖视模式（完整车壳 / 侧壁剖视 / 开放内饰 + 带动画的后对开门与可展开侧边遮阳篷），在吸附网格上放置、替换与旋转 20 款车内及车顶模块（固定平台床、可变形卡座餐桌、雪松木格栅吊顶、核桃木砧板电磁炉厨房、85L 冰箱、紧凑型湿式淋浴间、400Ah–800Ah 磷酸铁锂电池组、400W–800W 车顶太阳能阵列、120L 轮拱水箱、柴油驻车暖风、车尾装备抽拉舱），实时监测前/后/左/右轴载重分布与 GVWR 总重上限及动态 2D 重心十字准星，模拟晴天/阴天/冬季工况下每日 Wh 电器耗电与太阳能 + 行车发电机补能平衡，切换 4 套材质配色方案（波罗的海桦木与毛毡、炭化雪松与哑光黑、荒漠竹材与黄铜、高山铝材与羊毛），并导出 2x PNG 渲染图、带尺寸标注的 2D SVG 平面图、JSON 配置文件及可打印的改装施工单。

- 受众：定制露营车改装厂、DIY 越野旅居改装者、户外装备品牌及探险旅居车买家。
- 目标：将极具震撼力的 Three.js 工业剖视设计与真实的配重平衡、离网电力工程计算器相结合，让买家产生即刻下单定制改装的信心。
- 调性：户外建筑级精密感、北欧远征工艺、清爽的技术遥测美学、零陈词滥调。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置与架构：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/space-grotesk (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在以下目录中架构 14 个以上 TypeScript 模块：src/engine/（vanModel.ts；physicsCoG.ts 根据每个模块的 kg 质量与 xyz 质心计算精确的前/后/左/右轴载重与 GVWR 安全余量；powerWaterSim.ts 建模 24 小时电池 Wh SOC 曲线、季节太阳能辐照度、行车发电小时数与淡水自持天数；materialsPbr.ts 程序化生成桦木/核桃木/毛毡/花纹铝板/太阳能电池板 CanvasTextures；scene3d.ts）、src/presets/（builds.ts 包含 4 套完整远征改装方案与 20 个目录模块）、src/store/（vanStore.ts 支持 50 步撤销/重做）、src/components/（TopBar.tsx、ModuleCatalog.tsx、Viewport3D.tsx、BlueprintCoG2D.tsx、ElectricalWaterLab.tsx、InspectorPanel.tsx、BuildSheetView.tsx）以及 src/exporters/（exportVan.ts）。
  - 在 src/engine/scene3d.ts 中构建流线雕塑感的通用高顶远征厢车底盘（轮眉、带胎面花纹的全地形轮胎、前排驾驶舱座椅、带单晶硅太阳能板的车顶行李架、车尾爬梯、侧边遮阳篷、铰链式后对开门），并对主驾/副驾侧壁与车顶实现利落的剖视裁剪/隐藏，确保木格栅内饰、实木台面厨房、织物床垫、电池舱与暖光 LED 射灯在首帧即呈现博物馆级质感。
  - 在 src/components/BlueprintCoG2D.tsx 中渲染可交互的 2D 俯视车厢平面图，呈现轮拱、前驾驶舱、可拖拽吸附模块、外部毫米级尺寸标注，以及随模块移动动态位移的实时计算重心准星。
  - 在 src/components/ElectricalWaterLab.tsx 中渲染实时 24 小时电池荷电状态 SOC（%）SVG 面积图、太阳能/行车发电/电器 Wh 瀑布分解图、交互式电器使用时长滑块（电磁炉、冰箱、卫星天线、暖风、笔记本电脑、车顶换气扇）及离网自持天数读数。
  - 实现离线导出功能：2x 影棚级 PNG 渲染图、带重心标记与尺寸标注的 2D SVG 平面图、JSON 方案保存/载入，以及支持 @media print 打印的改装施工单与物料清单 BOM。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 全面验证剖视模式、后门动画、模块放置、电力实验室与导出流程，确保零控制台报错。

## 变量
- [BRAND] — 改装工作室名称（默认值：「荒野工坊」）。虚构的越野旅居车改装品牌
- [BUILD_TITLE] — 默认改装方案名（默认值：「170WB 北欧远征版」）。初始加载的厢车布局名称
- [WHEELBASE_CLASS] — 底盘轴距标签（默认值：「长轴 170WB 高顶厢体」）。通用厢车轴距等级（不含车企品牌）
- [CURRENCY] — 清单计价货币（默认值：「CNY」）。BOM 物料清单报价货币代码
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/3d-camper-van-conversion-studio 的小号「Template by VibeFather」署名链接（默认：yes；删除此行即可移除）

「页面与区块」下的文案按默认值编写。如果你的变量值不同，请相应重写每处标题、段落、标签与画面文案——保持相同的长度、调性与结构。布局、配色、字体与动效保持原样。
将所有文案、图像路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-camper-van-conversion-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
