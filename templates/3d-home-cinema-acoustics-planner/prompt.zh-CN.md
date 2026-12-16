> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 家庭影院声学规划器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 构建一个建筑奢华风格的 Three.js 3D 家庭影院与声学房间规划器，预载 '[ROOM_NAME]'（'[ARRAY_SPEC]'，[CURRENCY]）。以温暖的放映室黑曜石色（`#121110`）、声学胡桃木色（`#8A5A36`）、拉丝黄铜点缀（`#C89B54`）、声学青色扩散锥（`#38BDF8`）和暖金色视线光束（`#F59E0B`）为框架，它将超精细的 Three.js 剖切放映室与真实的声学物理相结合：(1) 参数化 3D 建筑放映室——可调整房间长度（`4.5–9.0m`）、宽度（`3.6–6.8m`）、高度（`2.5–4.0m`）、屏幕对角线（`110–180 in`，`16:9` 对比 `2.39:1` Scope），以及座位排数（`1–2` 层，位于带豪华真皮躺椅的发光台阶上）；切换侧向/天花板剖切、3 种灯光氛围（`Architectural Inspection`、`Pre-Show Warm Brass`、`Reference Cinema Dark`）和 4 种饰面方案（Smoked Walnut & Charcoal Velvet、Nordic Oak & Slate Wool、Obsidian Acoustic Slat & Terracotta、Concrete Loft & Saddle Leather）；(2) 3D 声学与光学射线可视化——切换 `5.1.2`、`7.1.4` 和 `9.2.6` 扬声器阵列（屏幕后方/旁侧的塔式 LCR、双/四低音炮、环绕/后置偶极监听、天花高度声道），并可切换**半透明 3D 扬声器覆盖锥**、**首次反射墙面反弹射线**和**SMPTE 36°–45° 水平与垂直观看视线**（从最佳听音位参考座位发出）；(3) 实时声学物理引擎——真实的 Sabine 与 Eyring **6 频段 RT60 混响时间图表（`125Hz, 250Hz, 500Hz, 1kHz, 2kHz, 4kHz`）**，带阴影的 `0.25–0.40s` 目标影院走廊、**Bolt 面积房间比与轴向驻波模式图（`30–180Hz`）**，以及实时**声学处理控制**（墙面吸音板 %、角落低音陷阱 0–4、天花板云扩散器、声学地毯），这些控制会直观地填充到 3D 墙面/角落，并将实时 RT60 曲线拉入目标范围！；(4) 4 个完整房间预设（Reference Walnut 7.1.4、Compact Apartment 5.1.2、Estate 9.2.6 Dual-Row Screening Room、Mastering Audio Suite）、同步的 2D 俯视与侧立面视线 CAD 视图、逐项 AV 与声学木作 BOM、50 步撤销/重做，以及离线导出（2x Studio PNG、2D 声学平面图 SVG、JSON 和 `@media print` 集成商规格 PDF）。

- 受众：定制家庭影院 AV 集成商、住宅建筑师、室内设计师、发烧友和声学顾问。
- 目标：将温暖的奢华建筑工艺与清晰无误的实时 3D 声学锥/视线可视化和真实的 RT60 物理相结合。
- 基调：奢华私人放映工坊遇上瑞士电声工程：触感温暖、发光精准光束、零俗气霓虹。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（500、600）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/ 下构建 14+ 个模块化 TypeScript 文件（roomModel.ts、acousticsMath.ts，实现真正的 6 频段 Sabine/Eyring RT60，使用胡桃木扩散体、玻璃纤维吸音体、天鹅绒、地毯、石膏板的真实材料吸声系数，外加轴向房间模态 `f = (c/2)*n/L` 与 SMPTE 水平/垂直视角 + 后排阶梯净空检查，materialsPbr.ts 程序化罗纹胡桃木声学板条、深色圈绒天鹅绒与编织影院地毯 CanvasTextures，scene3d.ts Three.js 剖切房间、LED 镶边阶梯上的雕塑感皮革躺椅、发光的建筑影院屏幕艺术画、精细的塔式/高度扬声器、半透明加色扬声器扩散锥、发光反射光线与相机预设）、src/presets/（rooms.ts，包含 4 个完整放映厅）、src/store/（cinemaStore.ts，含 50 步撤销/重做）、src/components/（TopBar.tsx、Viewport3D.tsx、AcousticBlueprint2D.tsx、AcousticsInspector.tsx、Rt60ModalCharts.tsx、BomSpecView.tsx）和 src/exporters/（exportCinema.ts）。
  - 以温暖的 Pre-Show Architectural Lighting 打开，右前墙干净地剖切掉，展示发光的建筑凹槽照明、胡桃木声学板条、皮革座椅阶梯、发光的影院屏幕，以及微妙的半透明青色扬声器扩散锥 + 琥珀色视线光线，使第 1 帧看起来极其丰富且清晰可读。
  - 实现完整的离线导出：2x Studio Render PNG、2D Acoustic Plan & Sightline Elevation `.svg`、JSON 项目保存/加载，以及 `@media print` AV & Acoustic Integrator Proposal PDF。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下，跨全部 4 个预设、5.1.2/7.1.4/9.2.6 切换、Acoustic Treatment 开关实时更新 RT60、Cutaway/Lighting 氛围以及导出，进行彻底验证，确保零控制台错误。

## 变量
- [BRAND] — 影院工作室品牌（默认：“Auralis Cinema”）。虚构的奢华影音建筑品牌
- [ROOM_NAME] — 默认房间标题（默认：“Walnut Screening Suite”）。初始放映室预设名称
- [ARRAY_SPEC] — 扬声器配置徽标（默认：“7.1.4 Overhead Array”）。当前环绕声道布局
- [CURRENCY] — 影音 BOM 货币（默认：“USD”）。集成商 BOM 估算的货币代码
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-home-cinema-acoustics-planner（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-home-cinema-acoustics-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
