> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动数字钱包银行应用

严格按照以下说明构建此网站。用你自己的值替换 [VARIABLES]；其余内容保持不变。

## 简介
为 [ACCOUNT_HOLDER] 构建一款真正的全出血响应式移动优先数字钱包与个人数字银行 PWA，应用名为 [BRAND]（初始示例余额「[PRIMARY_BALANCE]」，旗舰虚拟卡「[CARD_TIER]」）。移动端采用利落的 4 标签底部导航栏（钱包、卡片、转账、洞察）；桌面端则自适应切换为左侧导航栏加均衡财务仪表盘（绝不使用假手机外框）。默认采用深邃黑曜石暗黑主题 (#0A0D12) 并内置可用的浅色模式开关，配备支持鼠标 3D 倾斜交互的虚拟借记卡与一次性虚拟卡（支持查看模拟卡号、一键冻结卡片及实时月度消费限额滑块）、面向定制 SVG 肖像头像虚构联系人的极速转账流程与动效回执、多币种资金口袋（USD/EUR/GBP/JPY）、交互式分类消费 SVG 环形图，以及持久化在 localStorage 中的可搜索交易流水（明确标注「示例演示账户」）。

- 目标受众：正在打造消费金融 PWA 原型的金融科技创始人、数字银行产品团队、独立开发者与移动端前端工程师。
- 目标：提供一套高信任感、具触觉质感的数字钱包与卡片控制 PWA 起点，包含真实可用的客户端金融交互。
- 语气风格：沉着精准的金融科技质感、高管级信息清晰度与实体卡般的精工打磨。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 Vite 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（600, 700, 800）、@fontsource/inter（400, 500, 600）与 @fontsource/jetbrains-mono（400, 500）。
  - 在 src/content.ts 中存放 4 个币种口袋（USD、EUR、GBP、JPY）的初始余额、2 张虚拟卡（主借记卡 + 一次性线上卡）、5 位虚构转账联系人及 10 笔拟真分类示例交易；将转账记录、卡片冻结状态、消费限额与主题模式持久化至 localStorage，并提供低调的「重置演示」控件。

## 变量
- [BRAND] — 数字银行应用名称（默认值：「星曜钱包」）。虚构数字钱包品牌
- [ACCOUNT_HOLDER] — 持卡人姓名（默认值：「林清岚」）。虚构钱包所有者
- [PRIMARY_BALANCE] — 初始美元示例余额（默认值：「$24,680.40」）。首屏主余额格式文本
- [CARD_TIER] — 主虚拟卡等级名称（默认值：「星曜黑曜 · 虚拟卡」）。镌刻在虚拟卡面上的名称
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/mobile-digital-wallet-banking-app 的小号「Template by VibeFather」链接（默认：开启；删除此行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与画面设定——保持相同的长度、语气与结构。布局、配色、字体与动效保持如下规范。
将所有文案、图片路径与链接集中存放在同一个内容文件中（例如 `src/content.ts`），按区块键值组织，以便后续替换内容时无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/mobile-digital-wallet-banking-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
