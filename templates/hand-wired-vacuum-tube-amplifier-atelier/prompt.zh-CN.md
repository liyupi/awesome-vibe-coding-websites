> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 手工接线真空管放大器工坊

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [CITY] 的 [BRAND] 打造一个定制实拍照片、手工接线的真空管吉他音箱工坊网站（'[CIRCUIT_NOTE]'、'[QUEUE_BADGE]'）。将 4 张温暖发光的录音棚照片与一个交互式 Tube Topology / Cabinet Configurator SVG、一个实时 Web Audio Clean-to-Crunch Harmonic Saturation Bench，以及一个 localStorage Custom Chassis Queue Drawer 相结合。

- 受众：录音室吉他手、录音棚制作人、精品设备收藏家，以及独立电子管音箱手工制作匠人。
- 目标：让音乐人感受手工焊接的粗花呢与发光玻璃电子管的触觉温度，调校出他们确切的功率/电子管/箱体配置，并在浏览器中真正听到不对称电子管谐波的绽放。
- 基调：精品录音棚工艺——温暖的琥珀色真空管辉光、漆面复古亚麻的触感、诚实的电子工艺。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 从 https://media.vibefather.ai/assets/39d3decd-8fff-4d8f-a760-add3be78204a/ 下载全部 4 张托管真实摄影图版到 public/images/，并通过相对路径 ./images/... 引用。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 通过 Karplus-Strong / 加法谐波 Web Audio API 原生合成拨弦吉他和弦连复段，并经由真实的非对称 WaveShaper 电子管饱和曲线、3 段 BiquadFilter 音色栈、类脉冲弹簧混响延迟网络以及实时 Canvas 谐波/波形分析器（零外部 WAV/MP3 文件）。

## 变量
- [BRAND] — 精品电子管放大器制造商名称（默认：“Alden & Valve”）。虚构的手工接线吉他放大器工坊
- [BRAND_SLUG] — 小写域名标识（默认：“aldenandvalve”）。用于工坊邮件联系
- [CITY] — 放大器工坊所在城市（默认：“Austin & Portland”）。电子工艺工作室所在地
- [CIRCUIT_NOTE] — 核心接线与变压器规格（默认：“Point-to-Point Turret Board · Paper-Wound Iron”）。主视觉工艺副标题
- [QUEUE_BADGE] — 当前机箱工位排期（默认：“Chassis #064 · 10-Week Hand-Solder Queue”）。不含年份的稀缺生产状态
- [CREDIT] — 在页脚保留一个小号“Template by VibeFather”链接，指向 https://vibefather.ai/t/hand-wired-vacuum-tube-amplifier-atelier（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/hand-wired-vacuum-tube-amplifier-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
