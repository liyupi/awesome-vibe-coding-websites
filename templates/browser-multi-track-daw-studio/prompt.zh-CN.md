> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 浏览器多轨 DAW 工作站

请严格按照以下说明构建此网站。请将所有 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互请完整保留。

## 简介
为 [BRAND] 打造一款真正可演奏、触感鲜明且致敬经典硬件的浏览器多轨 DAW 与钢琴卷帘工作站，预加载工程「[SESSION_NAME]」（[DEFAULT_BPM]，[KEY_SIGNATURE]）。整体采用温润哑光录音棚控台炭黑（`#121418`）、拉丝阳极氧化铝饰条、琥珀色走带指示灯、翡翠/珊瑚/青色分轨色标及博朗风格旋钮设计，底层运行稳如磐石、零外部采样的纯程序化 Web Audio 音频引擎。内置 6 条独立实时音轨（1. 8 声部合成鼓组：底鼓 Kick、军鼓 Snare、拍手 Clap、闭镲 Closed Hat、开镲 Open Hat、鼓边 Rim、通鼓 Tom、叮叮镲 Ride；2. 带谐振低通包络的模拟锯齿/次低音贝斯；3. 温暖失谐复音铺底 Pad；4. 双算子 FM 铃音主奏 Lead；5. 弹拨琶音器 Pluck Arp；6. 滤波和弦/噪声氛围轨 Atmos），由零漂移的 Web Audio 前瞻调度时钟驱动（`70–180 BPM`、摇摆度 Swing `0–65%`、4 小节 / 64 步循环）。整合三大无缝切换/停靠的工作室界面：（1）多轨编曲与片段触发矩阵（6 条音轨 × 4 小节音频片段，含波形/MIDI 迷你预览、分轨静音/独奏/录音待命/音量、Pattern A/B/C/D 切换），（2）精密钢琴卷帘 MIDI 与鼓机步进编辑器（支持点击即试听音高的琴键栏、绘制/拖拽/缩放/删除音符、吸附精度 `1/4–1/16`、小调/大调/多利亚/五声音阶锁定高亮，以及底部联动的交互式力度柱状编辑道），以及（3）混音台与合成器机架控台（每轨配备带实时峰值电平表的垂直推子、声像旋钮、三段均衡 EQ、混响与立体声乒乓延迟发送旋钮，以及当前选中乐器的可编辑合成器音色参数——截止频率 Cutoff、谐振 Resonance、起音 Attack、衰减 Decay、失谐 Detune），并搭配顶栏实时总输出 FFT 频谱与立体声 VU 电平表。预置 5 首丰富且极具音乐性的 4 小节曲目工程（柏林极简、东京 Lo-Fi 爵士、复古合成波琶音、深邃 Dub 和弦、英伦碎拍 Breakbeat），支持通过 `OfflineAudioContext` + RIFF WAV 编码器离线导出真正的 **立体声 `.wav` 母带混缩文件**，并支持 JSON 工程保存与加载！

- 目标受众：电子音乐人、节拍制作人、独立游戏音频设计师、Web Audio 开发者及创意技术从业者。
- 目标：打造一款首帧即具旗舰桌面音频工作站气场、真正可编曲发声并能离线导出母带 WAV 的难忘浏览器 DAW。
- 语调：实体硬件触感融合北欧音频精密美学：克制的深色对比度、温润荧光磷光点缀与明晰利落的节奏层次。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在以下目录中构建 14+ 个模块化 TypeScript 文件：src/engine/（audioEngine.ts 管理 AudioContext/OfflineAudioContext + 主总线 + 算法脉冲响应卷积混响 + 立体声延迟 + AnalyserNode；synths.ts 实现程序化模拟贝斯、失谐复音铺底、双算子 FM 主奏、弹拨琶音、氛围层与 8 声部鼓组；scheduler.ts 零漂移带摇摆度的前瞻步进时钟；wavExporter.ts 基于 OfflineAudioContext 的 4 小节立体声 16-bit PCM WAV 真实母带导出）、src/presets/（sessions.ts 含 5 首真正具备音乐性的 6 轨 64 步编曲，分别采用 C 小调 / F 多利亚 / A 小调 / D 小调 / G 小调）、src/store/（dawStore.ts 支持 50 步撤销/重做与 localStorage 持久化）、src/components/（TransportBar.tsx、ArrangementView.tsx、PianoRollEditor.tsx、DrumGridEditor.tsx、MixerSynthRack.tsx、MasterMeter.tsx），以及 src/exporters/（exportSession.ts）。
  - 优雅处理浏览器 AudioContext 自动播放策略：在用户交互前绝不抛出控制台错误；点击播放、琴键试听或绘制音符时干净初始化/恢复 AudioContext，并在未播放时呈现克制的待机波形/FFT 曲线。
  - 在 PianoRollEditor.tsx 中支持点击新增音符、点击或右键删除、拖拽右边缘调整时值、垂直/水平拖拽移调或移动位置、音阶行着色提示、实时播放头扫频线，以及同步联动的底部力度轨道（拖拽力度条实时缩放单音增益）。
  - 在 MixerSynthRack.tsx 中打造自定义触感旋钮（垂直拖拽或滚轮调节），用于控制滤波截止、谐振、起音、衰减、声像、混响发送与延迟发送，旁侧配备带实时峰值 LED 电平表的丝滑垂直通道推子。
  - 实现真正的离线导出：母带立体声 `.wav` 下载（经由 OfflineAudioContext 在 <1s 内渲染完成！）、JSON 工程保存/加载，以及 MIDI 事件 CSV/文本谱表导出。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 全面验证：覆盖全部 5 套风格预设、切换音轨（钢琴卷帘 vs 鼓机网格）、切换混音机架、绘制音符与 WAV/JSON 导出，且全程零控制台报错。

## 变量
- [BRAND] — DAW 工作站品牌名（默认：「节拍工坊」）。虚构的音频工作站品牌
- [SESSION_NAME] — 默认工程名称（默认：「柏林极简工程」）。初始加载的多轨音乐工程
- [DEFAULT_BPM] — 初始速度显示（默认：「124 BPM」）。默认曲速标签
- [KEY_SIGNATURE] — 工程调性（默认：「C 小调」）。默认音阶高亮调性
- [CREDIT] — 在页脚保留一个小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/browser-multi-track-daw-studio（默认：是；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的篇幅、语调与结构重写所有标题、段落、标签与配图描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/browser-multi-track-daw-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
