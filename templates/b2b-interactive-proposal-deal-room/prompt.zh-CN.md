> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# B2B 交互式提案交易室

请严格按照以下说明构建本网站。请将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [SENDER_BRAND] 打造博物馆级、超高转化率的 B2B 交互式销售提案与客户交易室工作台，专呈「[CLIENT_NAME]」（提案标题「[PROPOSAL_TITLE]」，计价币种 [CURRENCY]）。整体视觉宛如静奢级管理咨询卷宗：温润象牙纸面（`#FAF8F4`）、深林板岩绿（`#142421`）、复古黄铜金（`#A67C52`）与利落细线分隔，并支持在**客户交易室视图**（默认首开视图，让访客第一时间沉浸体验惊艳的交互式买方卷宗！）与**作者编辑模式**（供机构实时定制客户名称、交付范围明细、报价档位、增购模块、ROI 假设参数、行动计划里程碑及品牌强调色！）之间无缝切换。交易室内部涵盖：（1）高管封面与实时报价吸顶侧栏（展示所选方案档位、已选增购项、实时合同总额、预计交付周数、回本周期月数及主按钮「审阅并签署提案」）；（2）交互式范围与报价配置器（3 档可选合作方案 + 6 项可开关增购交付物，支持数量/迭代周期倍率调节，并即时联动付款里程碑拆分，例如 40% 启动款 / 35% 阶段验收 / 25% 上线尾款）；（3）实时高管 ROI 与回本周期模拟器（提供团队规模、每周节省工时、综合时薪成本与采纳率交互滑块，实时绘制 SVG 累计净收益与盈亏平衡月曲线）；（4）双方协同行动计划（带「服务方 / 客户方」责任人徽章的交互式阶段时间轴、可勾选任务状态及实时就绪度进度条）；（5）干系人问答讨论串（支持按提案区块锚定新增客户/服务方批注）；（6）交互式电子签章验收弹窗（支持 HTML5 Canvas 流畅手写签名板或输入式书法体签名、签署人姓名/职务、法律确认勾选，生成确定性 SHA 风格审批证书编号并将提案锁定为利落的「已验收并双签生效」状态！）。预置 4 套完整 B2B 商业合作模板、50 步撤销/重做，以及真正的离线导出能力（`@media print` 整洁高管提案 PDF、JSON 交易室存档/载入，以及 CSV 交付范围与付款计划表）。

- 目标受众：设计与工程咨询机构、B2B SaaS 客户总监、分时高管、管理咨询顾问及高客单价独立专家。
- 核心目标：呈现极具成交力的交互式客户提案体验，让访客一见倾心并立即想用它来拿下企业级大单。
- 语气风格：静奢级编辑卷宗：高管决策清晰度、值得信赖的数值精度、温润纸面工艺质感，杜绝浮夸销售套话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字体 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 规划 14 个以上模块化 TypeScript 文件，分布于 src/engine/（proposalMath.ts 实时计算合同总额、增购项、分阶段付款计划、交付周数以及 18 个月累计 ROI 与盈亏平衡回本月；auditHash.ts 生成确定性验收证书指纹）、src/presets/（deals.ts 内置 4 套丰富的商业合作模板，全程采用「第 1 周–第 12 周」等相对排期标签且零日历年份！）、src/store/（dealStore.ts 支持 50 步撤销/重做与 localStorage 持久化）、src/components/（TopBar.tsx、ClientDealRoom.tsx、ScopeConfigurator.tsx、RoiSimulator.tsx、MutualActionPlan.tsx、AuthorSidebar.tsx、SignatureModal.tsx、CommentsDrawer.tsx）与 src/exporters/（exportProposal.ts）。
  - 打开页面即直接呈现质感出众的高管客户交易室（顶栏配备清爽的「作者编辑」切换胶囊，点击即可从左侧平滑滑出实时提案构建面板，方便用户编辑各区块、增删交付项或在 4 套 B2B 模板间切换！）。
  - 在 SignatureModal.tsx 中实现真正丝滑的指针事件 HTML5 Canvas 手写签名板（带清除与撤销上一笔功能）以及输入式书法体签名模式，并将渲染后的真实签名图像写入已验收提案摘要与可打印 PDF 中。
  - 在 RoiSimulator.tsx 中绘制清晰交互式 18 个月累计价值 vs 投入成本盈亏平衡 SVG 图表，随买方拖动团队规模、节省工时或切换方案档位平滑重绘。
  - 实现真正的离线导出：整洁多章节 `@media print` 高管提案 PDF（自动隐藏交互控件，完整打印封面、已选范围、付款计划、ROI 摘要、行动计划与签署证书！）、CSV 范围排期表，以及 JSON 交易室存档/载入。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 全面验证客户视图、作者编辑、范围开关、ROI 滑块、行动计划勾选、电子签章验收流程及导出功能，确保零控制台报错。

## 变量
- [SENDER_BRAND] — 你的机构或 SaaS 品牌（默认：「隼衡咨询」）。提案发出方机构名称
- [CLIENT_NAME] — 客户企业名称（默认：「经纬物流集团」）。接收提案的企业客户名称
- [PROPOSAL_TITLE] — 合作项目主标题（默认：「企业级 AI 工作流全链路落地计划」）。提案核心标题
- [CURRENCY] — 合同计价币种（默认：「USD」）。范围报价与 ROI 测算所用币种代码
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/b2b-interactive-proposal-deal-room 的小号「Template by VibeFather」链接（默认：是；删除本行即可移除）

「页面与区块」下的文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一条标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将全部文案、图片路径与链接集中存放在同一内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/b2b-interactive-proposal-deal-room?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
