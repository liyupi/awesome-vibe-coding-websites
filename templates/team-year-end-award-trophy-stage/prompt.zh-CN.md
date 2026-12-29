> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 团队年终荣誉奖杯 3D 颁奖舞台

请严格按照下方规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、交互与工程细节保持一致。

## 简介
面向 [BRAND] 打造的尊贵 Three.js 3D 雕塑光学水晶与拉丝黄铜年度团队奖杯镌刻及颁奖盛典舞台，由 [HOST_ORG] 于 [EVENT_TITLE] 倾情呈现。输入获奖人姓名（默认 [DEFAULT_RECIPIENT]）、荣誉奖项（默认 [DEFAULT_AWARD]）、所属团队与颁奖致敬辞后，旋转中的 3D 切面水晶正面发光镌刻与拉丝黄铜底座铭牌在游弋的体积聚光灯下即时同步刷新。内置三款可实时切换的原创 3D 雕塑造型（切面方尖碑 / 星芒冠冕 / 桂冠徽章）、一键触发盛典揭晓（合成 Web Audio 交响和弦 + 宴会掌声 + 3D 金箔彩纸雨）、预置 8 位虚构获奖人的颁奖队列（支持 CSV 导入与 `localStorage` 本地持久化）、可分享的 `#gift=` 个人领奖专属链接、60fps WebM 揭晓视频录制、离线 2x PNG 装裱证书海报导出、全屏舞台模式与单文件 `src/content.ts` 快速换肤能力。

- 目标受众：需要在年会大屏现场执行颁奖仪式，或向远程分布式团队成员寄送专属数字荣誉时刻的企业活动团队、创始人、研发与设计管理者及组织文化负责人。
- 核心目标：交付一座 100% 浏览器本地运行的殿堂级 3D 数字奖杯工坊与现场颁奖舞台，兼具黑领结宴会厅的厚重仪式感，并支持 `#gift` 专属链接、2x PNG 荣誉证书与 60fps WebM 揭晓短片导出。
- 语气与调性：尊贵、雕塑感、温润且充满庆典敬意——将高级制表与建筑玻璃工艺融汇于黑领结盛典剧场美学之中。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cinzel (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`build.sourcemap: false` 与 `build.minify: 'esbuild'`，确保在任意相对路径下独立静态托管均稳定运行。
  - 在 Tailwind CSS 主题中配置色彩令牌：obsidian（`#070609`）、bronze（`#120E12`）、basalt（`#1B1519`）、champagne（`#E8C478`）、glint（`#FFF0CE`）、crimson（`#B92038`）、alabaster（`#F6F0E6`）、limestone（`#A79A8D`）与 emerald（`#34C785`），并配置字体族 display（'Cinzel', Georgia, serif）、sans（'Plus Jakarta Sans', system-ui, sans-serif）与 mono（'JetBrains Mono', monospace）。
  - 在 `src/main.tsx` 中导入自托管 Fontsource 字重：`@fontsource/cinzel`（600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 将全部默认品牌文案、8 位虚构获奖人名单、奖项快捷预设、奖杯造型定义与灯光金属质感预设集中维护在注释完整的单一模块 `src/content.ts` 中，支持 5 分钟企业品牌替换。
  - 清晰拆分核心模块：Three.js PBR 水晶与黄铜雕塑渲染 + 实时 `CanvasTexture` 镌刻 + 程序化 PMREM 环境反射 + 3D 彩纸位于 `src/stage/TrophyStageEngine.ts`，Web Audio 掌声与交响和弦合成位于 `src/audio/ceremonyAudio.ts`，`#gift=` base64url 编解码与 `localStorage` 颁奖名单状态位于 `src/state/ceremonyStore.ts`，60fps WebM 录屏与 2x PNG 荣誉证书合成位于 `src/export/ceremonyExport.ts`。
  - 在 `WebGLRenderer` 上启用 `preserveDrawingBuffer: true` 与 `toneMapping: THREE.ACESFilmicToneMapping`，确保光学水晶高光反射达到影棚摄影质感，同时保证离线 2x PNG 与 60fps WebM 导出画面纯净明亮。

## 变量
- [BRAND] — 颁奖舞台平台名（默认：「桂冠盛典」）。显示于顶栏徽标与浏览器标题中的虚构颁奖舞台品牌名
- [HOST_ORG] — 颁奖企业或组织名称（默认：「子午工坊」）。镌刻于黄铜底座与 2x PNG 荣誉证书上的虚构颁奖机构
- [EVENT_TITLE] — 颁奖盛典主标题（默认：「年度荣誉颁奖盛典」）。不含任何公历年份或具体日期的常青颁奖标题
- [DEFAULT_RECIPIENT] — 初始展示获奖人姓名（默认：「林知夏」）。页面首次加载时镌刻于 3D 水晶奖杯上的虚构首位获奖人
- [DEFAULT_AWARD] — 初始展示荣誉奖项名称（默认：「卓越匠心桂冠奖」）。实时展示于水晶刻面与舞台铭牌上的年度奖项头衔
- [CREDIT] — 在页脚保留一处小号 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/team-year-end-award-trophy-stage（默认：保留；删除此行即可移除）

下方「页面与区块」中的示例文案按默认值编写。若你修改了变量值，请同步重写所有标题、段落、标签与画面文字，保持相近长度、语气与结构；布局、配色、字体与动效保持原规范。
请将全部文案、素材路径与链接按区块键名集中存放在单个内容文件（例如 `src/content.ts`）中，后续替换内容无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/team-year-end-award-trophy-stage?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
