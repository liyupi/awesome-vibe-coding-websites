> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 自由职业计时开票移动应用

严格按照以下说明构建该网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND]（[FREELANCER_NAME]）打造一款迅捷实用的日常移动优先响应式计时与开票 PWA 应用。关键要求：严禁在应用外围绘制任何假手机边框或外壳——浏览器视口本身就是实时运行的应用（<768px 移动端采用利落的 4 标签底部栏，点击热区 >=44px：「计时」「项目」「账单」「报表」；>=768px 桌面端采用 236px 左侧栏 + 宽敞分栏视图）。采用利落的金融科技账本配色：雪花石膏白画布（#F7F7F4）、纯白卡片表面（#FFFFFF）、曜石黑墨色（#12151B）、账本翡翠绿（#059669）、待开票琥珀橙（#D97706）与活跃钴蓝（#2563EB）。加载时即预置丰富逼真的数据（绝不为空白状态）：（1）「计时」标签页：实时跳动的等宽数字秒表（`01:24:18`），配有项目/任务选择器、「开始/暂停」与「记录时段」按钮、快捷手动补录抽屉/表单，以及「今日已记录时段」列表，实时计算并显示可计费金额（`工时 x 时薪`），数据持久化至 localStorage；（2）「项目」标签页：4 个虚构客户合作项目（如「北格云科」「织羽工坊」「海港健康」「动量实验室」），展示时薪、未开票工时与未开票总额，任意存在未开票工时的项目均提供醒目的一键「将未开票工时转为账单」主操作按钮；（3）「账单」标签页：已发送 / 已付款 / 草稿状态的编号账单列表（如 `INV-0104` 等，不出现具体年份，采用「15 日内付款」「4 天前开具」等表述）+ 点击预览高清明细账单页，支持切换「标记为已付款」与「打印 / 导出 PDF 收据」（调用 `window.print()`，配合洁净的 @media print 规则隐藏应用导航，仅打印纯白明细账单）；（4）「报表」标签页：清爽的 SVG 月度可计费营收与工时利用率柱状图、客户营收占比拆分，以及实际有效时薪 KPI 汇总。

- 目标受众：独立自由职业者、独立软件顾问、兼职设计师及精品外包承包商，用于记录工时并向客户开具专业清晰的账单。
- 核心目标：交付一款真正可用、响应迅速、无假边框的计时与计费 PWA，配合 localStorage 持久化，在几秒内完成从实时秒表到一键可打印明细账单的全流程。
- 语气风格：利落、可靠、迅捷、零阻力——专为独立专业人士打造的沉稳财务清晰感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/plus-jakarta-sans（500、600、700）、@fontsource/inter（400、500、600）与 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/index.css 中编写 @media print 规则隐藏导航栏与标签栏，确保点击「打印 / 导出 PDF」时输出锐利整洁的 A4/Letter 客户明细账单。
  - 在 src/content.ts 中集中存放初始客户项目、已记录工时与账单数据；将所有计时记录、项目状态与转换生成的账单可靠地持久化至 localStorage。

## 变量
- [BRAND] — 自由职业计费应用名称（默认：「时账通」）。虚构的自由职业计时与开票应用名称
- [FREELANCER_NAME] — 默认个人工作室名称（默认：「欧文帕克工作室」）。虚构的自由职业者或咨询工作室名称
- [DEFAULT_RATE] — 默认时薪（默认：「¥680/小时」）。默认顾问小时费率
- [STUDIO_EMAIL] — 开票联系邮箱（默认：「billing@owenpark.example」）。账单上显示的虚构开票邮箱
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/freelance-time-invoice-mobile-app（默认：开启；删除本行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与视觉内容。布局、配色、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/freelance-time-invoice-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
