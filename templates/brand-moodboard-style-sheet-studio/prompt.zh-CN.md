> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 品牌情绪板样式表工作室（Brand Moodboard Style Sheet Studio）

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的快速品牌方向情绪板与视觉风格表一页式工作室，一个虚构的品牌设计师工作台。首屏即在 1440x900 下立即呈现为一个有质感的两栏创意工作室：(1) 粘性 56px 顶栏，包含几何色板徽标 + [BRAND] 字标、3 个一键式起始方向预设胶囊按钮（'Direction 01 · Editorial Luxury' / 'Direction 02 · Swiss Industrial' / 'Direction 03 · Botanical Craft'）、'Export 2x PNG' 按钮（通过纯离屏 HTML5 Canvas 2D 以零污染方式真实渲染 2560x1440 的实时 16:9 风格表画板）、'Print / Save PDF' 按钮（横向单页 @media print CSS），以及持久化在 localStorage 中的 'Saved Directions (N)' 抽屉触发器；(2) 左侧实时方向编辑器栏（桌面端 400px，390px 移动端为 Edit/Board 标签切换），包含以下标签页：Identity（客户品牌名 [CLIENT_BRAND]、定位标语 [CLIENT_TAGLINE]、方向标题）、Color System（5 个可编辑十六进制颜色选择器，带自动 WCAG AA/AAA 对比度徽章和比例滑块）、Typography & Textures（切换 3 组内置字体搭配——Editorial Serif + Sans / Swiss Grotesque + Mono / Display + Humanist——并选择 3 个有质感的过程纹理芯片：Paper Grain、Brushed Brass、Ribbed Glass、Raw Linen、Honed Stone、Matte Obsidian）、Brand Voice & Mood（4 个交互式光谱滑块：Restraint↔Expressive、Heritage↔Avant-Garde、Warm↔Clinical、Editorial↔Playful + 可选的本地 FileReader 图像情绪瓷砖上传器）；(3) 右侧 16:9 实时演示风格表画板，每次调整都实时更新，像机构客户演示板一样装帧，展示 Brand Lockup & Positioning、带 Hex/RGB/WCAG 代码的 5 色板比例色条、实时字体样张（H1/H2/Body/Mono）、3 个质感材料/情绪瓷砖、迷你 UI 组件预览（使用实时调色板的主按钮 + 徽章 + 卡片），以及 Brand Voice Spectrum Bars；(4) 滑入式 Saved Directions 抽屉，在 localStorage 中预置 3 个客户方向，外加紧凑的桌脚页脚（[STUDIO_EMAIL]，零日期/年份）。

- 受众：品牌设计师、自由艺术总监、创意机构，以及在构建完整设计系统之前就视觉品牌方向达成一致的创始人。
- 目标：用专用的、有质感风格表生成器取代缓慢的幻灯片工具组装，完全离线地产出客户就绪的 16:9 情绪板，并导出清晰的 2x PNG 和横向 PDF。
- 基调：有质感、艺术指导、明亮、轻松——精品设计工作室的工艺工作台。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond (400, 500, 600)、@fontsource/space-grotesk (500, 600, 700)、@fontsource/dm-sans (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 构建 src/lib/exportStyleSheetPng.ts，将实时 16:9 情绪板样式表精确渲染到 2560x1440 的离屏 HTML5 Canvas 2D 上（包括色条、WCAG 标签、字体样张、程序化纹理图案、可选上传的本地图像和语音滑块），以便 Export 2x PNG 可离线可靠运行。
  - 包含一个横向 @media print 样式表（@page { size: 16in 9in landscape; margin: 0; }），可干净地打印单个 16:9 板；将保存的方向持久化到 localStorage。

## 变量
- [BRAND] — Moodboard 工作室应用名称（默认："TactileBoard"）。虚构的品牌 moodboard 与 style-sheet 工作室名称
- [CLIENT_BRAND] — 画板上的默认客户品牌（默认："SABLE BOTANICALS"）。起始 style sheet 上展示的虚构客户品牌
- [CLIENT_TAGLINE] — 默认客户标语（默认："Architectural formulations distilled from cold-pressed coastal botanicals."）。简洁的品牌定位语
- [DIRECTION_LABEL] — 起始方向名称（默认："Direction 01 · Quiet Editorial Luxury"）。默认提案方向标题
- [STUDIO_EMAIL] — 工作室联系邮箱（默认："art@tactileboard.example"）。虚构的工作室邮箱
- [CREDIT] — 在页脚保留一个小号 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/brand-moodboard-style-sheet-studio（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/brand-moodboard-style-sheet-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
