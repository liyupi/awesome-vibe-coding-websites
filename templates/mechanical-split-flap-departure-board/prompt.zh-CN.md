> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 机械式翻页航班出发信息板（Mechanical Split Flap Departure Board）

请完全按照以下描述构建这个网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一块富有触感的复古 3D 机械翻页式出发与留言板（[BRAND]，初始预设 '[DEFAULT_STATION]'，外壳饰面 '[DEFAULT_FRAME]'）。具备逼真的层叠式 3D 铰链字符鼓动画、程序化 Web Audio 机械翻页咔嗒声、6 个精选动画板主题、可自定义颜色的 6×22 板面编辑器、localStorage 保存的板面，以及全屏 Kiosk 模式。

- 受众：工业设计爱好者、工作室、咖啡馆、创意技术专家，以及寻求标志性动态字体展示的前端爱好者。
- 目标：打造一块即刻令人着迷的机械翻页板，让访客在点击预设、听到并看到 132 块铰链翻片层叠归位的瞬间露出笑容。
- 基调：中世纪欧洲铁路终端硬件——铣削深色铝制边框、精密分体铰链间隙、温暖象牙色窄体交通字体，以及利落的阳极氧化拨动开关。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/oswald（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/oswald（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600），使翻页牌（split-flap）瓦片呈现地道的窄高欧式交通字体效果。
  - 构建一个真正的 3D CSS 透视翻页牌瓦片组件（`src/components/SplitFlapTile.tsx`），将每个单元格拆分为静止的上半部分（下一个字符）、静止的下半部分（当前字符），以及带中心机械接缝与阴影渐变的动画铰链折叠翻片，按真实鼓轮序列（` ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789:-/.!?#` + 纯色瓦片）逐格步进，并带有自然的从左到右波浪式错峰。
  - 通过 Web Audio API 滤波噪声脉冲（`src/lib/flapAudio.ts`）合成地道的柔和机械塑料翻片咔嗒声，并进行干净的节流，使 132 个翻动瓦片产生丰富逼真的火车站波浪声而不削波；在用户点击时干净地解锁音频。

## 变量
- [BRAND] — 翻页式机械硬件板名称（默认：“FlapGrid”）。虚构的动态显示硬件品牌
- [DEFAULT_STATION] — 默认激活的板预设标题（默认：“GRAND CENTRAL EXPRESS”）。首次渲染时加载的起始板
- [DEFAULT_FRAME] — 初始铝制框架表面处理（默认：“Matte Anodized Obsidian”）。默认外壳美学选项
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/mechanical-split-flap-departure-board（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/mechanical-split-flap-departure-board?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
