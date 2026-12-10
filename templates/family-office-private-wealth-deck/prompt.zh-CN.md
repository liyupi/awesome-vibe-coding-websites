> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 家族办公室私人财富演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简报
一份 10 页 16:9 的机构私人财富与家族办公室投资委托演示文稿，面向 [BRAND]（'[MANDATE_TAG]'、'[AUM_BADGE]'，目标 '[TARGET_RETURN]'）。将传世私人银行字体排印与实时 20 年捐赠基金复利模拟器、交互式相关性热力图（Correlation Heatmap）以及税务阿尔法瀑布图（Tax-Alpha Waterfall）相结合。

- 受众：单一家族办公室与多家族办公室的负责人、私人银行首席投资官、基金会受托人以及超高净值家族。
- 目标：通过严谨的字体排印、透明的风险调整后资产配置建模以及持久的多代传承管理，立即确立受托人的权威。
- 基调：日内瓦私人银行专著风格——沉稳、权威、深度分析，零零售金融科技噱头。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏交互式 HUD/模态框/注释，并以精确的 16:9 横向宽高比和 break-after: page 输出全部 10 张幻灯片。

## 变量
- [BRAND] — 私人财富公司名称（默认：“Alder & Crest”）。虚构的家族办公室顾问名称
- [BRAND_SLUG] — 小写域名标识（默认：“aldercrest”）。用于受托人联系邮箱
- [MANDATE_TAG] — 机密页眉眉题（默认：“Fiduciary Mandate · Private Wealth Office”）。顶部甲板眉题
- [AUM_BADGE] — 机构规模指标（默认：“$6.2B Advised · 44 Multi-Gen Families”）。主视觉可信度证明
- [TARGET_RETURN] — 实际回报委托标题（默认：“CPI + 5.2% Net Real Compounding”）。长期目标
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/family-office-private-wealth-deck（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/family-office-private-wealth-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
