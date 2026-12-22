> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# B2B 批发产品目录网站

严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余设计、布局与规范保持不变。

## 简介
为位于 [STUDIO_REGION] 的虚构手工炻瓷与餐饮器皿工坊 [BRAND] 打造的雅致 B2B 批发贸易目录与订货平台。首屏呈现一幅沐浴日光的窑坊影棚全幅摄影——叠放的星点粗陶餐盘与青瓷碗映衬其间，搭配 Fraunces 展示字体以及交互式「贸易账户状态栏」，餐饮采购方可在「访客目录视图」与一键「以贸易伙伴身份登录（港湾小馆集团 · 已解锁 Net-30 账期）」之间自由切换（持久化至 localStorage，登录后即刻解锁 15% 贸易协议价、Net-30 月结开票与优先排窑配额）。页面顺畅流转于：可筛选的「批发系列目录」（餐盘、汤碗与器皿、咖啡与茶具、佐餐水壶；6 款 SKU 与定制影棚摄影 1:1 映射），配备交互式釉色样片选择器（原矿星点砂、草木灰青瓷、窑变玄武黑、氧化铁锈红）与实时 3 档阶梯整箱批发价（1–4 箱 / 5–14 箱 / 15 箱以上自动重算单件与整箱价）；标志性的「SKU 极速矩阵下单表」（按 SKU 编号如 KK-101 检索过滤，在表格行内直接输入箱数并实时校验起订量 MOQ，一键「将全部已填箱数加入询价篮」）；滑入式「批发询价篮抽屉」，汇总总件数、估算托盘毛重、Net-30 资格并支持采购单 PO 提交确认；另设专用的「打印 / 保存产品清单 PDF」视图，通过 @media print 呈现整洁打印版式。

- 目标受众：酒店餐饮器皿供应商、独立陶瓷工坊、餐厅采购总监与精品 B2B 批发品牌。
- 核心目标：将偏重工具属性的 B2B 批发目录重塑为沉静的杂志级贸易展厅，兼具真实的整箱阶梯算价、SKU 极速下单与可打印产品清单。
- 语气风格：质朴陶土本真、沉稳的日系—北欧建筑秩序感、清晰利落的批发规格表达。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (400, 600, italic)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部文案、变量默认值、6 款手工炻瓷 SKU（含精确尺寸、每箱件数、起订量 MOQ、3 档阶梯价格与釉色选项）、窑烧工艺参数及餐饮买手示例档案统一存放在 src/content.ts 中。
  - 将全部 6 张生成的陶瓷影棚摄影图下载至 public/images/，并通过 ./images/<file> 引用。
  - 添加专用 @media print 样式表，确保点击「打印产品清单」时自动隐藏导航外壳，输出整洁的多行批发规格清单。

## 变量
- [BRAND] — 陶瓷供应商名称（默认：「釜与窑」）。虚构的手工陶瓷工坊名称
- [STUDIO_REGION] — 工坊所在地（默认：「京都与波特兰」）。虚构的工坊城市
- [HERO_HEADLINE] — 首屏编辑标题（默认：「高温炻瓷，致敬克制而考究的餐桌。」）。7-12 字编辑感贸易标题
- [LEAD_TIME] — 标准烧制交付周期（默认：「3–4 周出窑发运」）。批发订单履约周期
- [TRADE_EMAIL] — 贸易服务台邮箱（默认：「trade@kamakiln.example」）。虚构的批发账户邮箱
- [CREDIT] — 在页脚保留一处小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/b2b-wholesale-catalog-website（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于默认值编写。若你使用了不同的变量值，请同步重写所有标题、段落、标签与配图描述，并保持同等篇幅、语气与结构；布局、配色、字体与动效须严格遵循下文规范。
将全部文案、图片路径和链接统一存放在单个内容文件（例如 `src/content.ts`）并按区块键值组织，以便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/b2b-wholesale-catalog-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
