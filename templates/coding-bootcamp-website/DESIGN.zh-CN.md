---
name: "编程训练营网站"
name_en: "Coding Bootcamp Website"
colors:
  chalk: "#FCFBF7"
  panel: "#FFFFFF"
  cream: "#F4F1E8"
  line: "#E4E0D4"
  ink: "#20221C"
  soft_ink: "#5D6055"
  green: "#2E7D54"
  green_deep: "#236242"
  green_mist: "#E7F1EA"
  clay: "#B4543A"
  slate_ink: "#0F1A14"
  good: "#2E7D54"
typography:
  display_h1_h2_phase_titles_plan_names_zilla_slab_campus_slab_serif: { family: "Zilla Slab", weights: [400, 600] }
  text_and_ui_body_table_forms_tags_inter_tabular_numerals_for_stats_and_seats: { family: "Inter", weights: [400, 500, 600] }
spacing: "8px 基础单位。主容器最大宽 1160px 居中，左右内边距桌面 48px、平板 32px、640px 以下 20px。区块上下内边距桌面 96px、1024px 以下 72px、640px 以下 56px。字号层级：H1 clamp(36px, 5vw, 60px) Zilla 600 行高 1.08；H2 clamp(26px, 3.4vw, 40px) Zilla 600；阶段标题 Zilla 600 22px；正文 15.5px / 1.7；导语 17px / 1.65 Soft Ink；眉标 12px 600 大写字距 0.14em Soft Ink；图注与示例标注 12.5px；统计大数 32px Zilla 600 等宽数字。按钮高 48px、Inter 600 14px，主按钮 Green 配白字、次按钮 Panel 配 1px Line 框。输入框/下拉框高 48px，聚焦 Green 边框加 2px 外偏移环。全站焦点统一 2px Green 轮廓、3px 偏移。"
radius: "卡片、面板、按钮与输入框 10px；表格容器 8px；标签胶囊 999px。"
---

# 编程训练营网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **粉笔白** `#FCFBF7` — 全站页面背景底色。
- **纯白面板** `#FFFFFF` — 卡片、表格与表单面板底面。
- **奶油米** `#F4F1E8` — 交替底色区块（课程大纲、学费方案）与标签填充。
- **细线** `#E4E0D4` — 1px 极细分割线：表格行、卡片边框与时间线轨道。
- **墨灰** `#20221C` — 标题、正文与图标主色。
- **柔墨** `#5D6055` — 导语、图注、眉标与示例标注文字。
- **校园绿** `#2E7D54` — 全站唯一强调色：主按钮、阶段周次、链接、焦点环与选中方案。
- **深校园绿** `#236242` — 主按钮悬停与按下态。
- **薄雾绿** `#E7F1EA` — 标签填充、表格行悬停与选中班型。
- **陶土红** `#B4543A` — 表单校验报错与免责说明星号。
- **深石板绿** `#0F1A14` — 绿色填充表面上的文字。
- **成功绿** `#2E7D54` — 提交成功状态色（简洁别名）。

## 字体排版
- **展示字体：H1、H2、阶段标题、方案名称——校园感粗衬线体 Zilla Slab** — Zilla Slab（OFL），字重 400/600。请自托管字体文件。
- **正文与界面：段落、表格、表单、标签——Inter；统计数据与名额使用等宽数字** — Inter（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：8px 基础单位。主容器最大宽 1160px 居中，左右内边距桌面 48px、平板 32px、640px 以下 20px。区块上下内边距桌面 96px、1024px 以下 72px、640px 以下 56px。字号层级：H1 clamp(36px, 5vw, 60px) Zilla 600 行高 1.08；H2 clamp(26px, 3.4vw, 40px) Zilla 600；阶段标题 Zilla 600 22px；正文 15.5px / 1.7；导语 17px / 1.65 Soft Ink；眉标 12px 600 大写字距 0.14em Soft Ink；图注与示例标注 12.5px；统计大数 32px Zilla 600 等宽数字。按钮高 48px、Inter 600 14px，主按钮 Green 配白字、次按钮 Panel 配 1px Line 框。输入框/下拉框高 48px，聚焦 Green 边框加 2px 外偏移环。全站焦点统一 2px Green 轮廓、3px 偏移。
- 圆角：卡片、面板、按钮与输入框 10px；表格容器 8px；标签胶囊 999px。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1)。稳重校园节奏：每个区块仅一次克制显现，不做多余炫技。
- 显现动画：<Reveal> 包裹的区块在进入 15% 视口时以 600ms 上浮 12px（Motion whileInView，仅触发一次），同级子项错峰 70ms。
- 课程时间线：阶段行依次显现；左侧竖直时间轨由 useScroll 驱动 scaleY 随滚动绘制；知识点标签以 40ms 错峰淡入。
- 班期表格：表格行以 40ms 错峰显现，悬停行高亮为薄雾绿（Green Mist）。
- 毕业去向统计：数字在首次进入视口时做一次 700ms 等宽递增计数。
- 学费方案卡：中间分期卡带 1.5px Green 边框且悬停抬升 4px；选中态仅为视觉呈现，无真实结账。
- 申请表单：字段报错以 160ms 淡入，字数计数器实时跳动，提交成功以 260ms 交叉淡入为成功绿面板。
- 链接：.link-draw 在悬停与 focus-visible 时以 240ms 展开 1px currentColor 下划线。
- prefers-reduced-motion: reduce：关闭显现、轨道绘制与数字计数（直接显示最终数值），全部元素静止且可用；结合 index.css @media 与 Motion useReducedMotion 实现。

## 视觉与图像风格
三张风格一致的 AI 生成虚构讲师肖像：粉笔白工作室墙面自然光、商务休闲、温暖亲切，年龄与族裔多元（30 多岁黑人男性、40 多岁白人女性、约 30 岁东亚女性），不肖似任何真实个人。肖像采用 object-fit cover、10px 圆角、1px Line 框，下方配 Inter 12.5px Soft Ink 占位说明。全站无其他照片，其余均靠字体排印、表格与标签构建。图标仅用 lucide-react（描边 1.75），favicon 为手绘 SVG。

## 品牌语气
质朴的校园教务风：确切的周次、具名的实战项目、坦诚的示例数据标注，外加一个关于自动售货机的小玩笑。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/coding-bootcamp-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
