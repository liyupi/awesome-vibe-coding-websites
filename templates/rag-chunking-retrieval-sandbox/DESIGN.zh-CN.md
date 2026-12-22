---
name: "RAG 分块与检索沙盒"
name_en: "RAG Chunking & Retrieval Sandbox"
colors:
  clean_lab_alabaster: "#F8FAFC"
  pure_console_white: "#FFFFFF"
  deep_slate_ink: "#0F172A"
  chunk_highlight_cobalt: "#2563EB"
  overlap_amber: "#D97706"
  top_k_match_emerald: "#059669"
typography:
  crisp_swiss_workbench_headings_prose_chunks_labels: { family: "Inter", weights: [400, 500, 600, 700] }
  token_counts_cosine_scores_0_874_chunk_ids_c04_json_config: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "利落 12 栏瑞士风工作台，在 1440x900 桌面端完整容纳分块控制栏 + 行内高亮文档 + 实时 Top-K 检索与 2D 散点图；在 390x844 移动端以清晰标签页切换。"
radius: "精密 6px 卡片与 4px 行内分块徽章。"
---

# RAG 分块与检索沙盒 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **洁净实验雪白** `#F8FAFC` — 主日间瑞士工作台背景
- **纯净控制台白** `#FFFFFF` — 文档分块检视器、查询测试器与散点图卡片
- **深板岩墨色** `#0F172A` — 主标题、等宽指标数值与锐利瑞士风边框
- **分块高亮钴蓝** `#2563EB` — 当前分块高亮、选中策略胶囊与查询向量点
- **重叠警示琥珀** `#D97706` — 行内重叠 Token 色带着色与断句警告
- **Top-K 命中翡翠绿** `#059669` — 通过相似度阈值的 Top-K 召回分块

## 字体排版
- **利落瑞士风工作台标题、文档正文分块与界面标签** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **Token 数量、余弦分值 `0.874`、分块编号 `#C04`、JSON 配置** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：利落 12 栏瑞士风工作台，在 1440x900 桌面端完整容纳分块控制栏 + 行内高亮文档 + 实时 Top-K 检索与 2D 散点图；在 390x844 移动端以清晰标签页切换。
- 圆角：精密 6px 卡片与 4px 行内分块徽章。

## 动效语言
- 当分块大小（40–240 词）、重叠比例（0–35%）或切分模式调整时，行内分色带瞬时重算高亮
- 2D 语义聚类投影 SVG 上的平滑响应式邻近连线，将查询星标与 Top-K 召回分块动态相连

## 视觉与图像风格
纯瑞士技术矢量图形：交互式 2D 语义聚类散点 SVG、Token 分布直方图 SVG 与行内分色分块检视器。

## 品牌语气
日间瑞士 AI 工程澄明感——洁净雪花石膏画布、精准分色行内 Token 色带、透明可验证的相似度打分，杜绝浮夸暗黑 AI 噱头。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/rag-chunking-retrieval-sandbox · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
