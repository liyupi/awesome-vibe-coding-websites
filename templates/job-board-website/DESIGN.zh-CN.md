---
name: "招聘网站"
name_en: "Job Board Website"
colors:
  warm_white: "#FBFAF6"
  panel: "#FFFFFF"
  line: "#E6E2D8"
  ink: "#20211C"
  soft_ink: "#63645C"
  fern: "#3E7A52"
  fern_deep: "#2F5F3F"
  fern_mist: "#E8F0E9"
  ochre: "#C08A1E"
  clay: "#C0603A"
  slate_ink: "#12271B"
  good: "#3E7A52"
typography:
  display_h1_h2_job_titles_wordmark_fraunces_ink_serif_with_presence: { family: "Fraunces", weights: [400, 600] }
  text_and_ui_body_filters_cards_forms_tabular_numerals_for_salaries: { family: "Inter", weights: [400, 500, 600] }
spacing: "8px 基准单位。容器最大宽度 1200px，居中对齐，左右内边距桌面端 48px、平板 32px、640px 以下 20px；阅读栏最大宽度 760px。区块垂直内边距桌面端 88px、1024px 以下 64px、640px 以下 48px。字阶：H1 clamp(34px, 4.6vw, 54px) Fraunces 600，行高 1.08；H2 28px Fraunces 600；职位标题 19px Fraunces 600；导语 17px Inter 400 / 1.65（90% 不透明度）；正文 15.5px / 1.7；眉标 12px 600 大写 字距 0.14em 柔墨；图注与发布时间 13px 柔墨；薪资区间 15px Inter 600 等宽数字。按钮：高 46px，Inter 600 14px；主按钮蕨绿填充配白字，次按钮卡片白底配 1px 细线边框。输入框/下拉框：高 46px，卡片白底、1px 细线边框，聚焦时蕨绿边框加 2px 偏移外环。全局焦点环：2px 蕨绿外轮廓，偏移 3px。"
radius: "卡片、面板、输入框与按钮为 10px；标签芯片与收藏计数为 999px。"
---

# 招聘网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖白** `#FBFAF6` — 全站页面主背景。
- **卡片白** `#FFFFFF` — 卡片、表单与投递面板底色。
- **细线** `#E6E2D8` — 1px 细分割线：横线、边框、分隔符与列表行界。
- **墨黑** `#20211C` — 标题、正文与图标主色。
- **柔墨** `#63645C` — 摘要、图注、发布时间标签与眉标。
- **蕨绿** `#3E7A52` — 唯一强调色：链接、主按钮、薪资区间、收藏态、焦点环与激活筛选项。
- **深蕨绿** `#2F5F3F` — 主按钮悬停与按压态。
- **蕨雾** `#E8F0E9` — 标签芯片、远程标记、首字母方块底色与行悬停背景。
- **赭黄** `#C08A1E` — 「你发布的」/「未发布」徽标及用户发布标记。
- **陶土** `#C0603A` — 表单校验报错与警示提示（默认不出现）。
- **板岩墨** `#12271B` — 蕨绿浅底上的深色文字。
- **成功绿** `#3E7A52` — 表单提交成功与收藏确认提示。

## 字体排版
- **展示标题：H1、H2、职位标题与字标——有分量的墨印衬线体 Fraunces** — Fraunces（OFL），字重 400/600。请自托管字体文件。
- **正文与界面：正文、筛选器、卡片与表单；薪资数字启用等宽数字** — Inter（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。容器最大宽度 1200px，居中对齐，左右内边距桌面端 48px、平板 32px、640px 以下 20px；阅读栏最大宽度 760px。区块垂直内边距桌面端 88px、1024px 以下 64px、640px 以下 48px。字阶：H1 clamp(34px, 4.6vw, 54px) Fraunces 600，行高 1.08；H2 28px Fraunces 600；职位标题 19px Fraunces 600；导语 17px Inter 400 / 1.65（90% 不透明度）；正文 15.5px / 1.7；眉标 12px 600 大写 字距 0.14em 柔墨；图注与发布时间 13px 柔墨；薪资区间 15px Inter 600 等宽数字。按钮：高 46px，Inter 600 14px；主按钮蕨绿填充配白字，次按钮卡片白底配 1px 细线边框。输入框/下拉框：高 46px，卡片白底、1px 细线边框，聚焦时蕨绿边框加 2px 偏移外环。全局焦点环：2px 蕨绿外轮廓，偏移 3px。
- 圆角：卡片、面板、输入框与按钮为 10px；标签芯片与收藏计数为 999px。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1)。大报节奏：安静克制，绝不弹跳。
- 显现动画：区块与卡片进入视口时上移 10px 历时 500ms（Motion whileInView，once），同级错峰 50ms——职位列表按行依次浮现，不做杂乱洗牌动画。
- 筛选过渡：被筛除的卡片先淡化 20% 并下沉 2px（180ms），同时计数行交叉淡入淡出——保持行序稳定；被移除的卡片在淡出后再折叠高度（总时长 240ms）。
- SaveButton：点击填充图标伴随 140ms 缩放弹出；SavedChip 数量切换时以 160ms 滑动更新。
- 职位详情页：右侧投递面板加载时轻落 8px；投递按钮保持坦诚（「邮件投递 —— 打开本地邮件客户端」，由公司 slug 拼接 mailto: 链接）。
- 发布职位表单：PreviewCard 随每次输入批量微淡 120ms 实时刷新；校验错误 160ms 淡入；成功提示上浮 8px。
- 链接：.link-draw 在悬停与 focus-visible 时历时 240ms 展开 1px currentColor 下划线。
- prefers-reduced-motion: reduce —— 关闭显现、淡化（筛除卡片立即隐藏）与缩放弹出；全部交互静止稳定运行。在 index.css 中用 CSS @media 并在组件中使用 Motion 的 useReducedMotion。

## 视觉与图像风格
仅用一张定调摄影图 hero-office.webp，展现开放式工作室办公场景（背影或柔和侧影的工位人物，面部不可辨识），叠加墨黑渐变作为首屏背景。其余全部用代码绘制：公司首字母方块 MonogramTile、标签芯片与细线。图标仅用 lucide-react，描边宽度 1.75。网站图标由代码 SVG 绘制。

## 品牌语气
大报分类广告般的平实干练：句子简短、薪资区间透明实在，绝不出现「全能大神」「狼性忍者」之类的浮夸词。空状态里藏一句冷幽默。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/job-board-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
