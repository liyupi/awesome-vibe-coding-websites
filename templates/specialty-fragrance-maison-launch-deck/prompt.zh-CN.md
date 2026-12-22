> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 精品香水品牌发布演示文稿

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余部分保持不变。

## 简介
一套 10 页 16:9 实拍质感高级沙龙香水品牌发布与零售扩张演示文稿，面向 [BRAND]（[ORIGIN_CITY]、[ROUND_LABEL]、「[HERO_METRIC]」）。将 4 幅风格统一的编辑级香氛摄影图版与交互式嗅觉金字塔探索器、实时全渠道毛利模拟器，以及完备的键盘导航与 PDF 打印体验有机结合。

- 目标受众：高端消费风险投资基金、精品百货香氛买手与高端商业地产合作伙伴。
- 核心目标：树立鲜明的高级香氛世家气场，同时以交互方式向买手与投资人直观验证植物萃取工艺底蕴与 80%+ 奢侈品级单客经济模型。
- 语调风格：画廊级沙龙香氛美学——温润石灰岩触感、微光琥珀树脂、沉静权威感，杜绝喧嚣促销话术。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 目录生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 始终输出相对路径 `./assets/...`。
  - 将全部 4 张托管摄影图版从 https://media.vibefather.ai/assets/291b00e6-81d5-4950-beb5-a30ad99e5d8e/ 下载至 `public/images/`，并通过 `./images/...` 相对路径引用。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500）。
  - 在 `src/index.css` 中编写专用的 `@media print` 样式表，隐藏所有交互式控制栏/弹窗/备注，并以精确 16:9 横向画幅逐页输出全部 10 页幻灯片（`break-after: page`）。

## 变量
- [BRAND] — 香氛世家品牌名（默认：「溯光香氛世家」）。虚构的高级沙龙香水品牌名
- [BRAND_SLUG] — 小写域名标识（默认：「maisonsolis」）。用于联络邮箱后缀
- [ORIGIN_CITY] — 调香工坊渊源（默认：「格拉斯与米兰」）。香氛工艺传承副标
- [ROUND_LABEL] — 演示阶段眉标（默认：「A 轮融资 · 植物高级沙龙香氛」）。机密路演标识
- [HERO_METRIC] — 核心单客经济指标（默认：「82% DTC 毛利率 · 2.9x 复购 LTV」）。封面页核心财务锚点
- [CREDIT] — 在页脚保留一处小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/specialty-fragrance-maison-launch-deck（默认：yes；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。如果你的变量值不同，请相应重写每一处标题、段落、标签与图片说明——保持相同的篇幅、语调与结构。布局、配色、字体与动效须严格按规范执行。
请将所有文案、图片路径与链接集中在同一份内容文件中（例如 `src/content.ts`），并按区块作为键值组织，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/specialty-fragrance-maison-launch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
