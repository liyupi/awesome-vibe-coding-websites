> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 开发者年度代码回顾工作室

请严格按照下方规范构建此网站。将文中的 [VARIABLES] 替换为你的自定义值，其余设计、结构与交互保持一致。

## 简介
[BRAND] 是一款面向 [DEV_NAME]（[DEV_HANDLE]）的浏览器原生开发者年度编码与开源贡献回顾生成工作室。访客可自由旋转探索由 Three.js 驱动的 3D 发光等距 52 周代码贡献城市地形，浏览包含 6 页动效的「年度代码回顾」互动故事，并在实时编辑器中自定义提交总数、已发布仓库数、主力编程语言占比、最长连续提交天数、深夜高频编码时段以及 AI 辅助编程工作流（[AI_WORKFLOW]）；系统支持通过 `#wrapped=` URL Hash 分享完整定制状态、录制 60fps WebM 环绕动画视频，并离线导出 16:9 与 4:5 两种比例的 2x 高清 PNG 社交展示卡。

- 目标受众：希望将 52 周研发与交付周期转化为高质感视觉回顾、并在社交动态中分享个人编码成就的软件工程师、开源维护者、系统开发者与独立开发者。
- 核心目标：首屏即呈现高工艺水准的 3D 交互式工作台，让任意开发者均可离线定制编码遥测数据、预览电影级多页年度回顾、一键复制无后端 `#wrapped=` 分享链接，并在浏览器本地导出无水印 60fps WebM 环绕短片与 2x PNG 社交展示卡。
- 语气与质感：精密工程遥测仪表盘与发光暗黑庆典美学相融合——锐利克制、信息高密而不拥挤、富有仪式感而无浮夸营销腔。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。零后端、零服务端代码、零外部 API。
- 项目配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态资源在任意子路径下正确解析且不输出 Source Map。
  - 在 `src/main.tsx` 中通过 `@fontsource` 本地引入 Space Grotesk（500、600、700）、Plus Jakarta Sans（400、500、600、700）与 JetBrains Mono（400、500、600、700）；严禁请求外部字体 CDN。
  - 将所有默认开发者统计指标、开发者原型目录、预设画像、配色主题、示例仓库与界面文案集中存放于单一的 `src/content.ts` 模块中，便于清晰替换所有变量。
  - 在 `src/lib/matrix.ts` 中实现基于确定性种子的 52 周 × 7 天每日提交矩阵生成器，严格由 `totalCommits`、`longestStreak`、`peakHour` 与 `weekendBias` 驱动，保证任意参数编辑都能实时重塑 3D Three.js 城市与同步 2D 热力图。
  - 在 `src/lib/shareHash.ts` 中实现 URL Hash 状态编解码器（`#wrapped=<base64url>`），包裹安全的 `try/catch` 解析逻辑，遇到非法 Hash 时静默回退至默认状态且零控制台报错。
  - 在 `src/lib/audio.ts` 中实现纯代码合成的 Web Audio 音效引擎（机械按键音、切换和弦、悬停微脉冲、导出完成提示音），仅在用户首次交互后延迟解锁 `AudioContext` 并支持全局静音切换。
  - 在 `src/lib/exporter.ts` 中实现离线 2x PNG 社交展示卡渲染（16:9 为 2400×1350，4:5 为 2160×2700）及 60fps `MediaRecorder` WebM 环绕视频录制，基于本地 Canvas 2D 与 WebGL `preserveDrawingBuffer` 采集画面，并按 `video/webm;codecs=vp9` → `video/webm` 优雅降级 MIME 类型。
  - 在 3D 舞台组件中内置精致的程序化 2.5D Canvas 等距天际线降级渲染：当 WebGL 上下文创建失败时自动接管，确保首屏视觉焦点永不空白。

## 变量
- [BRAND] — 工作室品牌名（默认：「码图纪」）。显示在顶栏、导出展示卡与页脚中的虚构开发者年度回顾工作室名称。
- [DEV_HANDLE] — 默认开发者账号（默认：「@lin.dev」）。预加载于 3D 舞台、回顾故事与社交展示卡中的开发者标识。
- [DEV_NAME] — 默认开发者姓名（默认：「林栖墨」）。展示在开发者原型徽章与回顾顶栏中的虚构工程师姓名。
- [ARCHETYPE] — 默认开发者原型称号（默认：「午夜系统架构师」）。展示在首屏 HUD 与最终年度原型卡上的专属称号。
- [AI_WORKFLOW] — 偏好的 AI 编程工作流（默认：「终端结对 + 规格驱动代理」）。不含任何真实商业品牌名的通用 AI 编程协作方式描述。
- [PRIMARY_FOCUS] — 主攻工程领域（默认：「分布式运行时与 CLI 工具链」）。显示在画像条与社交卡片中的简短技术方向标签。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/developer-year-in-code-wrapped-studio（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值撰写。若你修改了变量值，请将所有标题、正文、标签与数据同步改写为对应内容，保持相近字数、克制语气与信息结构；布局、配色、字体与动效保持不变。
请将全部文案、路径与链接统一存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/developer-year-in-code-wrapped-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
