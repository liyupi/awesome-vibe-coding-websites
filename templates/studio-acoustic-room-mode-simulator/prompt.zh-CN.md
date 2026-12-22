> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 录音室声学房间模态模拟器

请严格按照以下规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余部分请保持不变。

## 简介
为 [BRAND] 打造的富有机械触感的录音室声学房间模态与低频陷阱模拟器（面板铭文「[SUBTITLE]」，初始房间尺寸 [DEFAULT_L]m × [DEFAULT_W]m）。实时求解真实亥姆霍兹房间模态频率，绘制带可交互听音位与低频陷阱摆放的二维驻波声压热力图，并通过 Web Audio API 直接试听精确共振 Hz 纯音。

- 目标受众：混音/母带工程师、播客录音室搭建者、Hi-Fi 发烧友以及建筑声学设计师。
- 核心目标：将晦涩的房间声学公式转化为一目了然的视觉与听觉诊断——直观看到 68 Hz 低频究竟在房间哪些墙角堆积、在音箱上亲耳听到该共振频点，并量化评估墙角低频陷阱对拉平 RT60 混响时间的实际收益。
- 视觉与语气：北欧录音室测量仪器美学——利落的阳极氧化炭灰金属面板、温润白桦木声学条纹意象、锐利精准的科学频谱图，以及纯粹诚实的声学物理。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中始终设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中本地引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 实现精确的矩形房间亥姆霍兹模态计算（声速 c = 343 m/s）、轴向/切向/斜向模态分类、施罗德频率（fc = 2000 * sqrt(RT60/V)）、赛宾 RT60 吸声计算、二维 cos(p*pi*x/L)*cos(q*pi*y/W) 声压场可视化，以及带平滑淡入淡出的 Web Audio API 正弦纯音与低频扫频发生器（安全增益 <= 0.25，杜绝启停爆音）。

## 变量
- [BRAND] — 声学分析仪硬件名称（默认：「模态视界 A-300」）。虚构录音室声学仪器名称
- [SUBTITLE] — 机身面板规格说明行（默认：「30–300 HZ 模态与驻波实验室」）。面板镌刻技术副标题
- [DEFAULT_L] — 默认房间长度（米）（默认：「4.8」）。介于 2.4 至 10.0 米的房间长度
- [DEFAULT_W] — 默认房间宽度（米）（默认：「3.6」）。介于 2.0 至 8.0 米的房间宽度
- [CREDIT] — 在页脚保留一行小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/studio-acoustic-room-mode-simulator（默认：yes；删除本行即可移除）

「页面与区块」中的文案均围绕默认值撰写。如果你的变量值不同，请按相同的篇幅、语气和结构重写每一处标题、段落、标签与画面文案。布局、配色、字体与动效须严格保持不变。
请将所有文案、图片路径与链接集中存放在同一份内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/studio-acoustic-room-mode-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
