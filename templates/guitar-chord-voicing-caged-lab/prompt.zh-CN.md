> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 吉他和弦排列与 CAGED 实验室

请严格按照以下规范构建该网站。将 [VARIABLES] 替换为你自己的值，其余设计与实现细节保持不变。

## 简介
一座富有实物触感的交互式吉他和弦排列（Voicing）与 CAGED 指板实验室（[BRAND]，默认预设「[DEFAULT_KEY]」，音色「[TONE_MODE]」，副标「[TAGLINE_NOTE]」）。将明媚日间制琴师工作台美学与可实时弹奏的 15 品交互式 SVG 玫瑰木指板融为一体，内置原生 Web Audio Karplus-Strong 吉他拨弦音频合成（下扫/上扫/分解琶音）、CAGED 分色指型把位浏览器、点击品格反向识别和弦引擎，以及支持 localStorage 持久化的可播放和弦进行音序条。

- 目标受众：吉他手、词曲作者、音乐教师、爵士与新灵魂乐（Neo-Soul）学习者，以及浏览器音乐工具爱好者。
- 核心目标：在单一清爽无杂念的工作台界面里，让吉他和声立即可听可见——点击任意和弦或品格，即刻听见丰润的拨弦声响并看到琴弦实时振动。
- 语气风格：温暖明亮的原声制琴师工作台——云杉面板纸质底色、深邃写实的玫瑰木指板、精密黄铜品丝与一目了然的色彩音程编码。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）与 @fontsource/jetbrains-mono（400、500、600）。
  - 通过原生 Web Audio API 实时合成逼真的吉他拨弦音色（Karplus-Strong 滤波噪声激励或高泛音阻尼振荡器 + 琴体共振峰 BiquadFilter + 立体声温暖延迟），支持切换「钢弦原声（Acoustic Steel）」「温暖尼龙（Warm Nylon）」与「清音爵士电吉他（Clean Jazz Electric）」三种音色——零外部音频文件。
  - 确保所有指板点击、和弦切换与进行回放操作均在首次用户手势时干净利落地唤醒 AudioContext，并同步触发被拨动 SVG 琴弦的视觉振动动画。

## 变量
- [BRAND] — 吉他和弦实验室名称（默认值："品格图谱"）。虚构的触感音乐实验品牌名
- [BRAND_SLUG] — 小写域名标识（默认值："pingetupu"）。用于导出六线谱页脚
- [DEFAULT_KEY] — 初始和弦进行预设名（默认值："G 大调 · 原声民谣与爵士和弦排列"）。启动时默认加载
- [TONE_MODE] — 默认 Web Audio 吉他音色（默认值："钢弦原声吉他"）。初始弦乐音色选择项
- [TAGLINE_NOTE] — 工作室引擎副标题（默认值："CAGED 指板几何 · 实时拨弦音频合成"）。顶栏描述语
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/guitar-chord-voicing-caged-lab（默认：保留；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的篇幅、语气与结构重写所有标题、段落、标签与图片说明；布局、色彩、字体与动效规范保持不变。
将全部文案、图片路径和链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块分键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/guitar-chord-voicing-caged-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
