---
name: "极简开发者作品集"
name_en: "Minimal Developer Portfolio"
colors:
  paper_light: "#FBFAF7"
  surface_dark: "#121212"
  ink: "#17181A"
  ink_soft: "#55575C"
  rule: "#E8E6E0"
  accent: "#E8590C"
  accent_deep: "#C74A08"
  faint: "#F1EFEA"
typography:
  mono_name_section_labels_uppercase_stack_tags_repo_stats_availability_line_the_prompt_caret_footer: { family: "IBM Plex Mono", weights: [400, 600] }
  sans_bio_project_lines_post_descriptions_repo_blurbs_now_line: { family: "Schibsted Grotesk", weights: [400, 500] }
spacing: "8px 基准单位。单栏最大宽度 640px，居中排布，左右内边距桌面端 32px、640px 以下 20px——纯窄单栏，不用多列网格。区块垂直间距桌面端 88px、640px 以下 64px。字阶：姓名 clamp(40px, 7vw, 64px) IBM Plex Mono 600，行高 1.05；区块标签 mono 600 12px 全大写字距 0.18em 且后接强调色细线；项目标题 sans 500 20px；简介 sans 400 17px / 1.75（最大宽 58ch）；正文 15.5px / 1.7；技术标签 mono 400 12px 配 6px 圆点；图注 mono 12px 柔墨色。全页唯一按钮是主题切换键（36px 方形）；联系方式均为纯文字链接。全局焦点环：2px 强调色外框配 3px 偏移。"
radius: "仓库卡片、标签胶囊与主题切换按钮为 6px，其余元素一律直角——由极细分割线建立结构。"
---

# 极简开发者作品集 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **浅纸白** `#FBFAF7` — 浅色模式页面背景。
- **暗岩黑** `#121212` — 深色模式页面背景（主推设计）。
- **墨色** `#17181A` — 浅色模式正文；深色模式表面使用微抬的 #1A1A1C 卡片层次替代生硬边框。
- **柔墨** `#55575C` — 浅色模式次要文字；深色模式下为 #A8A9AD——同一 Token 对应双套取值。
- **细线灰** `#E8E6E0` — 浅色模式细分割线与标签边框；深色模式下为 #2A2A2D。
- **强调橙** `#E8590C` — 两套主题共用的唯一强调色：链接、主题开关、技术栈圆点、仓库语言圆点、焦点环及简介中的光标符。
- **深强调橙** `#C74A08` — 两套主题下的链接悬停与按压态。
- **微灰底** `#F1EFEA` — 浅色模式悬停填充色；深色模式下为 #1E1E20。

## 字体排版
- **等宽字体：姓名、大写区块标签、技术栈标签、仓库数据、可合作状态行、终端光标、页脚** — IBM Plex Mono（OFL），字重 400/600。请自托管字体文件。
- **无衬线字体：简介、项目说明、文章摘要、仓库简介、近况行** — Schibsted Grotesk（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。单栏最大宽度 640px，居中排布，左右内边距桌面端 32px、640px 以下 20px——纯窄单栏，不用多列网格。区块垂直间距桌面端 88px、640px 以下 64px。字阶：姓名 clamp(40px, 7vw, 64px) IBM Plex Mono 600，行高 1.05；区块标签 mono 600 12px 全大写字距 0.18em 且后接强调色细线；项目标题 sans 500 20px；简介 sans 400 17px / 1.75（最大宽 58ch）；正文 15.5px / 1.7；技术标签 mono 400 12px 配 6px 圆点；图注 mono 12px 柔墨色。全页唯一按钮是主题切换键（36px 方形）；联系方式均为纯文字链接。全局焦点环：2px 强调色外框配 3px 偏移。
- 圆角：仓库卡片、标签胶囊与主题切换按钮为 6px，其余元素一律直角——由极细分割线建立结构。

## 动效语言
- 缓动函数：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1)。在视觉与节奏上双重克制：耗时 200–400ms、位移微小，除光标闪烁外没有任何循环动画。
- 主题切换：图标旋转 180deg 并在 300ms 内实现 Sun/Moon 交叉淡入淡出；配色通过 CSS 自定义属性在 220ms 内平滑过渡（不做布局动画）；meta theme-color 即时更新。
- 简介区：姓名单次上浮 12px；状态行末尾的等宽光标以 1.2s 步进节奏循环闪烁（开启减少动态效果时关闭）。
- 滚动显现：包裹在 <Reveal> 中的行从 opacity 0、translateY(8px) 开始，进入视口 20% 时在 400ms 内按 --ease-out 落定（Motion whileInView，viewport once）。相邻项错开 40ms——几乎不易察觉，恰好契合极简气质。
- 项目行：悬停时标题右缩进 4px，ArrowUpRight 图标轻移 2px，技术栈圆点微亮。
- 开源卡片：悬停时上浮 2px，星标数字在强调色下轻跳一次；语言圆点柔和脉动一次（scale 1→1.15→1，800ms，仅一次）。
- 文字链接：.link-draw 在悬停与 focus-visible 时用 220ms 横向展开 1px 强调色下划线。
- prefers-reduced-motion: reduce——关闭光标闪烁、取消一切过渡（主题即时切换）、所有显现元素直接处于静止态。在 index.css 中配合 CSS @media 与组件内 Motion 的 useReducedMotion 共同实现。

## 视觉与图像风格
全站仅使用两张模板摄影图，不增设其他图片：（1）portrait-noor.webp——一张虚构开发者的低调专业肖像（柔和窗光、深色中性背景、沉静自信），在简介区裁切为 88px 圆形展示，作为供用户替换为本人照片的占位头像；（2）night-desk.webp——一张充满氛围感的深夜居家书桌宽幅照片：两台泛着终端绿光的显示器、机械键盘、支架上的头戴耳机、一盏台灯——作为开发者气质的视觉锚点置于精选项目与技术写作之间。两张图均为 0px 直角外框并带极细深色边框；深色主题下夜景图自动降至 85% 亮度。其余所有视觉元素均以代码绘制（终端符号、语言圆点、主题图标、仓库卡片）。图标仅使用 lucide-react，描边宽度 1.75。

## 品牌语气
直率务实的工程师口吻：短句为主、动词优先，每个区块至多出现一次冷幽默。绝不写「热衷于打造令人愉悦体验的工匠」之类的空话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/minimal-developer-portfolio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
