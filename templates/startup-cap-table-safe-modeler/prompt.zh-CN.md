> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 创业公司股权表与 SAFE 建模器

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余所有内容保持不变。

## 简介
一个明快日光瑞士 SaaS 风格的股权表与 SAFE 稀释建模工作台（[BRAND]，默认示例「[COMPANY_SAMPLE]」、「[ROUND_NAME]」、「[POOL_RULE]」）。支持创始人添加/编辑联合创始人、叠加多笔带估值上限/折扣的投后 SAFE 协议、切换融资前与融资后期权池扩容模式、查看精确的 A 轮每股价格与稀释比例，并测试从 $15M 到 $500M 的退出收益分配。

- 目标受众：正在谈判种子轮 SAFE 或 A 轮投资条款清单的创业公司创始人、天使投资联合体、种子轮 VC 分析师及创业公司 CFO。
- 核心目标：以透明的股数级精确计算、利落的瑞士数据可视化与即时情景快照，厘清隐藏的投后 SAFE 叠加稀释与期权池调整机制。
- 视觉调性：机构级瑞士日光清晰感——纯净白色表面、等宽数字对齐精度、零暗黑模式噱头、零营销浮夸。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中始终设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 的脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中导入 `@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在独立的纯计算模块（`src/lib/capTableMath.ts`）中实现真实的股数级数学模型：投后 SAFE 持股比例 = safeAmount / effectiveCap（取估值上限与 A 轮折后价中的较小值），通过代数求解期权池扩容规模使最终未分配期权池精确等于目标 A 轮后比例，并在退出瀑布图（Exit Waterfall）中实现 1x 非参与式优先清算权与按比例转股的对比计算。
  - 将自定义情景持久化至 `localStorage`，并提供真实的一键 CSV 股权表下载（`Blob`）以及复制 Markdown 摘要功能。

## 变量
- [BRAND] — 股权建模应用名称（默认：「股脉账本」）。虚构的瑞士金融科技控制台品牌
- [BRAND_SLUG] — 小写域名标识（默认：「capledger」）。用于导出的 CSV 文件名前缀
- [COMPANY_SAMPLE] — 预加载创业公司示例名称（默认：「曦光机器人有限公司」）。默认可编辑创业公司名称
- [ROUND_NAME] — 预加载定价融资轮标签（默认：「A 轮 · 融 $10.0M（投前 $40.0M）」）。当前活跃融资轮副标题
- [POOL_RULE] — 默认期权池规则徽标（默认：「投后 10% 期权池补足」）。期权池调整模式指示器
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/startup-cap-table-safe-modeler（默认：是；删除此行可移除）

以下「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与配图描述——保持相同的篇幅、调性与结构；布局、配色、字体与动效严格按说明保持不变。
请将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/startup-cap-table-safe-modeler?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
