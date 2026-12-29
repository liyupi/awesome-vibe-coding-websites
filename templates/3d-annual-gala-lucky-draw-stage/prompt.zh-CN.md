> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 年会鎏金球体抽奖舞台

请严格按照下方规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、交互与工程细节保持一致。

## 简介
面向 [BRAND] 打造的 B2B 企业年会全屏 3D 鎏金球体抽奖大屏舞台应用，由 [HOST_ORG] 在 [VENUE_SUBTITLE] 现场呈现。系统以 Three.js 实时渲染悬浮的香槟金与象牙白员工名牌 3D 斐波那契球体星云，四周环绕体积感舞台聚光灯与黄铜浑天仪轨道环；内置 CSV/粘贴导入员工花名册、可配置特等/一等/二等/三等奖档位、严格不重复中奖锁定逻辑、支持 CSV/JSON/2x PNG 获奖海报与 60fps WebM 揭晓视频导出的实时中奖榜单、纯代码合成的 Web Audio 鼓点与铜管号角音效、`localStorage` 本地持久化、全屏舞台专注快捷键，以及单文件 `src/content.ts` 品牌快速替换能力。

- 目标受众：需要在宴会厅 LED 大屏现场投屏，或通过笔记本电脑与手机控场执行抽奖的企业活动导演、HR 与行政团队、创业公司创始人及年会主持人。
- 核心目标：交付一套开箱即用、剧院级质感且 100% 本地浏览器运行的交互式抽奖大屏舞台，具备密码学无偏抽选、富有仪式感的加速与定格节奏、秒级花名册替换与可传播视觉导出能力。
- 语气与调性：庄重、鎏金、克制权威且具剧场感染力，摒弃低俗赌场花哨感——将温润宴会厅礼遇与精密广电级舞美融为一体。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`build.sourcemap: false` 与 `build.minify: 'esbuild'`，确保在任意子路径下使用相对资源路径均可正常运行。
  - 在 Tailwind CSS 主题中配置色彩令牌：obsidian（`#080608`）、bronze（`#130F12`）、slate（`#1C161A`）、champagne（`#E6C27A`）、ivory（`#F7E7C4`）、crimson（`#C4243B`）、porcelain（`#F5EFE6`）、travertine（`#A99C8E`）与 emerald（`#34C785`），并配置字体族 display（'Cormorant Garamond', Georgia, serif）、sans（'Plus Jakarta Sans', system-ui, sans-serif）与 mono（'JetBrains Mono', monospace）。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字重：`@fontsource/cormorant-garamond`（600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 将全部默认文案、主办企业信息、奖项配置与 60 人虚构员工花名册集中维护在注释清晰的单一模块 `src/content.ts` 中，方便活动团队 5 分钟完成品牌换肤。
  - 模块化拆分核心能力：Three.js WebGL 舞台渲染位于 `src/stage/GalaSphereEngine.ts`，程序化 Web Audio 音效合成位于 `src/audio/galaAudio.ts`，无偏加密随机抽选与本地持久化位于 `src/state/drawStore.ts`，离线 2x PNG 海报与 60fps WebM 录屏导出位于 `src/export/stageExport.ts`。
  - 在 Three.js `WebGLRenderer` 上保持 `preserveDrawingBuffer: true`（或在渲染帧回调内即时捕获），确保跨浏览器导出 2x PNG 荣誉海报与 `captureStream(60)` 录制 60fps WebM 均稳定无黑帧。

## 变量
- [BRAND] — 舞台系统品牌名（默认：「鎏光盛典 Live」）。展示于顶部徽标与页面标题中的虚构年会舞台系统名称
- [HOST_ORG] — 主办企业或组织名称（默认：「曦轮智造」）。主办年会的虚构企业名称；可在舞台配置抽屉与 `src/content.ts` 中实时编辑
- [EVENT_TITLE] — 年会盛典主标题（默认：「年度盛典幸运大抽奖」）。不含任何公历年份或具体日期的常青庆典标题
- [VENUE_SUBTITLE] — 舞台或厅堂副标题（默认：「金辉大宴会厅主舞台」）。显示于盛典标题下方的简短场地或仪式说明
- [PRIMARY_CTA] — 主抽奖启动按钮文案（默认：「开启抽奖」）。主舞台核心触发按钮上的简短行动指令
- [CREDIT] — 在页脚保留一处小号 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/3d-annual-gala-lucky-draw-stage（默认：保留；删除此行即可移除）

下方「页面与区块」中的示例文案按默认值编写。若你修改了变量值，请同步重写所有标题、段落、标签与画面文字，保持相近长度、语气与结构；布局、配色、字体与动效保持原规范。
请将全部文案、素材路径与链接按区块键名集中存放在单个内容文件（例如 `src/content.ts`）中，后续替换内容无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-annual-gala-lucky-draw-stage?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
