---
name: "学术论文与数学证明交互工坊"
name_en: "Academic Research Paper Studio"
rounded: "full"
colors:
  archival_textbook_paper: "#FCFBF8"
  margin_proof_tint: "#F3F1EA"
  deep_scholarly_ink: "#141414"
  footnote_graphite: "#4E4D49"
  cobalt_theorem_rule: "#1E40AF"
  soft_cobalt_proof_wash: "#EEF2FF"
  archival_hairline_rule: "#D8D4C8"
  ochre_lemma_accent: "#9A5B13"
typography:
  tex_monograph_display_body_serif: { family: "EB Garamond", weights: [400, 500, 600, 700] }
  structured_abstract_margin_prose: { family: "Source Serif 4", weights: [400, 600] }
  running_header_control_labels: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  equations_proofs_bibtex_mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "在 max-w-[1220px] 网格中还原纯正 Tufte 专著比例，约 66% 学术主文轨配 30% 右侧边注轨与 40px 栏距，配 24px–32px 定理盒内边距与从容的 64px–88px 章节间距（390px 移动端 40px）。"
radius: "严格遵循印刷专著克制感：利落 2px 定理/证明盒与图版、4px 弹窗与操作按钮，以及 9999px 极简滑杆圆柄与上标标记。"
---

# 学术论文与数学证明交互工坊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **典藏教科书纸白** `#FCFBF8` — 主暖中性棉纸页面底色，减轻长文深度阅读的视觉疲劳
- **边栏证明柔纸** `#F3F1EA` — 克制微沉的定理/引理环境盒、BibTeX 代码块与图版底面
- **深邃学术墨黑** `#141414` — 主专著标题、正文排版、笛卡尔坐标轴与 Q.E.D. 证毕方块（在 #FCFBF8 与 #F3F1EA 上达 WCAG AAA）
- **脚注石墨灰** `#4E4D49` — 右侧 Tufte 边注文字、图注、作者单位与精炼索引元数据（在 #FCFBF8 上达 WCAG AA+）
- **钴蓝定理竖线** `#1E40AF` — 标志性 3px 定理左边框、活跃曲线描边、上标引用锚点与主行动按钮（配 #FCFBF8 浅字）
- **柔钴证明浅底** `#EEF2FF` — 激活定理高亮底色、SVG 积分/误差阴影区与活跃证明步骤强调底
- **典藏细框线** `#D8D4C8` — 利落 1px 章节分隔线、页眉细线、表格线与笛卡尔网格细线
- **赭石引理点缀** `#9A5B13` — 辅助 SVG 切/法向量构造线、引理左边框与对照曲线强调色

## 字体排版
- **TeX 专著展示与正文衬线体** — EB Garamond（OFL），字重 400/500/600/700。请自托管字体文件。
- **结构化摘要与边注衬线体** — Source Serif 4（OFL），字重 400/600。请自托管字体文件。
- **页眉与控制标签无衬线体** — IBM Plex Sans（OFL），字重 400/500/600。请自托管字体文件。
- **公式、证明与 BibTeX 等宽体** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1220px] 网格中还原纯正 Tufte 专著比例，约 66% 学术主文轨配 30% 右侧边注轨与 40px 栏距，配 24px–32px 定理盒内边距与从容的 64px–88px 章节间距（390px 移动端 40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的数学出版级图版：首屏图 1 密切曲率包络 SVG、3 模式实时交互 SVG 几何证明与函数曲线工作台、边注微缩示意图 SVG 以及 3 幅 Tufte 排版网格图解——零外部图片或外部公式渲染 CDN。

## 形状与圆角
- 圆角规范：严格遵循印刷专著克制感：利落 2px 定理/证明盒与图版、4px 弹窗与操作按钮，以及 9999px 极简滑杆圆柄与上标标记。（规范档位：`full`）

## 动效语言
- 拖动参数滑杆时 SVG 曲线实时零抖动重算，同步刷新切向量几何与 L² 误差残差读数。
- 点击定理证明步骤跳转对应几何图或展开移动端行内边注时，呈现轻柔的 220ms 钴蓝浅底高亮过渡。
- BibTeX 引用弹窗以干脆 180ms 纸感淡现，摒弃浮夸弹簧弹跳。
- 所有区块在首屏绘制即完整可见（严禁依赖 opacity: 0 或 clip-path IntersectionObserver 隐藏陷阱），并优雅尊重 prefers-reduced-motion。

## 品牌语气
明澈、严谨、克制且富有深厚学术气度——立足典藏书籍排版、几何清晰度与可验证证明，严禁出现任何公历年份或带日期的引用标注。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/academic-research-paper-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
