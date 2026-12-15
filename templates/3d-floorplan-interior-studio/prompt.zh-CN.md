> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 户型图与室内工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个面向 [BRAND] 的建筑级双模式 2D CAD 平面图与 Three.js 3D 室内漫游工作室，用于展示“[PROJECT_TITLE]”（[UNIT_SYSTEM]，[CURRENCY]）。整体以温暖的建筑绘图纸、炭墨、拉丝青铜与阳光照射的木材点缀为框架，让用户在分屏视图（桌面端 2D 平面图 + 3D 剖视图并排显示）、完整 3D 漫游和完整 2D 蓝图绘制之间无缝切换。用户可以拖拽、吸附、旋转、复制和删除 24 个程序化家具与固定装置项目（沙发、餐桌、厨房岛台、床、书桌、搁架、地毯、室内树木、吊灯、门、窗），在 4 种精选材质方案（Nordic Oak、Milan Travertine、Kyoto Hinoki、Raw Concrete）中调整墙面/地面饰面，拖动太阳时刻（07:00–20:00）以查看真实的投射方向阴影扫过房间，检查实时地面面积和逐项 BOM 预算，并导出清晰的离线 2D SVG 蓝图、3D PNG 渲染图、JSON 项目文件和可打印规格表。

- 受众：室内设计师、住宅建筑师、规划装修的房主、家具零售商和 proptech 产品团队。
- 目标：交付一个真正的 CAD 与 3D 空间工作台，在第 1 帧就给人建筑专著工具的感觉，同时内置深度实时编辑、模拟和导出实用功能。
- 基调：建筑清晰感、平静的绘图桌精度、温暖可触的材质感，零 SaaS 浮夸。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }，以便相对资源可在任意子路径下工作。
  - 在 src/main.tsx 中本地打包 @fontsource/cormorant-garamond（500、600）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 构建一个干净的共享状态引擎（src/engine/floorplan.ts），支持墙体、房间、开口、24 个家具/固定装置目录定义（含精确的宽度/深度/高度/成本元数据）、碰撞感知吸附网格（0.1m）、多步撤销/重做（50 步）、公制/英制单位转换，以及跨 4 个建筑房间预设（Nordic Loft、Kyoto Timber Flat、Milan Courtyard Apartment、Open Studio Office）的 localStorage 持久化。
  - 构建一个高工艺的 Three.js 程序化 3D 建筑渲染器（src/engine/scene3d.ts），具有带切割窗框/门框的拉伸墙体、程序化 canvas PBR 地板纹理（人字拼橡木、磨光洞石、桧木板、抹平混凝土）、精细的多部件程序化家具网格（带垫沙发、板条椅、厨房岛台、吊灯、多叶琴叶榕植物、编织地毯）、与太阳小时/方位角联动的动态定向太阳光（使用 PCFSoftShadowMap）、在等轴测剖视图、视平线室内视图和顶视立面视图之间平滑阻尼的相机过渡，以及与 2D 同步的点击选择。
  - 构建一个交互式 2D SVG/Canvas 建筑蓝图编辑器（src/components/Blueprint2D.tsx），具有清晰的建筑线宽、门扇开启弧线、窗棂、实时毫米/英尺外部尺寸链、拖拽/吸附/旋转手柄、缩放/平移，以及可切换的网格。
  - 包含真正的离线导出：(1) 清晰的独立 2D 建筑蓝图 .svg 下载，(2) 高 DPI Three.js 3D 工作室渲染 .png 下载（preserveDrawingBuffer 或按需渲染帧），(3) JSON 项目保存/加载，以及 (4) 干净的 @media print 建筑规格 + BOM 表。
  - 将 [BRAND]、[PROJECT_TITLE]、[UNIT_SYSTEM]、[CURRENCY]、房间预设、目录项和材质调色板集中到 src/content.ts 中。遵循 prefers-reduced-motion，并确保在 1440x900 和 390x844 下零控制台错误或水平溢出。

## 变量
- [BRAND] — 工作室品牌名称（默认："Planform"）。虚构的建筑工作室工具名称
- [PROJECT_TITLE] — 默认项目名称（默认："Nordic Sunlit Loft"）。初始加载的住宅平面图标题
- [UNIT_SYSTEM] — 默认单位标签（默认："Metric (m / m²)"）。主尺寸系统标签
- [CURRENCY] — BOM 货币代码（默认："USD"）。实时室内材料与家具估算器的货币
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-floorplan-interior-studio（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-floorplan-interior-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
