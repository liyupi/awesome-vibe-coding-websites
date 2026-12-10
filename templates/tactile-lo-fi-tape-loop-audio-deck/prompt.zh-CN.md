> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 触感低保真磁带循环音频播放器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一台可触控、可演奏的复古 4 轨卡式磁带 lo-fi 磁带机，名为 [BRAND]（[CHASSIS_SPEC]，装载 [DEFAULT_TAPE]，磁带库存为 [TAPE_STOCK]）。完全通过浏览器 Web Audio API 合成 4 条温暖的程序化 lo-fi 音乐分轨（零 .mp3/.wav 文件），让用户转动真实动画 SVG 磁带卷盘，调节 Tape Speed、Wow/Flutter 和 Warmth 饱和旋钮，混合 4 个插槽式通道推子并配有 Mute/Solo 按钮，观看双发光模拟 VU 指针实时反应，并将自定义磁带混音保存到 localStorage。

- 受众：Lo-fi 音乐爱好者、beatmaker、创意编程者、写作者和工业设计硬件爱好者。
- 目标：在浏览器中直接交付一台即时舒缓、极具触感的模拟卡带工作台，具备真实的程序化 lo-fi 声音且零下载。
- 基调：温暖的模拟怀旧感——拉丝香槟铝、深胡桃木侧板、琥珀背光 VU 玻璃、清晰的丝网印刷标记。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 始终输出相对的 ./assets/... 路径
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）
  - 在 src/tapeAudio.ts 中实现一个防崩溃、纯 Web Audio API 的 4 轨 lo-fi 生成式循环音序器（轨道 1：温暖的失谐 Rhodes 风格电钢琴 7/9 和弦进行，轨道 2：Sub 三角波贝斯线，轨道 3：滤波粉红噪声雨声 + 柔和黑胶爆裂声，轨道 4：轻柔的刷鼓底鼓/边击律动），接入真实的每轨 GainNodes -> Master Biquad 低通磁带温暖滤波器 + 微妙的 LFO 音高 Wow/Flutter + AnalyserNode 用于实时模拟 VU 指针表 — 严格在首次用户手势时初始化，零外部音频资源
  - 在 src/content.ts 中存储 4 个可切换的情绪磁带卡带（'Midnight Rain'、'Kyoto Study'、'Sunlit Porch'、'Analog Drift'）、和弦声部和机箱雕刻，以 [BRAND]、[CHASSIS_SPEC]、[DEFAULT_TAPE]、[TAPE_STOCK] 和 [STUDIO_NOTE] 为键，将推子混音和活动卡带保存到 localStorage

## 变量
- [BRAND] — 磁带机品牌名（默认："PortaLoop-4"）。虚构的复古 4 轨卡座品牌
- [CHASSIS_SPEC] — 丝网印刷面板序列号（默认："MODEL PL-44 · 4-TRACK TAPE SYNTH"）。香槟色边框上的微型标签
- [DEFAULT_TAPE] — 默认装载的磁带盒（默认："Midnight Rain · 74 BPM"）。印在卡带外壳上的标签
- [TAPE_STOCK] — 卡带配方标签（默认："TYPE II CHROME · C-90"）。印在卡带角落
- [STUDIO_NOTE] — 品牌下方的副标题（默认："4-Stem Procedural Lo-Fi Cassette Instrument"）。简洁的乐器标语
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/tactile-lo-fi-tape-loop-audio-deck（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/tactile-lo-fi-tape-loop-audio-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
