> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 触感节拍垫鼓机音序器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一台具有触感、工业设计风格的 Web Audio 16 步鼓机与合成器 groovebox，配备物理按压定位橡胶打击垫、6 通道纯 Web Audio 合成引擎、旋转式 BPM/swing 控制、4 个音乐流派预设、实时 Canvas 示波器、键盘打击垫触发，以及一键 URL hash 图案分享。

- 受众：创意技术专家、独立创作者、beatmaker，以及寻求愉悦、响应灵敏的硬件风格互动玩具和音频展示的设计工程师。
- 目标：在首次点击时即传递出 unmistakable 的物理触感与即时的律动制作满足感，同时展示干净的 Web Audio 调度与工业 UI 工艺。
- 基调：精密工业音频硬件——简洁的丝印技术标签、清晰的等宽字体读数，以及零填充营销段落。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist` 中的静态文件。无后端、无服务器代码、无外部 API。
- 安装：
  - npm install

## 变量
- [BRAND] — 硬件单元品牌（默认：“Klangwerk MK-4”）。虚构的桌面律动盒产品名称
- [MODEL_CODE] — 机壳丝印代码（默认：“KW-04 DIGITAL GROOVEBOX”）。印在机壳上的短工业徽标
- [DEFAULT_PRESET] — 启动律动预设（默认：“Lo-Fi Dust”）。预加载的音乐 16 步图案
- [ACCENT_COLOR_NAME] — LED 强调色调（默认：“Signal Orange”）。主 LED 和活动打击垫的强调色
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/tactile-beat-pad-drum-sequencer（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色
- chassis-warm `#E8E5DF` — 机加工哑光暖灰铝制外壳
- deck-recess `#D8D4CC` — 内凹式音序器槽与控制面板
- obsidian-display `#141619` — OLED 示波器与 BPM 遥测屏幕
- keycap-graphite `#2A2D32` — 未激活的触感橡胶步进垫
- signal-orange `#F05A28` — 激活的节拍垫、播放触发键与播放头 LED
- amber-glow `#F59E0B` — 重音节拍、和弦步进与峰值电平表
- phosphor-mint `#34D399` — 实时 OLED 波形示波器轨迹

### 字体排印
- 机壳字标与分区标签：Space Grotesk（OFL），字重 500/600/700
- 丝印徽标、BPM、步进编号与 OLED HUD：JetBrains Mono（OFL），字重 400/500/700

### 布局与动效
- 间距：紧凑的桌面硬件机壳，干净地填满 1440x900 视口，零多余滚动，精密机加工的斜面阴影，16 个步进之间按 4 拍分组留出间隙，并在 390px 移动端提供干净的响应式滚动/堆叠布局。
- 圆角：16px 外铣削外壳，8px 内嵌 OLED 屏幕，6px 触感斜面橡胶垫，圆形旋钮。
- 动效：每个垫子和走带按键都有物理下压行程（translateY 2px + 内阴影压缩）
- 动效：OLED Canvas 上 60fps 平滑的 Web Audio AnalyserNode 示波器波形与 RMS 电平表
- 动效：清晰的预读调度步进播放头 LED 扫掠，与 Web Audio AudioContext.currentTime 精确同步
- 图像：纯工业硬件，用 CSS 机加工渐变、内凹斜面阴影、SVG 旋钮指示器、穿孔扬声器格栅图案和实时 HTML5 Canvas OLED 示波器渲染。零外部照片或音频文件。

## 页面与区块
### Klangwerk MK-4 — 触感节拍打击垫与16步律动盒（`index.html`）
1. **顶部硬件边框与OLED遥测面板** — [BRAND]丝印徽标与[MODEL_CODE]序列号标记，内嵌深色OLED屏幕，承载实时60fps Canvas示波器波形 + 步/小节计数器 + 当前预设读数，搭配走带按键（PLAY/STOP、CLEAR、RANDOMIZE）、主音量与主静音切换，以及分享模式URL哈希按钮（复制编码后的`#p=...`链接并显示确认提示）。
   布局：全宽顶部机箱区域，左侧为品牌/走带控制，中央为清晰OLED Canvas，右侧为预设库 + 工具。
2. **旋转速度、摇摆与流派预设条** — 交互式旋转风格BPM控制（70-160 BPM，支持点击拖拽、+/-步进器和数字读数）、Swing %旋钮（0-65%）、影响真实BiquadFilterNode音色的主滤波器截止/温暖度滑块，以及4个触感预设开关：Lo-Fi Dust（[DEFAULT_PRESET]）、Detroit House、Boom-Bap和Electro——每个都会加载一个即刻律动、音乐上各具特色的6轨模式。
   布局：水平内嵌铝制控制条，带丝印刻度标记和琥珀色发光状态点。
3. **6通道16步触感音序器网格** — 六条纯Web Audio合成轨道：01 KICK（音高包络正弦波 + 次低频冲击）、02 SNARE（带通噪声爆发 + 清脆三角波主体）、03 CL-HAT（高通金属振荡器 + 滤波噪声）、04 CLAP（多抽头滤波噪声爆发）、05 SUB BASS（温暖的锯齿波/正弦波低通贝斯线，音高在各步之间音乐性变化）和06 CHORD（复音温暖小七和弦电钢短击）。每行都有一个触发/预览打击垫（映射到键盘按键1-6或Q/W/E/R/T/Y）、静音（M）和独奏（S）LED按钮、每轨电平条，以及16个斜边橡胶步进垫，按4x4小节分组，带步进重音循环和播放头追逐灯。
   布局：精密水平硬件矩阵，带有清晰的4步小节分隔线（步进1-4、5-8、9-12、13-16），并在390px移动端呈现流畅的触控友好布局。
4. **现场表演打击垫库与键盘图例** — 底部条带包含6个大型厚实方形表演触发垫（对应6个合成通道），用于现场手指鼓演奏，带动态按压闪光、键盘快捷键提示（`Space`播放/停止，`Q W E R T Y`现场打击垫），以及极简丝印硬件图例（无日历年）。
   布局：6列触感橡胶打击垫平台横跨底部机箱边缘。

## 资产
- 字体：通过 `src/main.tsx` 中的 npm 导入自托管 @fontsource/space-grotesk 和 @fontsource/jetbrains-mono
- 图标：为 Play、Square、Volume2、VolumeX、Shuffle、Share2、Trash2 和 Check 使用 lucide-react 图标

## 不要做
- 不要提及或模仿受商标保护的鼓机或合成器品牌（不要 Roland TR-808、Akai MPC、Teenage Engineering、Ableton、Elektron）。
- 不要加载任何外部 .mp3/.wav 音频文件或 CDN URL；在 TypeScript 中使用原生 Web Audio API 振荡器、噪声缓冲区、增益包络和滤波器干净地合成全部 6 个声音。
- 不要在页面加载时自动播放音频——始终严格在用户点击或按键处理程序内部恢复或初始化 AudioContext，并包含一个始终可见的 Master Mute 按钮。
- 不要在机箱或页脚的任何位置放置具体日历年。
- 不要允许损坏的 URL 哈希解析；优雅地忽略格式错误的哈希并回退到默认预设。

---
— Prompt by VibeFather · https://vibefather.ai/t/tactile-beat-pad-drum-sequencer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
