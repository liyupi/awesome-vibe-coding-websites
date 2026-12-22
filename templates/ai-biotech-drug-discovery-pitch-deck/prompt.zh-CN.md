> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# AI 生物科技药物发现路演 PPT

请严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的内容，其余全部保持不变。

## 简介
为 [BRAND] 打造的 10 页 16:9 交互式投资者路演 PPT，全面展示其生成式药物研发平台 [ENGINE_NAME]（[HERO_METRIC]）。采用严谨科学、清晰易读的浅色临床科研模式，内置实时分子对接交互实验台、临床阶段门控管线探索以及实时 IND 资本效率模拟器，并配备完整的演示操控体验。

- 目标受众：生命科学风险投资合伙人、跨国药企 BD 高管及计算生物学机构投资者。
- 目标：以可交互的科学实证替代静态要点列表，有力传达突破性的湿实验验证成果、研发管线广度与资本效率优势。
- 语气风格：临床级精密质感——沉静、数据驱动、兼具同行评审般的清晰度与生物青、深靛蓝的权威气场。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，确保 dist/index.html 始终输出相对路径 ./assets/...
  - 在 src/main.tsx 中本地引入 @fontsource/instrument-serif (400)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)
  - 将全部幻灯片文案、候选分子对接指标、5 项管线记录、IND 模型默认值及演讲者备注集中保存在 src/content.ts 中，并关联 [BRAND]、[BRAND_SLUG]、[ENGINE_NAME]、[ROUND_LABEL] 与 [HERO_METRIC]
  - 在 src/index.css 中配置专用 @media print 打印样式表，隐藏界面工具栏、弹窗与演讲者备注，并以精确的 16:9 横向页面比例配合 break-after: page 逐页渲染全部 10 页幻灯片

## 变量
- [BRAND] — 生物科技公司名称（默认值：「旋折生物」）。虚构 AI 药物研发品牌
- [BRAND_SLUG] — 小写域名标识（默认值：「helixfold」）。用于联系邮箱
- [ENGINE_NAME] — 自研 AI 引擎名称（默认值：「FoldCraft-3 协同设计引擎」）。计算药物发现平台名称
- [ROUND_LABEL] — 融资阶段眉标（默认值：「A 轮 · 计算治疗学」）。机密路演徽标
- [HERO_METRIC] — 核心速度实证主张（默认值：「先导发现至 IND 提速 3.9 倍」）。首屏核心证明指标
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/ai-biotech-drug-discovery-pitch-deck 的小型「Template by VibeFather」署名链接（默认值：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。若你使用了自定义变量值，请同步改写所有标题、段落、标签与画面文案——保持相近长度、语气与结构；布局、配色、字体与动效保持原规范不变。
请将全部文案、图片路径与链接集中存放于单一内容文件（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ai-biotech-drug-discovery-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
