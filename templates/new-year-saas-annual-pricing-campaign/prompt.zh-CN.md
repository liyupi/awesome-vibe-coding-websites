> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 新年 SaaS 年付定价大促页

请严格按照下方规范构建本网站。用你自己的内容替换 `[VARIABLES]`，其余布局、设计系统与交互全部保持一致。

## 简介
为 `[BRAND]`（`[PRODUCT_CATEGORY]`）构建一座超高转化的新年年付套餐促销活动落地页。页面采用精密黑曜石与香槟电光黄（Champagne Volt）高对比视觉语言，所有品牌信息、套餐定价、席位折扣公式、优惠码、客户证言与常见问题均集中维护在单个 `src/content.ts` 文件中，方便独立开发者与 SaaS 创始人在五分钟内完成换皮上线。页面具备完全基于 `new Date()` 动态计算的滚动新年活动倒计时条（严禁硬编码公历年份或固定月日）、交互式首屏锁价遥测卡片、持久化至 `localStorage` 的团队席位与年付 ROI 节省计算器（精确计算对比月付节省的美元金额、折扣比例、回本周数，并绘制交互式 12 周期 SVG 成本对比曲线）、透明的 Starter / Pro / Team / 终身版四档定价矩阵、交互式功能解锁与工具整合清单、支持筛选与“仅看差异”的规格对比表、创始人切换实证墙、常见问题手风琴、带顶栏静音开关的 Web Audio 细腻机械触感音效，以及可打印的 CFO 报价单预览弹窗。

- 目标受众：在新年锁价窗口期评估年度软件采购升级的工程团队负责人、SaaS 创始人、独立开发者与 FinOps 预算决策者。
- 核心目标：通过透明精准的美元省钱账单、回本周数建模与首日解锁能力清单，推动月付及试用用户果断升级至年付锁价方案或限量创始人终身通行证。
- 品牌语气：锋利、透明、金融仪器级的技术专业感——用具体可验证的数字说话，杜绝浮夸营销空话，保持冷静笃定。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态资源相对路径解析且不输出 source map。
  - 在 `src/main.tsx` 中引入自托管字体包 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `src/index.css` 中定义黑曜石底色、碳岩灰面板、香槟电光黄、香槟金、信号翡翠绿与精密细线 CSS 变量，并配置白底黑字的高清 `@media print` 样式表以便整洁打印 CFO 报价单预览弹窗。
  - 将全部品牌文案、倒计时标签、四档定价方案（Starter、Pro、Team、Lifetime）、计算器公式默认值、优惠码规则、8 项交互式功能解锁清单、对比矩阵分类与数据行、创始人评价与 FAQ 问答集中维护在单个强类型 `src/content.ts` 文件中。
  - 在 `src/lib/sound.ts` 中实现纯 Web Audio API 触感音效合成器（席位滑块刻度轻响、月付/年付切换机械咔哒声、优惠码核销与锁价成功时的清脆电光和弦提示音），严格在首次用户交互后初始化，并在顶栏提供持久化静音开关。
  - 将团队席位数、所选方案、计费周期、ROI 测算假设、已勾选的功能解锁项、生效优惠码与音效开关状态持久化到 `localStorage`。

## 变量
- `[BRAND]` — SaaS 产品品牌名称（默认：「节拍云 CadenceCloud」）。虚构的开发者工作流与发布可观测性 SaaS 平台。
- `[PRODUCT_CATEGORY]` — 产品品类描述（默认：「研发发布与工作流遥测云」）。用于眉标与首屏标签的凝练品类说明。
- `[CAMPAIGN_HEADLINE]` — 首屏促销主标题（默认：「锁定年付专享价，立省 38% 研发云开支」）。不含任何公历年份的新年主视觉标题。
- `[ANNUAL_DISCOUNT_LABEL]` — 年付折扣徽标文案（默认：「年付方案最高立省 38%」）。用于计费开关与顶部活动条的精炼省钱提示。
- `[LIFETIME_PRICE]` — 创始人终身通行证价格（默认：「$499」）。季节限定创始人终身买断版的一次性价格。
- `[CREDIT]` — 在页脚保留一行小号 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/new-year-saas-annual-pricing-campaign（默认开启；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你的变量取值不同，请按相同字数、语气与结构重写全部标题、段落、标签与配图说明；布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接统一维护在一个内容文件（如 `src/content.ts`）中并按区块分键，方便后续无需改动组件即可直接替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/new-year-saas-annual-pricing-campaign?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
