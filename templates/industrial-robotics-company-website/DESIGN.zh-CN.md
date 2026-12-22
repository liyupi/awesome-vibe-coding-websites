---
name: "工业机器人公司网站"
name_en: "Industrial Robotics Company Website"
colors:
  steel: "#ECEEF0"
  panel: "#FFFFFF"
  panel_2: "#F6F7F8"
  line: "#D8DCE0"
  chip: "#F1F3F5"
  ink: "#1D2126"
  slate: "#4E565E"
  faint: "#8A939C"
  orange: "#E8590C"
  orange_deep: "#C44908"
  orange_tint: "#FCE9DF"
typography:
  display_h1_clamp_40px_5vw_64px_line_height_1_05_letter_spacing_0_01em_weight_700_h2_clamp_28px_3_4vw_42px_weight_700_card_and_arm_titles_20_22px_weight_600: { family: "Saira Variable", weights: [600, 700] }
  text_body_16px_1_6_subheads_17px_nav_14px_buttons_15px_weight_600: { family: "Barlow Variable", weights: [400, 500, 600] }
  mono_spec_chips_table_keys_calculator_values_section_labels_11_12px_letter_spacing_0_12em_uppercase_captions: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "8px 基准网格。容器最大宽度 1180px，左右内边距 24px（640px 以下为 20px）。区块上下内边距在桌面端为 104px，移动端为 76px。区块标题下方留白 48px。卡片内边距 24-28px；规格表单元格上下内边距 14px。"
radius: "利落工业倒角：卡片与照片 6px；芯片 3px；按钮与输入框 4px；滑块轨道直角。全站不使用胶囊圆角（pill）。"
---

# 工业机器人公司网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **钢灰底色（steel）** `#ECEEF0` — 页面背景，浅钢灰色
- **纯白面板（panel）** `#FFFFFF` — 卡片、规格表、计算器、表单底色
- **浅灰面板（panel-2）** `#F6F7F8` — 嵌入式区域、芯片、页脚底色
- **细线灰（line）** `#D8DCE0` — 细描边与表格分隔线
- **芯片灰（chip）** `#F1F3F5` — 等宽标签芯片背景
- **深炭黑（ink）** `#1D2126` — 标题、主正文、机械臂线条描边
- **工业岩灰（slate）** `#4E565E` — 正文文案
- **淡钢灰（faint）** `#8A939C` — 图注、等宽标签、脚注
- **安全橙（orange）** `#E8590C` — 工业安全强调色：CTA 按钮、激活标签竖条、关节环、实证数字、滑块填充
- **深安全橙（orange-deep）** `#C44908` — 悬停与按下状态
- **浅橙底色（orange-tint）** `#FCE9DF` — 高亮表格行、指标芯片、聚焦提示底色

## 字体排版
- **展示标题：H1 clamp(40px, 5vw, 64px) 行高 1.05 字距 -0.01em 字重 700；H2 clamp(28px, 3.4vw, 42px) 字重 700；卡片与机械臂标题 20-22px 字重 600** — Saira Variable（OFL），字重 600/700。请自托管字体文件。
- **正文文本：正文 16px/1.6，副标题 17px，导航 14px，按钮 15px 字重 600** — Barlow Variable（OFL），字重 400/500/600。请自托管字体文件。
- **等宽数据：规格芯片、表格键名、计算器数值、区块眉标（11-12px，字距 0.12em，全大写）、图注** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准网格。容器最大宽度 1180px，左右内边距 24px（640px 以下为 20px）。区块上下内边距在桌面端为 104px，移动端为 76px。区块标题下方留白 48px。卡片内边距 24-28px；规格表单元格上下内边距 14px。
- 圆角：利落工业倒角：卡片与照片 6px；芯片 3px；按钮与输入框 4px；滑块轨道直角。全站不使用胶囊圆角（pill）。

## 动效语言
- 机械臂标签页切换：轮廓 SVG 与规格表以 240ms 交叉淡入（opacity 0 -> 1），表格各行以 30ms 间隔交错显现；激活标签的左侧橙色竖条在 200ms 内平滑滑移。
- ROI 计算器：拖动滑块时，输出结果通过 Motion animate 对 motion value 执行 300ms 数值补间并按格式取整显示；滑块轨道从左至滑块头以橙色实时填充。
- 部署横幅：背景照片随该区块滚动产生 0 -> 6% 的纵向视差位移（仅操作 transform）。
- 滚动显现：向上淡入 20px，0.6s，缓动曲线 [0.22, 1, 0.36, 1]，仅触发一次，子项交错 0.06-0.08s。
- prefers-reduced-motion：取消交叉淡入（即时切换）、取消数值补间（即时刷新数字）、取消视差；滑块仍保留直接交互功能。

## 视觉与图像风格
六张生成照片呈现同一座现代化厂区的统一质感——整洁敞亮的现代厂房、天窗洒落的柔和均匀日光、抛光混凝土地面、冷灰与白色工业设备点缀小面积安全橙；画面无人物、无可读文字、无任何品牌标志。照片中的机械臂均为中性无品牌造型。页面内的机械臂参数图则采用原创代码绘制 SVG 侧面轮廓——胶囊式臂杆、球形关节、米白外壳配安全橙关节环，造型专为本模板设计，刻意区别于任何真实机器人品牌。

## 品牌语气
工业化、精准利落。使用简短的陈述句、规范工程单位与等宽字体数据标注。笃定而无空洞口号，每一项量化主张均标注为示例数据。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/industrial-robotics-company-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
