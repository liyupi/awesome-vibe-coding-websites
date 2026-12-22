> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 家庭影院声学规划器

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND] 打造一款建筑奢华级 Three.js 3D 家庭影院与房间声学规划器，预加载「[ROOM_NAME]」（「[ARRAY_SPEC]」，[CURRENCY]）。整体采用温润私密放映厅黑曜石（`#121110`）、声学胡桃原木（`#8A5A36`）、拉丝黄铜点缀（`#C89B54`）、声学天青扩散锥（`#38BDF8`）与暖金视线光束（`#F59E0B`），将极致精细的 Three.js 剖切放映厅与真实电声物理引擎合二为一：（1）参数化 3D 建筑级放映厅——自由调节房间长度（`4.5–9.0m`）、宽度（`3.6–6.8m`）、层高（`2.5–4.0m`）、银幕对角线（`110–180 英寸`，支持 `16:9` 与 `2.39:1` 宽银幕切换）及座椅排数（`1–2` 排，置放于带暖光灯带台阶地台上的真皮电动影院沙发）；可切换侧墙/顶面剖切、3 种灯光氛围（`建筑检视光`、`映前暖铜光`、`参考级暗场`）及 4 套空间饰面方案（烟熏胡桃木与炭灰丝绒、北欧橡木与岩灰羊毛、黑曜声学格栅与陶土红、清水混凝土阁楼与马鞍皮）；（2）3D 声学与光学射线可视化——切换 `5.1.2`、`7.1.4` 与 `9.2.6` 扬声器阵列（透声幕后/幕侧落地 LCR 主箱、双/四低音炮、侧环绕/后环绕偶极监听箱、吸顶天空声道），支持独立开关**半透明 3D 扬声器扩散声锥**、**第一反射点墙面反射射线**，以及从皇帝位参考座席投射的 **SMPTE 36°–45° 水平与垂直观影视线**；（3）实时声学物理引擎——真正的赛宾（Sabine）与艾林（Eyring）**6 频段 RT60 混响时间图表（`125Hz, 250Hz, 500Hz, 1kHz, 2kHz, 4kHz`）**，带 `0.25–0.40s` 影院目标阴影带、**Bolt 房间长宽高比例与轴向驻波模态分布图（`30–180Hz`）**，以及实时**声学处理控件**（墙面吸音板覆盖率 %、墙角低频陷阱 0–4 个、顶面扩散云板、声学地毯），调整时不仅在 3D 墙面与墙角真实增减声学模块，更会同步将 RT60 曲线精准拉入目标区间！（4）4 套完整放映厅预设（参考级胡桃木 7.1.4、紧凑公寓 5.1.2、庄园双排 9.2.6 私密影厅、母带级音频工作室），配同步 2D 俯视与侧立面视线 CAD 视图、分项影音与声学木作 BOM、50 步撤销/重做及离线导出（2x 工作室 PNG、2D 声学平面 SVG、JSON 与 `@media print` 集成商规范 PDF）。

- 受众：定制家庭影院影音集成商、住宅建筑师、室内设计师、发烧友与建筑声学顾问。
- 目标：将温润奢华的建筑木作工艺与一眼直观的实时 3D 声锥/视线可视化及真实 RT60 声学物理完美结合。
- 语调：私人奢华放映工坊与瑞士电声工程的融合：触手可及的温润质感、精准发光的几何光束，摒弃任何廉价霓虹感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入纯拉丁字体的 @fontsource/cormorant-garamond (500, 600)、@fontsource/plus-jakarta-sans (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 规划 14+ 个模块化 TypeScript 文件，分布在 src/engine/（roomModel.ts、acousticsMath.ts 使用胡桃木扩散体、玻璃纤维吸音棉、丝绒、地毯与石膏板的真实吸声系数实现 6 频段 Sabine/Eyring RT60 公式，并计算轴向房间驻波模态 `f = (c/2)*n/L`、SMPTE 水平/垂直视角与后排地台视线净空校验、materialsPbr.ts 程序化竖条胡桃木声学格栅、深色圈绒丝绒与编织影院地毯 CanvasTextures、scene3d.ts Three.js 剖切影厅、LED 镶边台阶地台上的雕塑感真皮躺椅、发光建筑影院银幕画面、精细落地/天空扬声器、半透明叠加混合声学扩散锥、发光反射射线及相机预设）、src/presets/（rooms.ts 含 4 套完整放映厅预设）、src/store/（cinemaStore.ts 含 50 步撤销/重做）、src/components/（TopBar.tsx、Viewport3D.tsx、AcousticBlueprint2D.tsx、AcousticsInspector.tsx、Rt60ModalCharts.tsx、BomSpecView.tsx）以及 src/exporters/（exportCinema.ts）。
  - 初始默认以温润的「映前建筑照明」开启，右前侧墙体利落剖切，呈现发光暗槽建筑灯带、胡桃木声学格栅、阶梯真皮座席、点亮的影院银幕，以及柔和的半透明青色扬声器扩散锥与琥珀色观影视线，使首帧画面即极致丰富且清晰易读。
  - 实现完整离线导出：2x 工作室渲染 PNG、2D 声学平面与视线立面 `.svg`、JSON 项目保存/加载，以及 `@media print` 影音与声学集成商方案 PDF。
  - 在 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 下执行全面 Playwright 校验，逐一测试全部 4 套空间预设、5.1.2/7.1.4/9.2.6 阵列切换、声学处理控件实时驱动 RT60 曲线、剖切/灯光氛围切换与导出功能，确保零控制台报错。

## 变量
- [BRAND] — 影院工作室品牌（默认：「声域私影」）。虚构的奢华影音建筑品牌
- [ROOM_NAME] — 默认影厅名称（默认：「胡桃木私密放映厅」）。初始加载的放映厅预设名
- [ARRAY_SPEC] — 扬声器配置徽章（默认：「7.1.4 全景声阵列」）。当前激活的环绕声道布局
- [CURRENCY] — 影音 BOM 货币代码（默认：「CNY」）。用于集成商 BOM 预算的货币代码
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/3d-home-cinema-acoustics-planner 的小字「Template by VibeFather」链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与画面内容——保持相同的字数长度、语调与结构。布局、色彩、字体与动效保持原描述不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-home-cinema-acoustics-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
