> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# RAG 分块与检索沙盒

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一款日间瑞士风格的 RAG 文档分块与向量检索工程沙盒（[BRAND]，预置语料「[DOC_CORPUS]」，测试查询「[DEFAULT_QUERY]」，「[EMBED_SPEC]」）。支持实时按固定窗口 / 句子边界 / Markdown 标题策略切分可编辑文档，在行内高亮精确的分块区间与重叠片段，在浏览器端对任意查询执行真实的余弦相似度 + 词法混合 Top-K 排序，并在 2D 语义散点 SVG 图上可视化查询与各分块的相似度分布。

- 目标受众：AI 工程师、大语言模型应用开发者、搜索相关性工程师以及调优 RAG 准确率的技术创始人。
- 核心目标：让开发者直观看到朴素的固定窗口分块如何将关键句子拦腰截断，并即时观察句子/Markdown 切分与重叠策略如何提升 Top-K 检索相关性。
- 整体调性：日间瑞士 AI 工程澄明感——洁净雪花石膏画布、精准分色行内 Token 色带、透明可验证的相似度打分，杜绝浮夸暗黑 AI 噱头。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 始终在 `vite.config.ts` 中设置 `base: './'` 和 `build.sourcemap: false`，确保 `dist/index.html` 通过相对路径 `./assets/...` 加载脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 实现真实确定性的客户端分块与向量检索算法（`src/lib/ragEngine.ts`）：包含真实的固定 Token 窗口、句子边界感知及 Markdown 标题递归切分器，精确追踪字符起止范围与重叠索引，同时提供实时 TF-IDF/n-gram 余弦相似度 + BM25 混合评分以及 2D PCA/相似度投影坐标计算。
  - 内置 3 份丰富的可编辑示例语料（`分布式系统架构`、`临床试验方案`、`B2B SaaS 计费政策`）、真实的 JSON 分块流水线配置复制/下载功能，以及基于 `localStorage` 的实验快照保存功能。

## 变量
- [BRAND] — RAG 沙盒应用名称（默认：「切片工坊」）。虚构瑞士风格 AI 工程工具名
- [BRAND_SLUG] — 小写域名标识（默认：「chunklab」）。用于导出的 JSON 流水线文件名
- [DOC_CORPUS] — 预加载示例文档标题（默认：「零停机存储引擎技术规范」）。初始可编辑示例语料
- [DEFAULT_QUERY] — 初始实时测试检索查询（默认：「什么条件会触发预写日志（WAL）压缩？」）。预填查询输入框内容
- [EMBED_SPEC] — 检索评分徽章（默认：「稠密余弦 + BM25 混合检索 · 浏览器端实时评测」）。页眉引擎状态徽章
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/rag-chunking-retrieval-sandbox（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写每一处标题、段落、标签与配图说明——保持相近长度、语气与结构。布局、配色、字体与动效保持原样。
请将所有文案、图片路径和链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便日后直接替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/rag-chunking-retrieval-sandbox?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
