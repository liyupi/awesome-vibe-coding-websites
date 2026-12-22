> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 家族办公室私人财富演示文稿

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余设计、布局与交互规范保持不变。

## 简介
为 [BRAND]（「[MANDATE_TAG]」，「[AUM_BADGE]」，长期目标「[TARGET_RETURN]」）打造的 10 页 16:9 机构级私人财富与家族办公室投资授权演示文稿。将传承级私人银行排版美学与实时 20 年捐赠基金复利模拟器、交互式多资产相关性热力图及税务阿尔法瀑布图融为一体。

- 目标受众：单一家族办公室与联合家族办公室主理人、私人银行首席投资官（CIO）、基金会受托人及超高净值家族成员。
- 核心目标：凭借严谨克制的版式排版、透明的风险调整后资产配置建模以及跨代财富传承框架，迅速建立受托权威与信任感。
- 语调风格：日内瓦私人银行专著质感——沉着、权威、深度分析，零零售金融科技噱头。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中始终设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 加载相对路径 ./assets/... 脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 在 src/index.css 中编写专用 @media print 样式表，隐藏交互式 HUD、弹窗与演讲者备注，并以标准 16:9 横向比例与 break-after: page 逐页输出全部 10 页幻灯片。

## 变量
- [BRAND] — 私人财富机构名称（默认：「恒麓家办」）。原创家族办公室顾问品牌名
- [BRAND_SLUG] — 小写域名标识（默认：「henglufo」）。用于受托联络邮箱
- [MANDATE_TAG] — 机密顶栏眉标（默认：「受托投资授权 · 私人财富办公室」）。演示文稿顶部眉标
- [AUM_BADGE] — 机构规模标识（默认：「顾问资产 $6.2B · 服务 44 个跨代家族」）。封面公信力背书
- [TARGET_RETURN] — 实际回报授权主标（默认：「CPI + 5.2% 扣除通胀后净复利」）。长期投资目标
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/family-office-private-wealth-deck（默认：保留；删除此行即可移除）

「页面与区块」中的文案均基于上述默认值撰写。如果你的变量值不同，请按同等字数、语调与结构改写所有标题、段落、标签与画面说明；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/family-office-private-wealth-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
