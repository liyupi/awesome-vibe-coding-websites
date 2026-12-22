---
name: "食谱博客网站"
name_en: "Recipe Blog Website"
colors:
  cream: "#FBF6EC"
  panel: "#FFFFFF"
  line: "#E7DECB"
  ink: "#26221A"
  soft_ink: "#6E6656"
  tomato: "#C8442E"
  tomato_deep: "#A63623"
  tomato_mist: "#F9E8E1"
  sage: "#7C8A5A"
  slate_ink: "#231109"
  good: "#4C8A54"
typography:
  display_h1_recipe_titles_the_wordmark_italic_story_lines_fraunces_warm_kitchen_serif: { family: "Fraunces", weights: [400, 600] }
  text_and_ui_body_steps_forms_timers_tabular_numerals_for_quantities_and_countdowns: { family: "Inter", weights: [400, 500, 600] }
spacing: "8px 基础网格。主容器最大宽度 1200px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px；阅读栏最大宽度 760px。区块上下内边距桌面端 88px、1024px 以下 64px、640px 以下 48px。字号体系：H1 clamp(34px, 4.8vw, 58px) Fraunces 600、行高 1.06；食谱页标题 clamp(28px, 3.8vw, 44px) Fraunces 600；卡片标题 Fraunces 600 20px；导语 Inter 400 17px / 1.65（90% 不透明度）；正文 15.5px / 1.7；故事段落 Fraunces italic 18px / 1.7；眉标 12px 600 全大写、字距 0.14em、柔墨灰褐；元信息与图注 13px 柔墨灰褐；食材用量 Inter 600 15px 等宽数字。按钮：高 46px，Inter 600 14px，主按钮番茄红填充配白字，幽灵按钮面板纯白底配 1px 纸线米黄边框。输入框：高 46px，面板纯白底、1px 纸线米黄边框，聚焦时番茄红边框配 2px 偏移环。全局焦点环：2px 番茄红轮廓、3px 偏移。"
radius: "卡片与面板 12px；按钮、输入框与芯片 10px；胶囊与计时器芯片 999px。"
---

# 食谱博客网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **奶油暖白** `#FBF6EC` — 全站主背景色，如温暖的厨房自然光。
- **面板纯白** `#FFFFFF` — 食谱卡片、食材面板与份量换算器。
- **纸线米黄** `#E7DECB` — 1px 细分隔线：卡片边框、分隔线与已勾选行。
- **炭墨深棕** `#26221A` — 标题、正文与图标主色。
- **柔墨灰褐** `#6E6656` — 简介、元信息、图注与眉标。
- **番茄红** `#C8442E` — 唯一主强调色：主按钮、激活芯片、勾选对号、运行中计时器、焦点环与链接。
- **深番茄红** `#A63623` — 主按钮悬停态与按压态。
- **番茄浅雾** `#F9E8E1` — 选中芯片底色、饮食标签与计时完成浅底。
- **鼠尾草绿** `#7C8A5A` — 素食饮食标签绿、难度圆点实心填充态。
- **岩墨深褐** `#231109` — 番茄底色上的深色文字。
- **鲜叶绿** `#4C8A54` — 计时完成、订阅成功与勾选状态。

## 字体排版
- **展示字体：H1、食谱标题、品牌字标、斜体故事段落——温暖厨房衬线体 Fraunces** — Fraunces（OFL），字重 400/600。请自托管字体文件。
- **正文与界面：正文、步骤、表单、计时器；份量与倒计时采用等宽数字** — Inter（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：8px 基础网格。主容器最大宽度 1200px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px；阅读栏最大宽度 760px。区块上下内边距桌面端 88px、1024px 以下 64px、640px 以下 48px。字号体系：H1 clamp(34px, 4.8vw, 58px) Fraunces 600、行高 1.06；食谱页标题 clamp(28px, 3.8vw, 44px) Fraunces 600；卡片标题 Fraunces 600 20px；导语 Inter 400 17px / 1.65（90% 不透明度）；正文 15.5px / 1.7；故事段落 Fraunces italic 18px / 1.7；眉标 12px 600 全大写、字距 0.14em、柔墨灰褐；元信息与图注 13px 柔墨灰褐；食材用量 Inter 600 15px 等宽数字。按钮：高 46px，Inter 600 14px，主按钮番茄红填充配白字，幽灵按钮面板纯白底配 1px 纸线米黄边框。输入框：高 46px，面板纯白底、1px 纸线米黄边框，聚焦时番茄红边框配 2px 偏移环。全局焦点环：2px 番茄红轮廓、3px 偏移。
- 圆角：卡片与面板 12px；按钮、输入框与芯片 10px；胶囊与计时器芯片 999px。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1)，如厨房般从容轻捷。
- 区块显隐：卡片与区块进入视口时上移 10px、500ms 显现（Motion whileInView，仅一次）；网格卡片按 50ms 逐张交错。
- LeadCard：主推食谱大图首次加载时从 scale 1.02 在 1200ms 内轻缓落位。
- 筛选：芯片以 140ms 柔和填充番茄浅雾；被筛出的卡片在 180ms 内变淡 20% 并下沉 2px；计数行交叉淡变。
- ServingsScaler：用量数值变化 120ms 交叉淡变；向上取整的食材用量单次轻弹（140ms）。
- CheckRow：勾选对号以 SVG 描边 160ms 绘出，食材文字加上柔和删除线；取消勾选则反向还原。
- StepTimer：倒计时数字无跳动直接切换（等宽数字保持宽度稳定）；归零「时间到」翻转至番茄浅雾底并伴随单次光环脉冲（减弱动态模式下跳过）。
- 订阅栏：240ms 交叉淡变为鲜叶绿成功提示行。
- 链接：.link-draw 在悬停与 focus-visible 时用 240ms 展开 1px currentColor 下划线。
- prefers-reduced-motion: reduce — 关闭显隐、缩放落位、轻弹与光环脉冲；计时器继续读秒（属实用信息）；保留色彩与边框悬停状态。在 index.css 中结合 CSS @media 与 Motion 的 useReducedMotion 实现。

## 视觉与图像风格
六张风格统一的厨房编辑实拍摄影图：自然日光、亚麻桌布与手作陶盘、烹好的家常成品菜——番茄黄油意面、烤柠檬整鸡、法罗麦青蔬沙拉、一锅青菜煎蛋，以及李子蛋糕切片。除作者肖像外绝不出现人物，无可读文字、无 Logo、无品牌包装。作者肖像为 AI 生成的虚构人物（三十多岁女性在厨房台面自然忙碌的实拍感，不神似任何真实个人）。照片统一 object-fit cover、12px 圆角，卡片加 1px 纸线米黄边框。图标仅用 lucide-react（描边宽度 1.75），favicon 为纯代码 SVG。

## 品牌语气
餐桌般的温暖平实：每道菜附一段小故事、精确到克的配方、绝不啰嗦，再顺手抖一个关于洗碗的小包袱。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/recipe-blog-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
