> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 产品设计案例复盘演讲稿

严格按照下方规范构建本网站。将其中的 [VARIABLES] 替换为你自己的内容值，其余布局、色彩、字体与交互细节保持不变。

## 简介
为 [BRAND] 构建一套 12 页 16:9 交互式资深产品设计师作品集复盘与 UX 案例分析主题演讲稿，由 [DESIGNER_NAME]（[DESIGNER_ROLE]）主讲。全套演示以博物馆级瑞士平面编辑美学为基底，采用冷白雪花石膏底色、纯粹曜石黑网格线与鲜明钴蓝系统强调色，内置完整键盘与手势翻页控制、缩略图总览网格（G）、带实时演讲计时器的演讲者备注抽屉（N）、全屏切换（F）、一键打印导出 PDF 样式表，以及四页真正可现场演示的交互评审幻灯片：改版前后流程对比切换、实时可用性漏斗提升图表、设计令牌样本板与可操作微交互沙盒。

- 目标受众：在终面作品集评审、设计走查会与高管汇报中展示完整 UX 案例的资深、专家与首席产品设计师。
- 核心目标：以清晰克制的瑞士视觉层级与幻灯片内真实可交互原型，端到端呈现严谨的产品设计推演，无需切出演示即可证明系统化设计功力。
- 语气风格：编辑化、理性分析、严谨克制且坦诚务实：兼具美术馆展签般的清爽质感、扎实可用性数据与资深级产品取舍思考。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保静态文件在相对路径下顺畅加载且不生成 Source Map。
  - 在 src/main.tsx 中直接导入自托管字体 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 在 tailwind.config.js 中配置 fontFamily 字体令牌：display ('Space Grotesk')、sans ('Inter')、mono ('JetBrains Mono')，并映射雪花石膏白、曜石黑与鲜明钴蓝配色令牌。
  - 将全部 12 页幻灯片的标题、核心指标、改版前后线框状态、分群漏斗数据、设计令牌规格、微交互预设及演讲者备注集中保存在 src/content.ts 中。
  - 在 src/index.css 中编写专用 @media print 打印样式表，自动隐藏全部交互控栏与抽屉，将 12 页幻灯片按一页一版 16:9 横向完整输出（@page { size: 16in 9in; margin: 0; }，break-after: page）。
  - 在 1440x900 桌面端严格保持利落的 16:9 画幅框选，同时在 390x844 移动端优雅适配为纵向无溢出响应式卡片，支持触摸左右滑动且零横向溢出。

## 变量
- [BRAND] — 案例复盘产品名称（默认值：「色度工坊」）。本次 UX 改版案例所聚焦的虚构协作软件产品。
- [DESIGNER_NAME] — 演讲设计师姓名（默认值：「高桥克莱尔」）。主讲本次作品集评审的虚构资深产品设计师。
- [DESIGNER_ROLE] — 设计师职级头衔（默认值：「主任产品设计师」）。展示在封面展板、顶部导航轨与收尾页的职务头衔。
- [CASE_HEADLINE] — 封面案例核心主标题（默认值：「将印前校样工作流从 11 步重构为 3 步」）。概括本次改版范围的行动导向瑞士风主标题。
- [OUTCOME_METRIC] — 标志性业务结果指标（默认值：「+41% 校样签批提速」）。在封面第 01 页与核心指标第 02 页重点凸显的成果数字。
- [CREDIT] — 在收尾页保留一行克制的「Template by VibeFather」链接，指向 https://vibefather.ai/t/product-design-case-study-keynote-deck（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同字数篇幅、克制语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续无需改动组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/product-design-case-study-keynote-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
