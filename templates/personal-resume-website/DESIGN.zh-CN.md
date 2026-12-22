---
name: "个人简历网站"
name_en: "Personal Resume Website"
colors:
  paper: "#FFFFFF"
  mist: "#F4F6F8"
  ink: "#1A1D21"
  slate_ink: "#565D66"
  rule: "#E5E7EB"
  cobalt: "#2B4BD8"
  cobalt_deep: "#2139AE"
  cobalt_mist: "#EDF1FE"
typography:
  display_the_name_h2_section_titles_role_titles_school_names: { family: "Source Serif 4", weights: [600, 700] }
  text_and_ui_summary_bullets_skills_buttons_contact_rows: { family: "Sora", weights: [400, 600] }
  year_spans_section_eyebrows_uppercase_location_lines_page_hints: { family: "Spline Sans Mono", weights: [400, 500] }
spacing: "8px 基准单位。版面最大宽 880px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。整体单栏布局，工作经历区块带左侧时间轴（轴线位于 32px）。区块上下内边距桌面端 72px、1024px 以下 56px——保持简历的紧致密度，而非落地页的松散留白。字号阶梯：姓名 clamp(44px, 7vw, 72px) Source Serif 4 700、行高 1.0；职位行 Sora 600 20px 石板墨灰；H2 区块标题 Source Serif 4 700 22px，上方配等宽眉标；正文 Sora 400 15.5px / 1.7（最大行宽 68ch）；要点 15px / 1.65；起止年份 Spline Sans Mono 500 12.5px 钴蓝；等宽说明 12px 石板墨灰。按钮：高 44px，Sora 600 13.5px；PDF 按钮深墨黑底配纸白字。联系链接：Sora 400 14px 石板墨灰，悬停转钴蓝。全局焦点环：2px 钴蓝轮廓、偏移 3px。"
radius: "卡片、按钮与标签统一 8px。时间轴圆点与熟练度圆点为圆形（999px）。其余元素不设圆角。"
---

# 个人简历网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纸白** `#FFFFFF` — 页面主背景色；打印模式下的唯一背景色。
- **浅雾灰** `#F4F6F8` — 仅限屏幕显示的区块浅底（技能、教育）与标签底色；打印时自动隐藏。
- **深墨黑** `#1A1D21` — 主标题、正文、时间轴竖线与图标色。
- **石板墨灰** `#565D66` — 次级文字、经历要点正文、图注与熟练度说明词。
- **细线灰** `#E5E7EB` — 1px 细线、卡片边框、时间轴刻度与分隔线。
- **钴蓝** `#2B4BD8` — 唯一强调色：链接、PDF 按钮点缀、时间轴圆点、技能熟练度圆点、焦点环与区块眉标。
- **深钴蓝** `#2139AE` — 链接悬停与按钮按压态。
- **浅钴雾** `#EDF1FE` — 屏幕端的技能分组面板底色（仅限屏幕）；熟练度圆点轨道底色。

## 字体排版
- **展示字体：姓名、H2 区块标题、职位名称、学校名称** — Source Serif 4（OFL），字重 600/700。请自托管字体文件。
- **正文与界面：简介、经历要点、技能、按钮、联系方式行** — Sora（OFL），字重 400/600。请自托管字体文件。
- **等宽辅助：起止年份、区块眉标（大写风格）、地点行与页脚提示** — Spline Sans Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。版面最大宽 880px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。整体单栏布局，工作经历区块带左侧时间轴（轴线位于 32px）。区块上下内边距桌面端 72px、1024px 以下 56px——保持简历的紧致密度，而非落地页的松散留白。字号阶梯：姓名 clamp(44px, 7vw, 72px) Source Serif 4 700、行高 1.0；职位行 Sora 600 20px 石板墨灰；H2 区块标题 Source Serif 4 700 22px，上方配等宽眉标；正文 Sora 400 15.5px / 1.7（最大行宽 68ch）；要点 15px / 1.65；起止年份 Spline Sans Mono 500 12.5px 钴蓝；等宽说明 12px 石板墨灰。按钮：高 44px，Sora 600 13.5px；PDF 按钮深墨黑底配纸白字。联系链接：Sora 400 14px 石板墨灰，悬停转钴蓝。全局焦点环：2px 钴蓝轮廓、偏移 3px。
- 圆角：卡片、按钮与标签统一 8px。时间轴圆点与熟练度圆点为圆形（999px）。其余元素不设圆角。

## 动效语言
- 仅限屏幕端生效。打印媒体查询天然关闭全部动效（动效规则限定在屏幕作用域 CSS 内，打印时组件保持静止落定态）。
- 缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1)。克制沉稳——一份简历应当令人感到从容。
- 显现：包裹在 <Reveal> 中的模块初始 opacity 0、translateY(10px)，进入视口 15% 时以 500ms --ease-out 落定（Motion whileInView，仅触发一次）。同级元素错峰 50ms。
- 顶部报头：姓名自下方 16px 上浮入位；联系方式行与 PDF 按钮延迟 150ms 淡入；职位行后的细横线自文字端向外延展绘制。
- 工作经历时间轴：一条 2px 深墨黑轴线随区块滚动向下生长（scaleY，对列表使用 useScroll）；当每张经历卡片进入视口 60% 处时其标记圆点填充为钴蓝；卡片按标准显现落定。
- 技能熟练度圆点：当技能组首次进入视口时，五枚圆点逐一点亮（80ms 错峰）——轻柔且仅播放一次。
- 链接：联系链接与项目链接带有 .link-draw 下划线（220ms）；外链箭头在悬停时向右轻移 2px。
- 打印按钮：点击触发 window.print() 期间短暂显示「正在打开打印对话框…」，在打印样式表中完全隐藏。
- prefers-reduced-motion: reduce——所有显现直接处于静止态，时间轴默认完整展开，取消圆点错峰。在 index.css 中使用 CSS @media 并在组件中配合 Motion 的 useReducedMotion。
- @media print（在 src/index.css 中手写，不由 Tailwind 生成）：@page { size: A4; margin: 14mm 16mm }——整页转化为流畅的纸质简历：隐藏打印按钮、求职状态页脚、区块底色（浅雾灰面板打印为纯白）、标签填充以及所有交互提示；正文字号缩至 10.5pt，姓名 26pt，H2 13pt 并配 0.5pt 下划线；经历时间轴打印为左侧细线配小方点；年份跨度以钴蓝打印（即便关闭「打印背景图形」版式也必须完整：标记与圆点均带 0.5pt 深墨黑描边）；链接通过 ::after 读取 data-print-url 属性，在文字后以括号展开 URL（包含 mailto 与账号名，跳过社交图标）；分页规则：绝不在 RoleCard 或 ProjectCard 内部断页（break-inside: avoid），版面以一页为目标、内容增长时优雅延展至两页；通过 position: fixed 在页面底部打印仅限打印可见的邮箱页脚行。顶部肖像在打印页眉右栏以 22mm 正方形呈现。

## 视觉与图像风格
一张匹配默认候选人的 AI 生成虚构职业肖像（3:4）——柔和自然光、中性暖色调背景、得体商务休闲着装的棚拍半身照——用于屏幕报头与打印页眉。它作为模板占位图提供，用户可替换为本人照片。不使用其他照片；分隔线、时间轴、熟练度圆点与标签均由代码绘制。图标仅使用 lucide-react，描边宽度 1.75，克制使用。

## 品牌语气
第一人称、平实具体。用数据胜过形容词，用真实成果胜过岗位职责，杜绝「满怀热忱」类套话，不使用 emoji，只在页脚留一句克制的冷幽默。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/personal-resume-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
