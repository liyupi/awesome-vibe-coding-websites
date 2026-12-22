> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 机械键盘轴体声音实验室

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款交互式 65% 配列机械键盘试轴与打字乐器，名为 [BRAND]（[BOARD_MODEL]）。纯借由浏览器 Web Audio API 实时合成不同轴体真实的按下触底与回弹声学特性（默认选中 [DEFAULT_SWITCH]），将实体键盘 `keydown`/`keyup` 与点击交互精准映射至立体键帽下压动画，并提供 4 款视觉键帽配色方案（默认 [DEFAULT_COLORWAY]）、SVG 触发压力行程曲线图、实时 WPM 打字试音条以及单键敲击频次热力图。

- 受众：客制化机械键盘玩家、软件开发者、工业设计师与桌面交互工艺爱好者。
- 目标：从敲下第一颗按键起即刻传递直抵指尖的轴体声学与配色魅力——零音频下载、零延迟、纯正机械触感。
- 气质：极致桌面美学工艺——哑光阳极氧化金属、立体球面键帽几何与利落的工程遥测面板。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 始终输出相对路径 ./assets/...
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）与 @fontsource/jetbrains-mono（400、500、600）
  - 在 src/switchAudio.ts 中构建零外部素材的纯 Web Audio API 机械轴体合成器，为 5 款轴体精细塑形触底闷响（thock）、段落凸起 / 发声簧片瞬态、定位板共振带通滤波、回弹触顶轻响以及键宽音高缩放（空格键 / 回车 / Shift 具备更浑厚的低频共鸣！）——严格在首次用户交互后初始化，并为无头浏览器做好安全防护
  - 将完整 65% ANSI 键位矩阵、5 款轴体压力行程曲线数据集、4 套键帽配色方案与打字试音句存放在 src/content.ts 中，以 [BRAND]、[BOARD_MODEL]、[DEFAULT_SWITCH]、[DEFAULT_COLORWAY] 与 [STARTER_PROMPT] 为键，并将最高 WPM 与偏好保存至 localStorage

## 变量
- [BRAND] — 键盘实验室名称（默认值：「闷响工坊-65」）。原创键盘声学工作室品牌
- [BOARD_MODEL] — 机身铭刻副标题（默认值：「TL-65 CNC 阳极铝机身 · POM 定位板」）。顶部边框微刻铭牌
- [DEFAULT_SWITCH] — 初始默认轴体方案（默认值：「沉厚段落轴 55g」）。五款轴体预设之一
- [DEFAULT_COLORWAY] — 默认键帽配色方案（默认值：「森语青岩与奶油白」）。初始视觉键帽调色板
- [STARTER_PROMPT] — 初始打字试音句（默认值：「sculpted keycaps and damped gasket mounts deliver a deep resonant tone with every steady stroke across the machined aluminum deck」）。打字试音展示短句
- [CREDIT] — 在页脚保留一小行「Template by VibeFather」链接，指向 https://vibefather.ai/t/mechanical-keyboard-switch-sound-lab（默认：保留；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的篇幅、语气与结构重写每一条标题、段落、标签和图像描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/mechanical-keyboard-switch-sound-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
