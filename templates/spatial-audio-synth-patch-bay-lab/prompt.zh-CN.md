> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 空间音频合成器接线面板实验室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个可演奏的深色铝合金模块化 Eurorack 合成器与空间立体声声像实验室，名为 [BRAND]（[CHASSIS_CODE]）。完全由真实的客户端 Web Audio API 节点驱动（零外部采样文件），让音乐人和好奇的访客可以调节双振荡器、滤波器截止/共振，连接真实的 SVG 悬链线调制线缆，在 XY 立体声场雷达上拖动声源，演奏 13 键合成器条（点击或电脑键盘），并观看实时磷光琥珀色 Canvas 示波器。

- 受众：声音设计师、合成器爱好者、创意开发者和探索触感式浏览器乐器的音乐制作人。
- 目标：在浏览器中提供令人难忘、即刻可演奏的硬件级模块化合成器体验，具备真正的音频合成和零阻力。
- 基调：录音室硬件精度——触感阳极氧化铝、发光的琥珀色 CRT 轨迹、清晰的丝网印刷图例，以及真实的 Web Audio 响应性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 始终输出相对的 ./assets/... 路径
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）
  - 在 src/synthEngine.ts 中构建一个干净、防崩溃的 Web Audio API 合成引擎（Osc A + Osc B -> BiquadFilter 低通 -> StereoPanner + Delay/Feedback 空间宽度 -> Master Gain -> AnalyserNode），严格在首次用户手势时初始化，具有由活动 patch-bay 线缆控制的真实动态增益连接，以及一个明确无误的 Master Power / Mute 开关
  - 将 6 个出厂预设、音符频率、patch 定义和标签保留在 src/content.ts 中，以 [BRAND]、[CHASSIS_CODE]、[DEFAULT_PRESET]、[DEFAULT_ROOT] 和 [RACK_TAGLINE] 为键，将活动预设和自定义 patch 保存到 localStorage

## 变量
- [BRAND] — 模块化合成器单元名称（默认："VektorRack-04"）。虚构的硬件合成器型号名称
- [CHASSIS_CODE] — 丝网印刷面板序列号（默认："MODULAR SPATIAL SYNTH · 84HP"）。顶部铝制边框上的微型标签
- [DEFAULT_PRESET] — 初始加载的补丁预设（默认："Amber Blade Lead"）。默认激活预设名称
- [DEFAULT_ROOT] — 显示的参考音高徽标（默认："C4 · 261.6 Hz"）。显示在振荡器监视器上
- [RACK_TAGLINE] — 单元名称下方的副标题（默认："Dual-Oscillator Web Audio Patch Bay & Stereo Field Lab"）。紧凑的硬件描述
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/spatial-audio-synth-patch-bay-lab（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/spatial-audio-synth-patch-bay-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
