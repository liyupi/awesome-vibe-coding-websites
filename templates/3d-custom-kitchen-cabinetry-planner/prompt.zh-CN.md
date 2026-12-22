> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 定制厨房橱柜规划器

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND] 打造一座极致深度、博物馆级的 3D 定制厨房与橱柜建筑工作室，预加载「[PROJECT_NAME]」（[UNIT_SYSTEM]，[CURRENCY]）。整体采用温润的哥本哈根石灰漆灰泥、建筑墨黑、烟熏橡木与拉丝青铜色调，工作台无缝联动四大视图：分屏工作室（Three.js 3D + 2D 平面/立面 CAD）、全屏 3D 展厅、全屏 2D 建筑蓝图（平面图 + 墙面立面图切换），以及承包商 BOM 物料清单与水电预留规范。用户可自定义 4 套完整空间布局（哥本哈根中岛馆、米兰一字型阁楼、京都雪松 L 型厨房、北欧 U 型工坊），放置/替换/旋转/复制 18 款模块化橱柜与厨电 SKU（地柜抽屉组、电磁灶台与雕塑感石材烟机、嵌入式面板冰箱高柜、竖纹高身储物柜、前围裙水槽柜、瀑布边石材中岛与吧台凳、吊柜、开放式橡木搁板、恒温红酒柱柜），一键触发抽屉与柜门开关动画，切换 5 种柜门造型（平板门、竖纹长虹、美式框型、内嵌拉手、细框玻璃门）、5 款台面石材与 4 种五金饰面，拖动日光时段（07:00–22:00）触发黄昏自动亮起的柜底 LED 灯带，实时监测 NKBA 工作三角动线距离与通道净宽合规性，并支持导出 2 倍高清 PNG 渲染图、带尺寸标注的 SVG 建筑蓝图、JSON 项目文件及可打印的承包商规范 PDF。

- 受众：高端橱柜展厅、住宅建筑师、定制木作工作室、室内设计师以及筹备高端翻新的业主。
- 目标：交付一款浏览器原生的旗舰级建筑厨房规划工作室，兼具商业级配置器打磨水准、深度程序化 3D 材质表现、真实人体工学校验及生产级导出能力。
- 语调：北欧建筑专著般的清晰质感、触手可及的精密木作工艺、沉静奢华，摒弃一切千篇一律的通用 SaaS 装饰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保所有资源在任意子路径下干净解析且不泄露 .map 文件。
  - 在 src/main.tsx 中本地引入纯拉丁字体的 @fontsource/cormorant-garamond (500, 600)、@fontsource/plus-jakarta-sans (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 规划 14+ 个模块化 TypeScript 文件，分布在 src/engine/（kitchenModel.ts、nkbaValidator.ts、materialsPbr.ts、scene3d.ts）、src/presets/（layouts.ts、catalog.ts）、src/store/（studioStore.ts，支持 50 步撤销/重做与 localStorage 持久化）、src/components/（TopBar.tsx、CatalogRail.tsx、Viewport3D.tsx、Blueprint2D.tsx、ElevationCAD.tsx、InspectorPanel.tsx、BomSpecView.tsx、ShortcutsModal.tsx）以及 src/exporters/（exportKitchen.ts）。
  - 在 src/engine/materialsPbr.ts 中，通过程序化方式生成高分辨率 HTML5 CanvasTexture 反照率 + 凹凸 + 粗糙度贴图，涵盖直纹北欧橡木、竖纹烟熏胡桃木、哑光带纹洞石、卡拉卡塔紫罗兰大理石、水磨石、手工哑光泽利格陶瓷防溅砖、人字拼橡木地板及拉丝无漆黄铜。
  - 在 src/engine/scene3d.ts 中，构建精细的多部件 Three.js 建筑网格（内缩踢脚线、带铣削竖纹或黄铜拉手的框型柜门、45 度海棠角瀑布边中岛悬挑、鹅颈黄铜龙头、带发光加热环的电磁炉灶具、雕塑感灰泥油烟机、棱纹玻璃球吊灯、高窗斜射日光光束），启用 PCFSoftShadowMap、阻尼平滑相机预设（建筑主视角、中岛透视、正立面、顶视平面）、射线点击选中以及开关柜门与抽屉的弹性缓动动画。
  - 在 src/engine/nkbaValidator.ts 中，实时计算水槽-灶台-冰箱工作三角各边长度、总周长、通道净宽（对 <1050mm 瓶颈发出警示）、台面备餐区长度，以及木作 + 石材 + 五金 + 厨电分项 BOM 与水电预留点位统计。
  - 在 src/components/Blueprint2D.tsx 和 ElevationCAD.tsx 中，绘制精准的建筑 SVG CAD 平面图与墙面立面图，包含外圈毫米/英制尺寸链、柜门开启弧线、实时绿/琥珀色工作三角叠加层、100mm 吸附拖拽/旋转编辑与缩放平移。
  - 在 src/exporters/exportKitchen.ts 中实现完整离线导出：2x 工作室 PNG 渲染图、独立带标注 SVG 蓝图（平面 + 立面）、JSON 项目保存/加载，以及干净的 @media print 承包商方案与 BOM 规范打印页。
  - 在 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 下执行完整的 Playwright 自检，逐一点击视图模式、空间布局、柜门开合动画、材质色板、日光拖动条与导出功能，确保零控制台报错、无横向溢出。

## 变量
- [BRAND] — 工作室品牌名称（默认：「木语厨造」）。虚构的建筑级定制厨房工作室名称
- [PROJECT_NAME] — 默认项目标题（默认：「晨光哥本哈根中岛馆」）。初始加载的厨房布局名称
- [UNIT_SYSTEM] — 计量单位制（默认：「公制 (mm)」）。默认建筑计量单位体系
- [CURRENCY] — BOM 报价货币代码（默认：「CNY」）。用于承包商物料清单计价的货币代码
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/3d-custom-kitchen-cabinetry-planner 的小字「Template by VibeFather」链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与画面内容——保持相同的字数长度、语调与结构。布局、色彩、字体与动效保持原描述不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-custom-kitchen-cabinetry-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
