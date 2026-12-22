> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 欧几里得复节拍律动音序器

请严格按照以下规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余部分请保持不变。

## 简介
为 [BRAND] 打造的极具硬件触感的 6 轨欧几里得复节拍鼓机与贝斯律动工作站（铭文「[MODEL_CODE]」、「[STUDIO_TAG]」，默认速度「[DEFAULT_BPM]」BPM）。通过旋转的 Bjorklund 欧几里得节奏多边形驱动 Web Audio API 纯合成 6 路模拟建模音色，并支持导出真正的二进制 `.mid` 标准 MIDI 文件。

- 目标受众：电子音乐制作人、现场编程音乐人（Live Coder）、合成器爱好者、声音设计师，以及寻找即开即用浏览器乐器的创意技术开发者。
- 核心目标：在指尖还原一台传世级北欧精密铣削录音室鼓机的质感——即刻响起令人愉悦的律动、迷人的实时几何视觉反馈，以及可直接拖入任意 DAW 的实用 MIDI 导出能力。
- 视觉与语气：北欧工业硬件触感——哑光阳极氧化金属机身、滚花旋转编码器、发光 LED 环状电平表，以及严谨精密的录音室声学气质。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中始终设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中本地引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 在纯 TypeScript 中实现 Bjorklund 欧几里得节奏分配算法（带旋转偏移量 r 的 E(k, n)）、采样级精准的 Web Audio API 前瞻调度器（25ms 心跳 / 100ms scheduleAheadTime）、6 路纯算法合成 Web Audio 音色（零外部 WAV/MP3 文件），以及真正的二进制标准 MIDI 文件（.mid）Type-0/Type-1 编码器。

## 变量
- [BRAND] — 硬件律动音序器名称（默认：「多面律动 EP-6」）。虚构北欧合成器品牌名称
- [MODEL_CODE] — 机身面板型号铭牌（默认：「欧几里得复节拍引擎」）。铝制边框镌刻的技术副标题
- [DEFAULT_BPM] — 初始录音室速度 BPM（默认：「122」）。介于 70 至 175 BPM 的起始速度
- [STUDIO_TAG] — 机身丝印规格行（默认：「6 路 WEB AUDIO · 离线 MIDI 导出」）。机身次级镌刻标签
- [CREDIT] — 在页脚保留一行小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/euclidean-polymeter-groove-sequencer（默认：yes；删除本行即可移除）

「页面与区块」中的文案均围绕默认值撰写。如果你的变量值不同，请按相同的篇幅、语气和结构重写每一处标题、段落、标签与画面文案。布局、配色、字体与动效须严格保持不变。
请将所有文案、图片路径与链接集中存放在同一份内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/euclidean-polymeter-groove-sequencer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
