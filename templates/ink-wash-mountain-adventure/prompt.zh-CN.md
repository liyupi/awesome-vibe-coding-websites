> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 水墨山径冒险

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的值，其余内容保持不变。

## 简介
为 [AUDIENCE] 打造 [BRAND]，一款以原创 [SETTING]「[WORLD]」为舞台的原创简体中文第三人称 3D 动作冒险游戏。默认标语为「三尊守卫，一处静峰。」玩家沿水墨山径奔行，闪避带地面预警的攻击，并以三段连击校准三尊守卫训练偶：芦苇守卫、巨石守卫与浮云守卫。名为「气息」的体力系统串联攻击与闪避。细雨、远雷与原创水墨渲染着色器共同营造山间氛围。整款产品即 `index.html` 单一可游玩静态页面，以实时可交互的山峦与首位守卫作为首屏视觉锚点，不设营销落地页。

- 目标受众：独立开发者、前端工程师、设计师、创意编程学习者，以及偏爱短局节奏动作游戏的玩家。界面需以简明操作提示、宽容预警窗口、友好检查点重试与零血腥表现迎接首次游玩的玩家，同时保持战斗、渲染与内容模块结构清晰、易于二次改编。
- 核心目标：交付完整且可反复游玩的动作循环——从下山径出发，读懂并闪避每尊守卫的地面预警图形，管理气息，打出连击，校准全部三尊训练偶，开启每道演武闸门，步入山顶石圈查看通关小结。确保键盘、鼠标与触屏体验等价；重试当前演武时保留此前已化解的守卫进度；所有游玩逻辑均在本地确定性运行。
- 语调风格：专注、富有氛围感、雅致克制且温和鼓舞。使用凝练的原创简体中文修习文案与沉静的环境细节。战斗呈现为针对机械训练偶的非血腥演武，采用「化解」「校准」「领悟招式」等措辞，而非击杀。不含宏大奇幻世界观灌输、长棍招式、共鸣异能、铸钟任务、授权角色，也不引用任何现有游戏或 AI 产品。

## 技术栈
- 框架：Vite 6 + TypeScript 5
- 样式：Vanilla CSS
- 依赖库：three (MIT)、lucide (ISC)、@fontsource-variable/newsreader (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 Vite 的 vanilla TypeScript 模板初始化，脚本配置为 `dev=vite`、`build=tsc && vite build`、`preview=vite preview`。不要引入 React、物理引擎、完整游戏引擎或额外的后处理依赖库。
  - 在 `vite.config` 中将 `base` 设为 `'./'`，`build.outDir` 设为 `'dist'`，`build.emptyOutDir` 设为 `true`，`build.sourcemap` 设为 `false`。开启严格 TypeScript 类型检查，并在 `dist/` 中仅输出静态文件。
  - 运行时依赖仅安装 `three`、`lucide`、`@fontsource-variable/newsreader` 与 `@fontsource-variable/inter`，开发依赖仅安装 `Vite`、`TypeScript` 与 `@types/three`。仅导入 Newsreader 500/600、Inter 400/500/600/700，以及实际使用到的 Lucide 图标。
  - 将代码组织为 `src/content.ts`、`main.ts`、`scene.ts`、`terrain.ts`、`player.ts`、`combat.ts`、`guardians.ts`、`controls.ts`、`weather.ts`、`shader.ts`、`ui.ts`、`audio.ts` 与 `styles.css`。将纯模拟与战斗状态和 Three.js 网格及 DOM 浮层分离。
  - 将 `BRAND`、`WORLD`、`SETTING`、`AUDIENCE`、`TAGLINE`、守卫显示名、目标文案、操作说明、按钮标签、结算文案与无障碍朗读文案统一放入 `src/content.ts`。当变量变更时，同步改写与地景主题相关的名称与场景点缀，同时保持坐标、三尊守卫机制、时间窗口与界面结构不变。
  - 基于 `BRAND` 与 `WORLD` 派生稳定的装饰性随机种子与 `localStorage` 键名。仅保存本地最佳有效通关时长与音效偏好；切勿保存日期或宣称联网榜单记录。重新加载页面时不恢复中途未完成的战斗状态。
  - 使用单一 `index.html`，内含一个 WebGL 画布与语义化 HTML 浮层。所有字体、脚本、图标与代码生成的视觉素材均本地打包，不发起远程资源或 API 请求。文档锁定在视口内，不使用路由。
  - 采用固定 `1/60` 秒模拟步长与封顶帧间隔驱动玩法。随机种子仅用于装饰性岩石、山脊微变、松树点位与雨丝偏移；确保玩家碰撞、攻击窗口、守卫招式、伤害、进度与计时结果完全确定。
  - 限制渲染开销，页面隐藏时暂停模拟与音频，焦点变化时清空按住的输入，并在销毁阶段彻底释放全部几何体、材质、渲染目标、纹理、事件监听器、音频节点与渲染器。

## 变量
- [BRAND] — 游戏名称（默认：「岚雨行」）。虚构的简短游戏名，绝不使用现有游戏、平台或 AI 品牌名称。
- [WORLD] — 山峦世界（默认：「岚雨关道」）。用于目标提示、帮助说明与通关文案的原创山径名称。
- [SETTING] — 地景主题（默认：「雨洗山隐幽境」）。场景风貌主题；可随之调整植被点缀与环境布景，但不得改动路线或战斗机制。
- [AUDIENCE] — 玩家受众（默认：「偏爱短局节奏动作游戏的玩家」）。目标游玩人群，自然融入帮助页导语中，而非作为生硬元数据展示。
- [TAGLINE] — 游戏标语（默认：「三尊守卫，一处静峰。」）。显示于游戏标题下方并在通关时呼应的简短原创标语。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/ink-wash-mountain-adventure 的小型「Template by VibeFather」链接（默认：保留；删除此行即可移除）

「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相同长度、语调与结构改写所有标题、段落、标签与视觉内容；布局、配色、字体与动效保持如下规范不变。
将全部文案、素材路径与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块分键管理，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ink-wash-mountain-adventure?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
