> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 长寿生物科技临床管线演示文稿

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简报
一份 10 页 16:9 瑞士临床编辑风格的 B 轮生物科技路演幻灯片，面向 [BRAND]，推进 [LEAD_ASSET]（'[ROUND_BADGE]'、'[KEY_ENDPOINT]'）。将转化临床读数、分子机制通路和 B 轮资金跑道承销转化为清晰的可交互幻灯片。

- 受众：生物科技风险投资基金、药企商务拓展团队、临床顾问委员会和机构交叉投资者。
- 目标：通过严谨的瑞士排版、可交互的生物标志物数据图表和透明的资本至拐点建模，立即建立科学严谨性和临床试验可信度。
- 基调：转化医学专著——清晰、同行评审级的明晰、权威而克制。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/instrument-serif（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/instrument-serif（400）、@fontsource/inter（400、500、600、700）以及 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏交互式 HUD/模态框/注释，并以精确的 16:9 横向宽高比和 break-after: page 输出全部 10 张幻灯片。

## 变量
- [BRAND] — 生物科技公司名称（默认："Virex Bio"）。虚构的长寿疗法公司
- [BRAND_SLUG] — 小写域名标识（默认："virexbio"）。用于投资者联系邮箱
- [LEAD_ASSET] — 主要候选药物代码（默认："VTX-402 Selective Senolytic"）。虚构的小分子标识符
- [ROUND_BADGE] — 融资轮次眉标（默认："Series B · $72M Clinical Financing"）。机密演示文稿徽标
- [KEY_ENDPOINT] — 头条临床读数（默认："-41% Inflammatory Biomarker · p = 0.0014"）。主视觉转化验证
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接至 https://vibefather.ai/t/longevity-biotech-clinical-pipeline-deck（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/longevity-biotech-clinical-pipeline-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
