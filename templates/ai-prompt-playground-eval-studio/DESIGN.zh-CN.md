---
name: "AI 提示词演练场评估工作室"
name_en: "AI Prompt Playground Eval Studio"
colors:
  obsidian_ide: "#0B0E14"
  panel_carbon: "#131822"
  elevated_surface: "#1B2230"
  electric_violet: "#8B5CF6"
  mint_pass: "#34D399"
  rose_fail: "#F43F5E"
  amber_warn: "#F59E0B"
  hairline_border: "#242D3D"
typography:
  brand_and_view_headings: { family: "Space Grotesk", weights: [600, 700] }
  labels_rubric_descriptions_and_controls: { family: "Inter", weights: [400, 500, 600] }
  prompts_variables_model_outputs_diffs_and_telemetry: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "利落的 IDE 多面板工作台：52px 顶部命令栏配模式标签（「演练场」、「数据集评估」、「版本对比」），在 1440x900 下采用全宽分栏布局（左侧 420px 提示词与变量栏，右侧 3 列模型输出竞技场），在 390px 移动端平滑堆叠且零横向溢出。"
radius: "锐利的开发者 IDE 几何风格：面板与模型输出卡片采用 10px，按钮、变量胶囊与评分细则标签采用 6px。"
---

# AI 提示词演练场评估工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜石 IDE** `#0B0E14` — 主满幅暗色 IDE 画布
- **碳黑面板** `#131822` — 编辑器面板、对比分栏与数据集表格卡片
- **浮起表层** `#1B2230` — 激活标签页、变量胶囊与代码差异块
- **电光紫罗兰** `#8B5CF6` — 运行评估主操作按钮、激活变量高亮与主焦点光环
- **薄荷通过绿** `#34D399` — 评分细则通过、低延迟徽章与差异新增行
- **玫瑰失败红** `#F43F5E` — 评分细则未通过与差异删除行
- **琥珀警告黄** `#F59E0B` — 成本预警与 JSON Schema 边界提示标识
- **发丝分割线** `#242D3D` — 锐利的 1px IDE 面板分隔线

## 字体排版
- **品牌与视图标题** — Space Grotesk（OFL），字重 600/700。请自托管字体文件。
- **标签、评分细则说明与界面控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **提示词、{{variables}}、模型输出、版本差异与遥测数据** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：利落的 IDE 多面板工作台：52px 顶部命令栏配模式标签（「演练场」、「数据集评估」、「版本对比」），在 1440x900 下采用全宽分栏布局（左侧 420px 提示词与变量栏，右侧 3 列模型输出竞技场），在 390px 移动端平滑堆叠且零横向溢出。
- 圆角：锐利的开发者 IDE 几何风格：面板与模型输出卡片采用 10px，按钮、变量胶囊与评分细则标签采用 6px。

## 动效语言
- 点击「运行全部模型」时呈现逼真的逐 Token 流式文本输出（在 prefers-reduced-motion 下回退为瞬时完成）。
- 平滑的标签指示条与得分进度条过渡。

## 视觉与图像风格
纯粹的高匠心开发者 IDE 界面：代码绘制的 SVG 得分迷你柱状图、清晰语法着色的 {{variable}} 胶囊、逐行 Diff 差异块以及表格化延迟/成本徽章。

## 品牌语气
专业严谨、精准克制、低噪音 IDE 工艺感，信息密度高却一览无余。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ai-prompt-playground-eval-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
