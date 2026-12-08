> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# RAG 分块与检索沙盒（RAG Chunking & Retrieval Sandbox）

完全按照下面的描述构建这个网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个日光瑞士风格的 RAG 文档分块与向量检索工程沙盒（[BRAND]，预载语料库 '[DOC_CORPUS]'，查询 '[DEFAULT_QUERY]'，'[EMBED_SPEC]'）。在 Fixed/Sentence/Markdown 策略之间实时切分可编辑文档，内联高亮精确的分块与重叠跨度，针对任意查询对真实的客户端余弦 + 词汇混合 Top-K 匹配进行排序，并在 2D 语义散点 SVG 上可视化查询到分块的相似度。

- 受众：AI 工程师、LLM 应用开发者、搜索相关性工程师，以及调优 RAG 准确率的技术创始人。
- 目标：让开发者直观检查为什么朴素的固定窗口分块会把关键句子切成两半，并立即看到句子/Markdown 切分 + 重叠如何提升 Top-K 检索相关性。
- 语气：日光瑞士 AI 工程的清晰感——清爽的雪花石膏画布、外科手术式颜色编码的内联 token 色带、透明的相似度评分，以及零暗黑 AI 炒作。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 实现真正的确定性客户端分块与向量检索数学（`src/lib/ragEngine.ts`）：真实的固定 Token 窗口（Fixed Token Window）、句子边界感知（Sentence-Boundary Aware）和 Markdown 标题递归（Markdown Heading Recursive）分割器，跟踪精确的字符范围与重叠索引，外加实时 TF-IDF/n-gram 余弦相似度 + BM25 混合评分以及 2D PCA/相似度投影坐标。
  - 包含 3 个丰富的可编辑示例语料库（`Distributed Systems Architecture`、`Clinical Trial Protocol`、`B2B SaaS Billing Policy`）、真实的 JSON 分块流水线配置复制/下载，以及 localStorage 保存的实验快照。

## 变量
- [BRAND] — RAG 沙盒应用名称（默认："ChunkLab"）。虚构的瑞士 AI 工程工具
- [BRAND_SLUG] — 小写域名标识（默认："chunklab"）。用于导出的 JSON 管道文件名
- [DOC_CORPUS] — 预加载的示例文档标题（默认："Zero-Downtime Storage Engine Spec"）。初始可编辑的示例语料
- [DEFAULT_QUERY] — 初始实时测试检索查询（默认："What triggers write-ahead log compaction?"）。预填充的查询输入
- [EMBED_SPEC] — 检索评分徽章（默认："Hybrid Dense Cosine + BM25 · Live Client Eval"）。页眉引擎徽章
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/rag-chunking-retrieval-sandbox（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/rag-chunking-retrieval-sandbox?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
