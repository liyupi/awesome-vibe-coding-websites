> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 交互式 16:9 AI 产品路线图演示文稿

请严格按照以下规范构建该网站。仅将 `[VARIABLES]` 替换为你自己的内容，其余布局、色彩、字体与交互保持不变。

## 简介
面向 [BRAND] 打造的 12 页 16:9 交互式 AI 产品战略与跨季度路线图高管演示文稿，围绕 [HORIZON_SPAN] 完整呈现 [DECK_TITLE]。内置完备的演讲控制套件（方向键、Space、Home、End 翻页、触控滑动、G 键缩略图总览网格、N 键演讲者备注与实时计时器、F 键全屏切换及每页一帧 16:9 的 `@media print` 无装饰 PDF 导出），并深度集成可筛选依赖路径的里程碑路线图、实时研发资源与产出影响模拟器、可点击技术架构栈以及可切换客群的客户采用漏斗。

- 目标受众：审阅多季度 AI 产品战略的董事会成员、高管团队、企业级共创标杆客户以及产研核心负责人。
- 核心目标：以克制的瑞士国际网格密度清晰传递 12 页高管战略叙事，同时让演讲者在现场演示中实时交互排查里程碑依赖、推演资源取舍方案并拆解分群转化率。
- 语气与气质：严谨、建筑感、高管视角且以证据为锚——纯粹瑞士精密排版质感，拒绝冗长文字墙与空洞创业热词。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保所有打包资源通过相对路径加载且零 source map。
  - 在 `src/main.tsx` 中直接引入自托管字重：`@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `tailwind.config.js` 中配置 `fontFamily` 令牌：`display`（'Space Grotesk', system-ui, sans-serif）、`sans`（'Inter', system-ui, sans-serif）与 `mono`（'JetBrains Mono', monospace）。
  - 将全部 12 页幻灯片结构化内容、路线图里程碑与依赖连边、模拟器测算公式、客户采用漏斗分群数据、架构分层指标、风险台账与演讲者备注脚本集中存放在 `src/content.ts`。
  - 在 `src/index.css` 中编写专属 `@media print` 样式表，打印时自动隐藏全部交互顶底栏与抽屉，并将 12 页幻灯片按标准 16:9 横版一页一帧（`break-after: page`）输出，确保浏览器「打印 → 另存为 PDF」成片锐利无瑕疵。

## 变量
- [BRAND] — 公司名称（默认：「奥岚系统」）。虚构的 AI 平台或企业智能系统品牌名
- [DECK_TITLE] — 演示文稿主标题（默认：「自主企业级 AI 产品战略」）。封面大标题与顶部栏主标题
- [PRESENTER] — 演讲者姓名与头衔（默认：「林晚晴，产品副总裁」）。虚构的高管演讲者署名
- [HORIZON_SPAN] — 规划周期标签（默认：「第 1 季度 – 第 4 季度 · 地平线 1–3」）。不含公历年份的相对季度与战略地平线跨度
- [NORTH_STAR_METRIC] — 北极星目标指标（默认：「$42M 净新增 ARR 目标」）。贯穿全套演示文稿的核心战略结果指标
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/interactive-16x9-ai-product-roadmap-deck（默认：保留；删除本行即可移除）

「页面与区块」中的示例文案按默认值编写。若你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与画面内容；布局、配色、字体与动效保持原规范。
将全部文案、图片路径与链接集中保存在单一内容文件（例如 `src/content.ts`）并按区块键名组织，以便后续替换内容时无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/interactive-16x9-ai-product-roadmap-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
