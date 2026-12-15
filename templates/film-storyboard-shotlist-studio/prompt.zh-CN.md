> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 电影分镜脚本工作室（Film Storyboard Shotlist Studio）

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余一切保持不变。

## 简介
为 [BRAND] 构建一个真实、极具触感的商业影片分镜板、场景调度与动态分镜镜头清单工作室，预载 '[PROJECT_TITLE]'（'[ASPECT_FORMAT]'、'[DIRECTOR_UNIT]'）。风格仿照摄影师的暗房场记板与分镜台（`#101215` 放映室黑曜石色、`#191C22` 场记卡色、`#F4F1EA` 暖色分镜卡纸色、`#EAB308` 导演场记板琥珀色、`#38BDF8` 光学镜头视场青色、`#F43F5E` 摄影机运动箭头珊瑚色），它整合了四个紧密耦合的前期制作工具：(1) **视觉分镜合成器与交互式画格速写器** —— 为每个处理方案编辑 6–8 个按序排列的商业镜头（每个画格上已绘制有构图丰富的程序化矢量摄影插画，让第 1 个画格看起来就像真实的戛纳商业导演处理方案！），在活动画格画布上直接绘制自由手绘的石墨/琥珀/青色批注，或盖印摄影机横摇/推轨/演员箭头，切换构图叠加层（`2.39:1 Anamorphic`、`16:9`、`9:16`、`Rule of Thirds`、`Golden Spiral`、`Action Safe`），并编辑镜头元数据（镜头类型 `WS/MS/CU/ECU/OTS`、镜头 `24/35/50/85/135mm`、运动 `Dolly In/Crane/Steadicam/Handheld/Static`、时长秒、动作备注、对白/音效提示）；(2) **同步的 2D 俯视摄影机与灯光调度平面图** —— 交互式校准俯视场景网格，导演可在其中拖动**摄影机图标**（动态投射出几何精确的光学**视场锥**，其角度会随着你在 `24mm` ↔ `135mm` 之间切换而实时变宽/变窄！），拖动**主光 / 补光 / 轮廓光 / 实用光源**（带有柔和的开尔文色温钨丝/日光光束锥），拖动**演员标记（A/B）**和**推轨轨道端点**；(3) **交互式动态分镜播放与分镜条时间轴** —— 在干净的电影院遮幅播放器中，以真实镜头时长（`00:00.0 → 00:30.0`）播放整段按序排列的商业广告片，显示实时分镜画格、活动镜头/运动场记板 HUD、同步对白/音效字幕横幅，以及可点击拖拽的按时长比例分镜条；以及 (4) **主镜头清单表格与可打印的导演通告单** —— 可按设置/镜头/灯光分组排序/筛选的制作表格，含总时长与预估拍摄小时数，外加 4 个完整的多镜头处理方案（Night Grand-Tourer 30s Spot、Brutalist Architecture Trailer、Mechanical Horology Macro Film、Nordic Coastal Documentary）、50 步撤销/重做，以及真正的离线导出（**2x Storyboard Contact-Sheet PNG**、**Blocking Diagram SVG**、JSON 制作保存/加载，以及 **`@media print` Director's Storyboard & Shotlist Call-Sheet PDF**）。

- 受众：电影导演、摄影指导、创意机构、商业制片人、独立电影人和动态设计师。
- 目标：交付一套极其真实的导演前期制作套件，融合视觉分镜工艺、光学俯视摄影机调度和可播放的动态分镜节奏。
- 基调：摄影师的暗房工艺：暖色分镜纸与深色场记板金属质感形成对比，清晰锐利的变形宽银幕构图，真实的光学命名术语。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/ 下架构 14+ 个模块化 TypeScript 文件（storyboardTypes.ts、opticsMath.ts 计算 35mm 全画幅 24/35/50/85/135mm 镜头的真实水平 FOV 角度 `2 * atan(sensorWidth / (2 * focalLength))` 以及总时长/拍摄日估算器，vectorFrames.ts 为每个预设镜头提供丰富的多层程序化 SVG 电影摄影艺术场景，让分镜板看起来真正像手绘的、带有情绪化的石墨/炭黑/琥珀色调！）、src/presets/（treatments.ts 包含 4 个完整的 6–8 镜头商业电影处理方案，带有真实的调度坐标、灯光设置、对话/音效提示和零日历日期）、src/store/（boardStore.ts 带 50 步撤销/重做和 localStorage）、src/components/（TopBar.tsx、FrameEditorStage.tsx 带交互式 SVG/Canvas 手绘草图 + 箭头图章层和宽高比参考线、TopDownBlockingFloorplan.tsx 可拖拽的摄影机/灯光/演员，带精确的 FOV 锥形、AnimaticPlayerView.tsx、ShotlistTableView.tsx、TimelineStrip.tsx、ShotInspectorRail.tsx）以及 src/exporters/（exportStoryboard.ts）。
  - 直接在 `Director Split View` 中打开：左中位置是醒目的 2.39:1 活动分镜帧，带有微妙的炭黑/琥珀色电影艺术 + 三分法叠加层，右侧紧挨着同步的俯视摄影机/灯光调度平面图，最右侧是镜头/镜头检查器，底部横向停靠的是按比例显示的动态分镜条，带有一个醒目的 `▶ Play Animatic` 按钮！
  - 实现完整的离线导出：2x 分镜接触表 `.png`（通过 Canvas2D 渲染 3×2 网格的带框镜头，包含镜头编号、镜头规格、时长和动作注释！）、俯视场景调度 `.svg`、JSON 制作文件保存/加载，以及 `@media print` 导演镜头清单和通告单 PDF。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下，对全部 4 个电影处理方案、在帧上绘制草图、在调度平面图上拖拽摄影机并切换 `24mm → 85mm`、播放动态分镜、镜头清单表格视图以及 PNG/PDF 导出进行彻底验证，确保零控制台错误。

## 变量
- [BRAND] — 前期制作工作室名称（默认："FrameDeck"）。虚构的电影分镜工具名称
- [PROJECT_TITLE] — 默认电影处理方案（默认："Nocturne GT — 30s Commercial"）。初始加载的商业影片标题
- [ASPECT_FORMAT] — 电影画幅与帧率徽章（默认："2.39:1 Anamorphic · 24 fps"）。格式与帧率徽章
- [DIRECTOR_UNIT] — 制作单位标签（默认："Unit A · Pre-Production"）。制作场记板标签（不含日历日期）
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/film-storyboard-shotlist-studio（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/film-storyboard-shotlist-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
