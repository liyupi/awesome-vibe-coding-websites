> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 触感模拟 Hi-Fi 收音机控制台

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一台超触感、中世纪德国工业设计的桌面收音机与 Web Audio 环境音乐控制台，为 [BRAND]（[MODEL_CODE] · [EDITION_LINE]）打造。以温暖的陶瓷米白、拉丝哑光铝、信号橙、森林绿与石板表盘墨色精心打造，这台实体桌面接收机占据平静工作室桌面的中心位置，配有精密圆形穿孔扬声器格栅、发光的暖琥珀色 FM 玻璃频率刻度（88.0–108.0 MHz）、双跳动模拟 VU 表、实时磷光琥珀色 Canvas 示波器、带配重可拖拽的旋转 FM 调谐轮、可拖拽的 Bass/Mid/Treble/Volume 机加工旋钮，以及弹簧定位机械按键（Power、Vinyl Crackle、Tape Warmth、Stereo Wide、Sleep Timer）。打开 Power 会点亮暖琥珀色背光，并完全通过代码使用 Web Audio API 合成 5 个丰富的环境电台，当你扫过刻度时会有逼真的电台间 FM 静电噪声。

- 受众：设计师、创意开发者、音频爱好者、专注类应用构建者，以及赞美触感工业 UI 工艺的产品团队。
- 目标：在浏览器中创造一个令人难忘、值得进博物馆的触感硬件物件，它在第 1 帧看起来就像工业设计标志，并且在转动、点击和聆听时感觉真正鲜活。
- 基调：功能性工业之美——诚实的几何、触感的精确、温暖的模拟怀旧，零霓虹游戏玩家套路。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }，以便相对资源在任何位置都能干净地解析。
  - 在 src/main.tsx 中直接导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/radioEngine.ts 中构建一个干净、无爆音的纯 Web Audio API 合成引擎（严格在点击触感电源按钮或电台预设时初始化），包含 5 个分布在 88.0–108.0 MHz 之间的独特程序化音景：89.4 MHz 'Lo-Fi Warm Chords'（经过滤波的失谐 Rhodes/电钢琴和弦进行）、93.2 MHz 'Alpine Rain & Cedar'（塑形立体声粉红/棕色噪声雨声 + 轻柔风声）、97.8 MHz 'Midnight Tape Drone'（丰富的谐波五度 + 缓慢 LFO 磁带颤动）、101.6 MHz 'Studio Metronome Jazz'（柔和的刷擦脉冲 + 温暖的低音音符）和 105.8 MHz 'Shortwave Observatory'（温和的音调信标 + 大气微光），在电台之间与带通 FM 调谐静电平滑混合，真实 BiquadFilter 三段式 EQ（Bass/Mid/Treble）、可选的 Vinyl Crackle & Tape Saturation 开关、机械开关咔嗒声，以及一个 AnalyserNode 为实时双 VU 指针和示波器提供输入。
  - 在 src/content.ts 中集中管理品牌变量、电台频率、电台节目说明和键盘快捷键（Space Power、←/→ 微调、1–5 电台预设、M 静音）。
  - 确保物理桌面接收机即使在按下电源之前也能呈现丰富的触感美感（微妙的待机暖光 + 清晰诱人的 'PRESS POWER TO TUNE' 橙色提示），并干净地适配 1440x900 桌面和 390x844 移动端，零水平溢出或控制台错误。

## 变量
- [BRAND] — 工业音频工坊名称（默认：“Klangwerk”）。虚构的中世纪现代工业音频品牌
- [MODEL_CODE] — 硬件接收器型号代码（默认：“T-64”）。机箱上雕刻的型号印记
- [EDITION_LINE] — 机箱丝印副标题（默认：“HIGH FIDELITY RECEIVER”）。面板上雕刻的小字说明
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/tactile-analog-hi-fi-radio-console（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/tactile-analog-hi-fi-radio-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
