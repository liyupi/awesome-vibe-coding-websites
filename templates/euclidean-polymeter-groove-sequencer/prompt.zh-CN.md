> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 欧几里得复合节拍律动音序器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一台触感十足、灵感源自硬件的 6 轨欧几里得多项式节奏鼓打贝斯律动盒，面向 [BRAND]（'[MODEL_CODE]'、'[STUDIO_TAG]'，默认 '[DEFAULT_BPM]' BPM）。通过 Web Audio API 合成 6 个模拟建模音色，由旋转的 Bjorklund 欧几里得节奏多边形驱动，并可导出真实的二进制 .mid MIDI 文件。

- 受众：电子音乐制作人、现场编程爱好者、合成器发烧友、声音设计师，以及寻找即开即用浏览器乐器的创意技术工作者。
- 目标：手感如同指尖下的一台传世级精密加工的斯堪的纳维亚录音室鼓机——即时的音频满足感、令人着迷的实时几何反馈，以及可导入任何 DAW 的实用 MIDI 导出。
- 基调：触感十足的斯堪的纳维亚工业硬件——哑光阳极氧化表面、滚花旋转旋钮、发光的 LED 环形电平表，以及精准的录音室声学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 实现 Bjorklund 的欧几里得节奏分布算法（E(k, n) 带旋转偏移 r）、采样精确的 Web Audio API 前瞻调度器（25ms tick / 100ms scheduleAheadTime）、6 个纯合成 Web Audio 声部（无外部 WAV/MP3 文件），以及纯 TypeScript 实现的真实二进制标准 MIDI 文件（.mid）Type-0/Type-1 编码器。

## 变量
- [BRAND] — 硬件律动盒名称（默认："Polygroove EP-6"）。虚构的斯堪的纳维亚合成器品牌名
- [MODEL_CODE] — 机壳面板型号铭牌（默认："EUCLIDEAN POLYMETER ENGINE"）。铝制边框上的雕刻技术副标题
- [DEFAULT_BPM] — 初始录音室速度 BPM（默认："122"）。起始速度介于 70 与 175 BPM 之间
- [STUDIO_TAG] — 机壳丝印规格行（默认："6-VOICE WEB AUDIO · OFFLINE MIDI"）。次级雕刻机壳标签
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/euclidean-polymeter-groove-sequencer（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案按默认值撰写。若你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/euclidean-polymeter-groove-sequencer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
