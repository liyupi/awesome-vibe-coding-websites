> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 垂直水培温室农场演示文稿

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简报
为 [BRAND]（'[ROUND_BADGE]'、'[AG_THESIS]'、'[HERO_METRIC]'）制作一份 10 页、16:9 实景照片风格的北欧混合式阳光垂直水培温室路演幻灯片。将 4 张清晰的建筑温室图版与一个交互式 4-Crop Yield Explorer SVG 以及一个实时 Glasshouse Module Unit-Economics Simulator 搭配使用。

- 受众：气候基础设施基金、可持续农业风投、杂货零售供应链合作伙伴，以及项目融资贷款方。
- 目标：将失败的黑暗仓库 LED 农场与可盈利的阳光玻璃加废热混合式温室进行对比——证明电力消耗降低 68%、水循环利用率达 95%，以及具备可融资性的 4-wall 单位经济模型。
- 基调：明亮的北欧建筑专著风格——清晰的日光通透感、鲜活的叶绿素翡翠色实证、温暖的雪松结构，以及严谨的杂货单位经济测算。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/instrument-serif（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 从 https://media.vibefather.ai/assets/5bb6c7e2-e323-4edd-bc7d-87049dac54af/ 下载全部 4 张托管的真实温室摄影图版到 public/images/，并通过相对路径 ./images/... 引用。
  - 在 src/main.tsx 中导入 @fontsource/instrument-serif（400）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏交互式 HUD/模态框/注释，并以精确的 16:9 横向宽高比打印全部 10 张幻灯片，使用 break-after: page。

## 变量
- [BRAND] — 水培温室公司名称（默认：“VerdantGlass Farms”）。虚构的受控环境农业科技品牌
- [BRAND_SLUG] — 小写域名标识（默认：“verdantglass”）。用于投资者联系邮箱
- [ROUND_BADGE] — 融资轮次眉标（默认：“Series B · $52M Hybrid Glasshouse Rollout”）。机密演示文稿徽标
- [AG_THESIS] — 能源与收成效率主张（默认：“Sunlit Hybrid Glasshouses · 95% Less Water · Zero Pesticides”）。首屏技术标语
- [HERO_METRIC] — 核心单位经济效益证明（默认：“32% Module EBITDA · 2.8-Year CapEx Payback”）。首屏财务证明
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/vertical-hydroponic-greenhouse-farm-deck（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/vertical-hydroponic-greenhouse-farm-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
