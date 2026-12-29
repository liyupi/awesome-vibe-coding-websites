> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 全球薪酬、承包商结算与 EOR 合规 SaaS 官网

请严格按照以下规范构建该网站。仅将 `[VARIABLES]` 替换为你自己的内容，其余布局、色彩、字体与交互保持不变。

## 简介
面向覆盖 [COUNTRY_COUNT] 个国家与地区的全球承包商付款、统一薪酬管理及名义雇主（EOR）合规平台 [BRAND]，打造一套温润人文且通透高转化的 B2B 金融科技 SaaS 官网。首屏直接内置可交互的多币种批量本地通道发薪模拟器，向下延展覆盖 8 大招聘司法辖区的用工成本与法定税费计算器、本地化劳动合规清单以及按席位透明计价的人力预算估算器。

- 目标受众：跨国招聘全职员工与海外承包商的财务副总裁、财务总监、人力运营负责人及远程优先初创公司创始人。
- 核心目标：通过即开即算的交互工具直观展现本地清算通道到账速度、透明法定雇主税负与扎实属地合规能力，推动高意向企业客户预约实时演示。
- 语气与气质：温润、可信赖、高管视角且数值透明——自信的现代金融科技质感，拒绝冰冷官僚腔与加密货币陈词滥调。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保所有打包资源通过相对路径加载且零 source map。
  - 在 `src/main.tsx` 中直接引入自托管字重：`@fontsource/fraunces`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `tailwind.config.js` 中配置 `fontFamily` 令牌：`display`（'Fraunces', Georgia, serif）、`sans`（'Plus Jakarta Sans', system-ui, sans-serif）与 `mono`（'JetBrains Mono', monospace）。
  - 将全部品牌变量、多币种批量付款收款人数据、中间价汇率换算表、8 国法定雇主税费公式、劳动合规规则集、定价方案、高管证言与常见问答集中存放在 `src/content.ts`。
  - 所有货币金额与百分比读数均启用 `tabular-nums`（JetBrains Mono），确保拖动薪资或人数滑块时数字绝不横向抖动。

## 变量
- [BRAND] — 品牌名称（默认：「无界薪汇」）。虚构的全球薪酬与名义雇主（EOR）SaaS 品牌名
- [TAGLINE] — 首屏副标题（默认：「在 140+ 个国家合规雇佣全职团队并一键向全球承包商发薪——本地清算通道、零实体设立成本。」）。置于主标题下方的高管级价值主张
- [COUNTRY_COUNT] — 覆盖国家数量（默认：「140+」）。主视觉展示的支持国家与地区数量
- [PRIMARY_CTA] — 主行动按钮（默认：「预约全球发薪演示」）。核心 B2B 线索转化按钮
- [SECONDARY_CTA] — 次行动按钮（默认：「测算跨国用工成本」）。平滑滚动至法定用工成本计算器的次要按钮
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/global-payroll-contractor-eor-saas（默认：保留；删除本行即可移除）

「页面与区块」中的示例文案按默认值编写。若你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与画面内容；布局、配色、字体与动效保持原规范。
将全部文案、图片路径与链接集中保存在单一内容文件（例如 `src/content.ts`）并按区块键名组织，以便后续替换内容时无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/global-payroll-contractor-eor-saas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
