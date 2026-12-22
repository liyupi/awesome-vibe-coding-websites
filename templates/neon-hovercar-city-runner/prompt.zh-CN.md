> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 霓虹悬浮车城市跑酷

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的值，其余内容保持不变。

## 简介
打造 [BRAND]——一款设定在虚构夜色峡谷城市 [CITY] 中的单页街机跑酷游戏。玩家驾驶纯代码构建、锁定恒定悬停高度的楔形悬浮车 [VEHICLE]，沿湿滑反光的夜航车道疾驰：收集 [CARGO]、穿过脉冲拱门、规避巡逻无人机，并在车架耐久度归零前抵达 [DESTINATION]。[DISPATCHER] 是启动卡上署名的调度员。首屏即是已停靠着悬浮车的实时 3D 峡谷场景。

- 目标受众：希望直接拥有一款成品级静态 Three.js 游戏的独立开发者与程序员，包含键盘与触屏操控、清晰易读的角落 HUD，以及无需重绘赛道即可替换文案的内容结构。
- 核心目标：交付一局约一分钟、可反复游玩的高完成度航程：自峡谷出发、弯道变线、拉升航速、释放脉冲、收集货物、硬抗或躲避无人机与护栏剐蹭，最终停靠终点或车架解体并进入结算卡。当变量值变化时，赛道轨迹、三维网格、色板与碰撞数值保持固定。
- 语调风格：夜班调度感、具象、冷峻干练。短句直叙，失败表现是机械车架解体而非人员伤亡。无血腥、无真实品牌、无摘抄自其他游戏的口号。

## 技术栈
- 框架：Vite 6 + TypeScript 5
- 样式：原生 CSS
- 依赖库：three (MIT)、lucide (ISC)、@fontsource/rajdhani (OFL-1.1)、@fontsource-variable/outfit (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化与配置：
  - 使用 Vite 原生 TypeScript 模板初始化。脚本：`dev=vite`、`build=tsc && vite build`、`preview=vite preview`。不要引入 React、物理引擎、游戏引擎或第三方后处理 npm 包。
  - `vite.config` 设置 `base: './'`、`build.outDir: 'dist'`、`build.emptyOutDir: true`、`build.sourcemap: false`。`tsconfig` 设置 `strict: true`、`target: 'ES2022'`、`noEmit: true`，使 `tsc` 仅做类型检查。
  - 生产依赖仅安装 `three`、`lucide`、`@fontsource/rajdhani` 与 `@fontsource-variable/outfit`，开发依赖仅安装 `vite` 与 `typescript`。从 `three` 引入 `WebGLRenderer`、`FogExp2`、`PMREMGenerator`；从 `three/examples/jsm/postprocessing/EffectComposer.js`、`RenderPass.js` 与 `UnrealBloomPass.js` 引入 `EffectComposer`、`RenderPass` 与 `UnrealBloomPass`（这些示例模块随 `three` 以 MIT 许可附带）。
  - 从 `@fontsource/rajdhani` 引入 500、600、700 字重，从 `@fontsource-variable/outfit/wght.css` 引入 Outfit Variable；字体族名使用 `Rajdhani` 与 `Outfit Variable`。严禁从 CDN 加载字体。
  - 仅从已安装的 `lucide` 包中拷贝 `pause`、`play`、`rotate-ccw`、`volume-2`、`volume-x`、`chevron-left`、`chevron-right`、`circle-help` 与 `x` 的 SVG 路径数据至 `src/icons.ts`，以描边宽度 `1.75` 的内联 SVG 渲染。不要安装 `lucide-react`。
  - 仅使用单个 `index.html`，包含全视口 Canvas 与语义化 HTML 浮层，无路由、无第二页。文档标题从 `content.ts` 生成，格式为 `[BRAND] — [CITY]`。
  - 代码拆分为 `src/content.ts`、`src/track.ts`、`src/canyon.ts`、`src/skiff.ts`、`src/sim.ts`、`src/hud.ts`、`src/minimap.ts`、`src/audio.ts`、`src/icons.ts`、`src/main.ts` 与 `src/styles.css`。所有可见文案存于 `content.ts`，所有赛道参数存于 `track.ts`，其余模块仅引用它们，不得硬编码名称或坐标。
  - 当 BRAND、CITY、VEHICLE、CARGO、DESTINATION 或 DISPATCHER 变更时，须重写启动卡、驾驶手记、路牌、结算句及车身侧翼涂装，确保不再残留默认名称，同时保持句数、键位映射、三维网格、色板与赛道不变。
  - `localStorage` 键名由 BRAND 派生：转小写、空格换连字符、去掉多余标点后拼接前缀 `lane-best-haul:`，仅存储最高货值整数。切勿在键名中硬编码默认值。
  - 设备像素比桌面端上限 1.75，手机端上限 1.25。当文档切入后台（hidden）时立即暂停模拟并弹出暂停卡，恢复可见时切勿自动继续。
  - 交付前分别在 1440×900 与 390×844 下完整试玩默认航程：起飞、左右变线、拉升航速、释放脉冲、拾取晶体、穿越拱门、剐蹭护栏、被无人机撞击、抵达泊位，第二局打空车架、暂停及切换减弱动态效果。控制台必须全程零报错。

## 变量
- [BRAND] — 游戏名称（默认："流光道"）。用于启动卡大标题的原创词，不得使用真实公司或现有游戏名。
- [CITY] — 峡谷城市名（默认："琥珀港"）。用于眉标、首块路牌与页面标题的原创地名。
- [VEHICLE] — 悬浮车名（默认："风筝艇"）。简短原创名称，印于车身左侧翼并用于说明句子中，网格模型不变。
- [CARGO] — 收集物名称（默认："中继晶体"）。用于主标题与启动卡正文的收集物名称。
- [DESTINATION] — 终点名称（默认："顶层泊位"）。车道末端降落平台的原创名称。
- [DISPATCHER] — 调度员姓名（默认："玛拉·奎尔"）。虚构人名，不得为真实人物或公众人物。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/neon-hovercar-city-runner（默认：yes；删除此行即可移除）

「页面与区块」下的文案按默认值编写。若你的变量值不同，请按相同长度、语调与结构重写所有标题、段落、标签与画面文案。布局、色彩、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/neon-hovercar-city-runner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
