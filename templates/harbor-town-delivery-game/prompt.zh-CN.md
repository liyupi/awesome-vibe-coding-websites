> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 港口小镇送货游戏

请严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的内容；其余所有规范均保持不变。

## 简介
构建 [BRAND]，一款以虚构 [SETTING]「[TOWN_NAME]」为舞台的完整单页 3D 浏览器游戏。玩家驾驶一辆原创低多边形送货厢式车，在集散站领取 [DELIVERY_ITEM]，并在 [ROUND_SECONDS] 秒的班次结束前将其依次送达六处发光门廊。可即时游玩的 3D 小镇本身即为首屏与核心视觉锚点，而非营销首屏或装饰背景。

- 目标受众：希望拥有一款打磨精致、易于改编、同时支持键盘与触控操作且可直接以静态文件部署的 Three.js 驾驶游戏的独立开发者、前端工程师、设计师与创意编程学习者。
- 核心目标：提供完整且耐玩的街机循环体验：开启班次、驾驶车辆、跟随路线、装卸货物、送达六个地址、把控倒计时、暂停或复位脱困，并抵达清晰的通关或超时结算。所有控件与场景资产均保持纯本地运行，并让同一套路网与任务系统支持自由替换主题内容。
- 语气风格：温暖治愈、滨海气息、轻松俏皮、清晰易读且富有轻快活力。使用具体的本地地名与友善的配送提示语，无战斗、无行人险情、无挫败嘲讽、无真实品牌，也不提及灵感来源。

## 技术栈
- 框架：Vite 6 + TypeScript 5
- 样式：原生 CSS（Vanilla CSS）
- 依赖库：three (MIT)、lucide (ISC)、@fontsource-variable/fredoka (OFL)、@fontsource-variable/dm-sans (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 Vite 原生 TypeScript 模板初始化项目，配置脚本 dev=vite、build=tsc && vite build 与 preview=vite preview。切勿引入 React、物理引擎或重型游戏引擎。
  - 在 vite.config 中将 base 设为 './'、build.outDir 设为 'dist'、build.emptyOutDir 设为 true、build.sourcemap 设为 false，并开启严格 TypeScript 类型检查。
  - 仅安装 three、lucide、@fontsource-variable/fredoka 与 @fontsource-variable/dm-sans 作为运行时依赖，以及 Vite 与 TypeScript 作为开发依赖。导入 Fredoka 600/700、DM Sans 400/500/600/700，以及实际使用到的 Lucide 图标。
  - 将代码拆分为 src/content.ts、main.ts、scene.ts、driving.ts、missions.ts、minimap.ts、ui.ts、audio.ts 与 styles.css。所有变量值、地名、指引文案、按钮标签与任务描述均集中存放于 content.ts，场景与界面模块须从该文件读取。
  - 全程围绕 BRAND、TOWN_NAME、SETTING、DELIVERY_ITEM 与 ROUND_SECONDS 构建内容。当变量变更时，同步重写专有名词、目的地名称、路牌、目标文案与场景陈设以契合新主题，同时保留路网拓扑、六单任务结构、碰撞尺寸与界面布局。
  - 将 ROUND_SECONDS 解析为整数并钳制在 60–600 秒之间以确保健壮性。基于 BRAND 与 TOWN_NAME 派生稳定的 localStorage 键名与装饰随机种子，切勿硬编码任一默认名称。
  - 使用单一 index.html 承载全屏 WebGL 画布与语义化 HTML 浮层，无需路由。等待 document.fonts.ready 后再生成任何 CanvasTexture 路牌纹理，将其 colorSpace 设为 SRGBColorSpace，并将纹理各向异性上限设为 4。
  - 仅依据 TOWN_NAME 为灌木、屋顶细节与小船起伏相位等装饰元素生成确定性随机微调。道路、任务顺序、碰撞体形状、投递点与计分规则均保持严格确定性。

## 变量
- [BRAND] — 配送公司名称（默认值：「铜码头速递」）。虚构的本地配送服务名称；用于标题、开始卡片、集散站与最高分存储键。
- [TOWN_NAME] — 小镇名称（默认值：「响铃湾」）。虚构的小镇名称，用于开始卡片、路牌与结算文案。
- [SETTING] — 场景主题（默认值：「海港小镇」）。游戏世界主题；更改此值时需相应替换海事陈设与目的地名称。
- [DELIVERY_ITEM] — 配送货物名称（默认值：「包裹」）。用于任务目标、指引与结算中的货物名词。
- [ROUND_SECONDS] — 单轮班次时长（默认值：「180」）。完成全部六单配送可用的总秒数。
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/harbor-town-delivery-game（默认值：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气和结构重写每一处标题、段落、标签和视觉陈设。布局、色彩、字体和动效保持不变。
请将所有文案、图片路径和链接统一存放在单一内容文件中（例如 `src/content.ts`），并按区块作为键名组织，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/harbor-town-delivery-game?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
