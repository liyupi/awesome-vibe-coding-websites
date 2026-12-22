> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 高山单一麦芽威士忌酒庄演示文稿

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND]（「[ROUND_BADGE]」、「[TERROIR_NOTE]」、「[HERO_METRIC]」）打造的 10 页 16:9 实景摄影高山单一麦芽威士忌酒厂与原桶投资演示文稿。将 4 幅极具氛围感的红铜与橡木桶摄影画片，与交互式「四桶原酒风味雷达 SVG」及实时「天使分享与投资人原桶收益模拟器」有机结合。

- 目标受众：高端烈酒投资人、私享原桶藏家联盟成员、家族办公室及传承级酒店文旅合作伙伴。
- 目标：将独一无二的高海拔风土渊源与手工红铜壶式蒸馏工艺，与透明可核验的橡木桶库存增值、创始藏家预售及高毛利访客中心经济模型深度融合。
- 调性：传承高地专著格调——温润锻打红铜光泽、深沉炭烤橡木底蕴、沉静亚麻留白与严谨原桶资产测算。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中务必设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 以相对路径 ./assets/... 加载脚本与样式（切勿使用绝对路径 /assets/...）。
  - 将全部 4 幅托管实景酒厂摄影图自 https://media.vibefather.ai/assets/7bd4b6af-5f75-4e36-babd-c649cc76b58e/ 下载至 public/images/，并通过相对路径 ./images/... 引用。
  - 在 src/main.tsx 中引入 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 在 src/index.css 中配置专用 @media print 打印样式表，隐藏交互 HUD、弹窗与备注，并以精确 16:9 横版比例配合 break-after: page 逐页打印全部 10 页幻灯片。

## 变量
- [BRAND] — 单一麦芽威士忌酒庄名称（默认值：「冰谷蒸馏厂」）。虚构高山单一麦芽蒸馏厂名称
- [BRAND_SLUG] — 小写域名标识（默认值：「cairnvale」）。用于原桶藏家协会联系邮箱
- [ROUND_BADGE] — 投资备忘录眉标（默认值：「原桶与蒸馏厅专轮 · $16M 股权融资」）。机密演示文稿徽章
- [TERROIR_NOTE] — 海拔与蒸馏风土凭证（默认值：「1,380m 冰川雪融水 · 地板发芽传家大麦」）。首屏工艺标语
- [HERO_METRIC] — 核心原桶资产与毛利佐证（默认值：「10 年期原桶估值 2.9× · 480 桶创始藏桶」）。首屏财务指标
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接指向 https://vibefather.ai/t/alpine-single-malt-whisky-house-deck（默认值：yes；删除此行即可移除）

以下「页面与区块」中的文案基于默认值撰写。若你的变量值不同，请按相同篇幅、语气与结构重写每一处标题、段落、标签和配图描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/alpine-single-malt-whisky-house-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
