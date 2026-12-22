> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 电影分镜镜头表工作室

严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND] 构建一款真实、极具触感的商业电影分镜、片场调度与动态分镜镜头表工作室，预载「[PROJECT_TITLE]」（「[ASPECT_FORMAT]」、「[DIRECTOR_UNIT]」）。整体采用电影摄影师暗房场记板与分镜工作台视觉风格（`#101215` 审片室黑曜石底色、`#191C22` 岩板卡片、`#F4F1EA` 暖调分镜画纸、`#EAB308` 导演场记琥珀黄、`#38BDF8` 光学镜头视场角青蓝、`#F43F5E` 运镜箭头珊瑚红），紧密整合四大前期筹备工具：(1) **可视化分镜编排器与交互式画格手绘台** — 每个创意方案可编辑 6–8 个连续商业镜头（每个画格都已预绘层次丰富的程序化矢量电影摄影插画，让第一格即呈现戛纳广告导演分镜提案的质感！），支持在当前画格画布上自由手绘石墨/琥珀/青蓝批注，或直接盖印摇镜/轨道推拉/演员走位箭头，切换构图参考线（`2.39:1 变形宽银幕`、`16:9`、`9:16`、`三分法`、`黄金螺旋`、`动作安全区`），并编辑镜头元数据（景别 `WS/MS/CU/ECU/OTS`、焦段 `24/35/50/85/135mm`、运镜方式 `轨道推进/摇臂/斯坦尼康/手持/固定`、时长秒数、动作说明、对白/音效提示）；(2) **同步 2D 俯视机位与布光调度平面图** — 带标尺的交互式片场俯视网格，导演可拖动**机位图标**（实时投射几何精确的光学 **FOV 视场角锥体**，在切换 `24mm` ↔ `135mm` 时锥角动态宽窄变化！）、拖动**主光 / 辅光 / 轮廓光 / 实景灯具**（带柔和色温钨丝灯/日光光束锥）、拖动**演员站位标记（A/B）**与**轨道起止点**；(3) **交互式动态分镜播放与分镜条时间轴** — 在简洁的影院遮幅播放器中按真实镜头时长（`00:00.0 → 00:30.0`）完整播放整支广告片，实时展示分镜画格、当前焦段/运镜场记 HUD、同步对白/音效字幕条，以及可点击拖拽定位的按时长比例分镜条；(4) **总镜头表与可打印导演通告单** — 支持按机位设置/焦段/布光分组排序与筛选的制片表格，自动汇总总片长与预估拍摄工时，内置 4 套完整多镜头商业片提案（《夜巡 GT 30 秒广告》《粗野主义建筑预告片》《机械制表微距短片》《北欧海岸纪录片》）、50 步撤销/重做，以及纯离线导出功能（**2x 分镜联络表 PNG**、**调度平面图 SVG**、JSON 制片工程存取，以及 **`@media print` 导演分镜与镜头表通告单 PDF**）。

- 目标受众：电影导演、摄影指导、创意代理机构、商业制片人、独立电影创作者及动态设计师。
- 核心目标：打造一套极具专业真实感的导演前期筹备套件，将手绘分镜工艺、光学俯视机位调度与可播放动态分镜节奏融为一体。
- 风格基调：电影摄影师暗房匠心：暖调分镜画纸与深色岩板界面的鲜明对比、凌厉变形宽银幕构图、地道的光学摄影术语体系。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置与架构要求：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中本地打包纯拉丁字体 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 设计 14+ 个模块化 TypeScript 文件，分布于 `src/engine/`（`storyboardTypes.ts`；`opticsMath.ts` 按 35mm 全画幅 24/35/50/85/135mm 镜头以 `2 * atan(sensorWidth / (2 * focalLength))` 计算真实水平视场角并估算总片长/拍摄天数；`vectorFrames.ts` 为每个预设镜头生成多层程序化 SVG 电影摄影艺术场景，呈现深沉石墨/炭笔/琥珀色调的真实手绘质感！）、`src/presets/`（`treatments.ts` 包含 4 套完整的 6–8 镜头商业片提案，附真实调度坐标、布光方案、对白/音效提示，且不含任何日历日期）、`src/store/`（`boardStore.ts` 支持 50 步撤销/重做与 localStorage 持久化）、`src/components/`（`TopBar.tsx`、`FrameEditorStage.tsx` 含交互式 SVG/Canvas 自由手绘与箭头盖印层及画幅参考线、`TopDownBlockingFloorplan.tsx` 可拖动机位/灯具/演员及精确 FOV 视场角锥体、`AnimaticPlayerView.tsx`、`ShotlistTableView.tsx`、`TimelineStrip.tsx`、`ShotInspectorRail.tsx`）以及 `src/exporters/`（`exportStoryboard.ts`）。
  - 打开即进入 `导演分屏视图`：左中位置呈现醒目的 2.39:1 当前分镜画格，内含细腻炭笔/琥珀影调矢量画面与三分法构图线；紧邻右侧为同步 2D 俯视机位/布光调度平面图；最右侧为镜头/光学参数检视栏；底部停靠横向按时长比例排列的动态分镜时间条，并配有醒目的 `▶ 播放动态分镜` 按钮！
  - 实现完整的离线导出能力：2x 分镜联络表 `.png`（通过 Canvas2D 渲染 3×2 画格网格，附镜号、镜头参数、时长与动作说明！）、俯视片场调度图 `.svg`、JSON 制片文件保存/加载，以及 `@media print` 导演镜头表与通告单 PDF。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 `prefers-reduced-motion` 进行全面验证，覆盖全部 4 套影片提案、画格手绘批注、在调度平面图上拖动机位并切换 `24mm → 85mm`、播放动态分镜、镜头表视图及 PNG/PDF 导出，确保零控制台报错。

## 变量
- [BRAND] — 前期筹备工作室名称（默认值：「帧幕工坊」）。虚构的电影分镜工具名称
- [PROJECT_TITLE] — 默认影片提案（默认值：「夜巡 GT — 30 秒商业广告」）。初始加载的商业片标题
- [ASPECT_FORMAT] — 电影画幅与帧率徽章（默认值：「2.39:1 变形宽银幕 · 24 fps」）。画幅比例与帧率徽标
- [DIRECTOR_UNIT] — 摄制组标签（默认值：「A 组 · 前期筹备」）。制片场记标签（不含日历日期）
- [CREDIT] — 在页脚保留一个小号「Template by VibeFather」链接指向 https://vibefather.ai/t/film-storyboard-shotlist-studio（默认值：yes；删除此行可移除）

「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相同篇幅、基调与结构重写所有标题、段落、标签与画面内容；布局、配色、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便日后在不改动组件代码的前提下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/film-storyboard-shotlist-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
