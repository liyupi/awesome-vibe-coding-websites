> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# FM 合成器李萨如示波实验室

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余所有内容均保持不变。

## 简介
一台富有触感的复音 Web Audio 双算子 FM 合成器与双荧光 CRT 示波器实验台（[BRAND]，默认音色「[DEFAULT_PATCH]」、「[SCOPE_BADGE]」、「[PLAY_HINT]」）。支持音乐人旋动载波:调制波频率比（Carrier:Modulator）、调制深度（Modulation Index）与双组 ADSR 包络，在实时弹奏琴键或开启琶音保持（Arpeggiator Hold）的同时，以 60fps 观看时域波形与 X-Y 李萨如谐波几何图形在荧光屏上律动发光。

- 目标受众：合成器乐手、电子音乐人、声音设计学习者、音频 DSP 程序员与交互式 Web Audio 爱好者。
- 核心目标：让 FM 调频合成变得直观可见且随手成曲——只需将单一频率比滑块从 1:1 拨至 1:3.5，即可立刻听见电钢化作金属钟鸣，并同步目睹 CRT 李萨如谐波结在眼前扭转变形。
- 视觉调性：上世纪中叶日系精密测试仪器风合成器——深色拉丝钢质面板、温润 CRT 荧光辉光、清脆利落的硬件控件，毫无玩具杂乱感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，以确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 实现真正的复音双算子 FM 复音分配引擎（`src/lib/fmSynthEngine.ts`），信号路由为：调制振荡器（`sine`/`triangle`）-> 附带调制 ADSR 的 ModIndex * CarrierFreq Gain 节点 -> 载波振荡器频率（Carrier Osc.frequency）-> 载波 ADSR -> 立体声合唱 / 延迟 -> 主动态压缩器（Master DynamicsCompressor）-> AnalyserNode（并配备独立的辅助 AnalyserNode 或同步相位耦合调制抽头，用于绘制真实发光的 X-Y 李萨如 CRT 轨迹！）。
  - 支持可点击的 2 个八度琴键（`C3–C5`）、实体 QWERTY 键盘演奏（`A,W,S,E,D,F,T,G,Y,H,U,J,K`），以及一键自动**琶音演示 / 和弦保持**按钮，让访客无需双手按住琴键即可立刻边听边拧旋钮！

## 变量
- [BRAND] — FM 合成器工作台品牌（默认值：「利萨合成台」）。虚构的日系实验室 FM 合成器名称
- [BRAND_SLUG] — 小写域名标识（默认值：「lissafm」）。用于导出的音色 JSON 文件名
- [DEFAULT_PATCH] — 初始加载的 FM 音色标签（默认值：「01 · 琉璃电钢簧片 (C:M 1:7)」）。默认音色读数
- [SCOPE_BADGE] — 示波器规格遥测徽章（默认值：「双算子复音 FM · 实时波形与李萨如 CRT」）。顶部面板规格胶囊
- [PLAY_HINT] — 琴键演奏提示文案（默认值：「点击琴键、按 A–K 键，或开启琶音保持」）。琴键条上的精巧引导提示
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/fm-synthesizer-lissajous-scope-lab（默认值：yes；删除此行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写每一处标题、段落、标签和图像描述。布局、色彩、字体与动效保持不变。
请将所有文案、图像路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/fm-synthesizer-lissajous-scope-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
