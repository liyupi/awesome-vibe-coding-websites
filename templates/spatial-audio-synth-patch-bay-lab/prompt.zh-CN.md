> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 空间音频合成器接线实验室

严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余所有规范保持不变。

## 简介
打造一台可真实演奏的深色阳极氧化铝模块化 Eurorack 合成器与空间立体声声像实验室，命名为 [BRAND]（[CHASSIS_CODE]）。完全由纯客户端 Web Audio API 节点驱动（零外部音频采样文件），让音乐人与充满好奇心的访客自由调节双振荡器、滤波器截止频率/共鸣度、插拔真实垂坠感的 SVG 悬链线调制跳线、在 XY 立体声场雷达上拖拽声源位置、弹奏 13 键合成器键盘条（支持鼠标点击或电脑键盘演奏），并实时凝视一块荧光琥珀色 Canvas 示波器屏幕。

- 目标受众：声音设计师、合成器发烧友、创意开发者以及探索触感浏览器乐器的音乐制作人。
- 目标：在浏览器中交付一台令人难忘、即刻上手的硬件级模块化合成器，提供真实音频合成能力与零门槛操作体验。
- 语气与格调：录音棚硬件级精密感——细腻的阳极氧化铝触感、微光闪烁的琥珀色 CRT 波形轨迹、清晰丝印面板标识以及原汁原味的 Web Audio 即时响应。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 输出静态文件。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 始终输出相对路径 `./assets/...`。
  - 在 `src/main.tsx` 中导入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `src/synthEngine.ts` 中构建整洁稳健、绝不崩溃的 Web Audio API 合成引擎（`Osc A + Osc B -> BiquadFilter lowpass -> StereoPanner + Delay/Feedback spatial width -> Master Gain -> AnalyserNode`），严格在首次用户手势后初始化，通过当前激活的跳线实时动态连接调制增益，并配备醒目的主电源 / 静音总开关。
  - 将 6 套出厂音色预设、音符频率表、跳线定义与界面标签统一收拢在 `src/content.ts` 中，并以 [BRAND]、[CHASSIS_CODE]、[DEFAULT_PRESET]、[DEFAULT_ROOT] 与 [RACK_TAGLINE] 为键值驱动，同时将当前激活预设与自定义跳线持久化至 `localStorage`。

## 变量
- [BRAND] — 模块化合成器机架名称（默认：「矢音机架-04」）。虚构的硬件合成器型号名
- [CHASSIS_CODE] — 面板丝印序列编码（默认：「模块化空间合成器 · 84HP」）。顶部铝制边框微标签
- [DEFAULT_PRESET] — 初始加载的音色预设（默认：「琥珀锋刃主音」）。默认激活预设名称
- [DEFAULT_ROOT] — 基准音高显示徽章（默认：「C4 · 261.6 Hz」）。显示在振荡器监视器上
- [RACK_TAGLINE] — 机型名下方副标题（默认：「双振荡器 Web Audio 接线矩阵与立体声场实验室」）。精炼的硬件功能说明
- [CREDIT] — 在页脚保留一处小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/spatial-audio-synth-patch-bay-lab（默认：是；删除此行即可移除）

「页面与区块」下的文案按上述默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相近长度、语气与结构；布局、色彩、字体与动效严格按规范保留。
将所有文案、图片路径与链接集中存放在同一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/spatial-audio-synth-patch-bay-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
