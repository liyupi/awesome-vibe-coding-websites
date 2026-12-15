> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 浏览器多轨 DAW 工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 构建一个真正可演奏、触感真实、受硬件启发的浏览器多轨 DAW 与钢琴卷帘工作室，预载 '[SESSION_NAME]'（[DEFAULT_BPM]，[KEY_SIGNATURE]）。采用温暖的哑光录音棚控制台炭灰色（`#121418`）、拉丝阳极氧化铝条带、琥珀色走带 LED、祖母绿/珊瑚/青色轨道颜色编码，以及 Braun 风格的旋钮，运行坚如磐石的程序化 Web Audio 引擎，零外部采样。功能包括 6 条独立实时轨道（1. 8 音色合成鼓组：Kick、Snare、Clap、Closed Hat、Open Hat、Rim、Tom、Ride；2. 带谐振低通包络的模拟锯齿/超低音贝斯；3. 温暖失谐复音 Pad；4. 2 算子 FM 钟声主音；5. 拨弦琶音器；6. 滤波和弦/噪声氛围），由无漂移的 Web Audio 前瞻调度器（`70–180 BPM`，Swing `0–65%`，4 小节 / 64 步循环）驱动。融合三个可无缝切换/停靠的工作室界面：（1）多轨编曲与 Pattern 启动矩阵（6 轨 × 4 小节片段，带波形/MIDI 迷你预览、轨道静音/独奏/预备录音/音量、Pattern A/B/C/D 切换），（2）精密钢琴卷帘 MIDI 与鼓步进编辑器（可点击键盘栏实时试听音符，绘制/拖动/调整大小/删除音符，吸附 `1/4–1/16`，Minor/Major/Dorian/Pentatonic 音阶锁定高亮，停靠式交互力度泳道条形编辑器），以及（3）工作室混音器与合成器机架控制台（每轨垂直推子带实时峰值表、声像旋钮、3 段 EQ、Reverb 与 Stereo Ping-Pong Delay 发送旋钮，以及针对所选乐器的可编辑合成器音色控制——Cutoff、Resonance、Attack、Decay、Detune），并在顶部走带栏配备实时 Master FFT 频谱与立体声 VU 表。预载 5 个丰富、真正具有音乐性的 4 小节会话（Berlin Minimal、Tokyo Lo-Fi Jazz、Retrowave Arpeggio、Deep Dub Chords、UK Breakbeat），以及一个真正的离线 **Stereo `.wav` Master Bounce 导出器**，使用 `OfflineAudioContext` + RIFF WAV 编码器 + JSON 会话保存/加载！

- 受众：电子音乐人、beatmaker、独立游戏音频设计师、Web Audio 开发者与创意技术专家。
- 目标：创建一个令人难忘、真正具有音乐性的浏览器 DAW，在第一帧就看起来像旗舰桌面工作室，并能离线生成真正经过母带处理的 WAV 曲目。
- 基调：触感工作室硬件遇上斯堪的纳维亚音频精度：克制的暗色对比、温暖的磷光点缀、清脆的节奏清晰度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/ 下架构 14+ 个模块化 TypeScript 文件（audioEngine.ts 管理 AudioContext/OfflineAudioContext + 主总线 + 算法脉冲响应卷积混响（Convolution Reverb）+ 立体声延迟（Stereo Delay）+ AnalyserNode；synths.ts 包含程序化模拟贝斯（Analog Bass）、失谐复音铺底（Detuned Poly Pad）、2-Op FM 主音（2-Op FM Lead）、拨弦琶音（Pluck Arp）、氛围音色（Atmos）和 8 声部鼓组（8-Voice Drum Kit）；scheduler.ts 为无漂移前瞻步进时钟，支持摇摆（swing）；wavExporter.ts 使用真实 OfflineAudioContext 导出 4 小节立体声 16-bit PCM WAV），src/presets/（sessions.ts 包含 5 个真正具有音乐性的 6 轨 64 步作品，调性分别为 C Minor / F Dorian / A Minor / D Minor / G Minor），src/store/（dawStore.ts 支持 50 步撤销/重做及 localStorage），src/components/（TransportBar.tsx、ArrangementView.tsx、PianoRollEditor.tsx、DrumGridEditor.tsx、MixerSynthRack.tsx、MasterMeter.tsx），以及 src/exporters/（exportSession.ts）。
  - 优雅处理浏览器 AudioContext 自动播放规则：在用户手势之前绝不抛出控制台错误；在点击播放、键盘按键或绘制音符时干净地初始化/恢复 AudioContext，并在播放开始前显示微妙的视觉空闲波形/FFT 曲线。
  - 在 PianoRollEditor.tsx 中，支持点击添加音符、点击删除或右键删除、拖动右边缘调整时值、垂直/水平拖动以移调/移动、音阶行着色、实时播放头扫描条，以及同步的底部力度轨道（Velocity Lane），拖动条形可缩放每个音符的增益。
  - 在 MixerSynthRack.tsx 中，构建自定义触感旋钮（垂直拖动或滚轮）用于滤波器截止（Filter Cutoff）、共振（Resonance）、起音（Attack）、衰减（Decay）、声像（Pan）、混响发送（Reverb Send）和延迟发送（Delay Send），并配有平滑的垂直通道推子和实时峰值 LED 表。
  - 实现真正的离线导出：母带处理后的立体声 `.wav` 下载（通过 OfflineAudioContext 在 <1s 内渲染完成！）、JSON 会话保存/加载，以及 MIDI 事件 CSV/文本记谱转储。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下，对全部 5 个流派会话、切换轨道（Piano Roll 与 Drum Grid）、切换 Mixer Rack、绘制音符以及 WAV/JSON 导出进行彻底验证，确保零控制台错误。

## 变量
- [BRAND] — DAW 工作室名称（默认："Taktik Studio"）。虚构的音频工作站品牌
- [SESSION_NAME] — 默认项目会话（默认："Berlin Minimal Session"）。初始加载的多轨音乐会话
- [DEFAULT_BPM] — 初始速度显示（默认："124 BPM"）。起始速度标签
- [KEY_SIGNATURE] — 会话音乐调性（默认："C Minor"）。默认音阶高亮调性
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/browser-multi-track-daw-studio（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/browser-multi-track-daw-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
