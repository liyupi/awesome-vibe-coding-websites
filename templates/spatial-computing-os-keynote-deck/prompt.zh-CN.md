> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 空间计算操作系统主题演讲幻灯片

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
一场 10 页、16:9 的交互式硬件与操作系统发布主题演讲，面向 [BRAND]，运行 [OS_NAME]（'[HEADLINE_SPEC]'、'[KEYNOTE_TAG]'）。将光学玻璃质感的演示工艺与实时空间深度探索、交互式光学锐度滑块以及爆炸式硬件示意图相结合。

- 受众：硬件产品团队、空间计算开发者、工业设计师和深科技投资者。
- 目标：打造一个无可置疑的权威硬件主题演讲舞台，将密集的光学、芯片和延迟规格转化为可亲手操作的交互式演示。
- 基调：精密工业工程——光学清晰度、锐利排版、零噱头。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/index.css 中添加专用的 @media print 样式表，隐藏导航 HUD/模态框/注释，并以精确的 16:9 横向宽高比和 break-after: page 打印全部 10 张幻灯片。

## 变量
- [BRAND] — 空间计算硬件产品名称（默认：“Lumina Arc”）。虚构的头显／空间计算机名称
- [BRAND_SLUG] — 小写域名标识（默认：“luminaarc”）。用于 SDK CLI 与媒体联络
- [OS_NAME] — 操作系统名称（默认：“ArcOS 3.0”）。空间操作系统标签
- [HEADLINE_SPEC] — 旗舰光学规格行（默认：“72 PPD Micro-OLED · 9.4ms Motion-to-Photon”）。主视觉工程亮点标注
- [KEYNOTE_TAG] — 主题演讲眉标徽章（默认：“Product Keynote · Spatial Architecture”）。顶部眉标
- [CREDIT] — 在页脚保留一个小号“Template by VibeFather”链接，指向 https://vibefather.ai/t/spatial-computing-os-keynote-deck（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/spatial-computing-os-keynote-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
