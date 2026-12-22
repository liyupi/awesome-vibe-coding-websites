---
name: "舞蹈工作室网站"
name_en: "Dance Studio Website"
colors:
  ink: "#17111C"
  plum: "#281A32"
  raised: "#382443"
  paper: "#F4EEE5"
  white: "#FFFCF7"
  coral: "#FF7452"
  coral_deep: "#E95C3B"
  lilac: "#C7B9FF"
  muted: "#B9AFBF"
  rule: "#4B3954"
typography:
  display_wordmark_h1_h2_large_prices_program_names_and_countdown_numerals_uppercase_with_tight_line_spacing: { family: "Archivo Black", weights: [400] }
  text_and_ui_body_navigation_buttons_class_rows_biographies_form_labels_and_faq: { family: "Manrope", weights: [400, 500, 600, 700, 800] }
  mono_eyebrows_section_indices_schedule_times_age_and_level_metadata_spots_reservation_reference_and_small_print: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "以 8px 为基础单位。容器最大宽度 1240px 居中，左右内边距桌面端 40px、平板 28px、640px 以下 20px。12 列网格，栏间距 24px。区块上下内边距桌面端 112px、平板 80px、移动端 64px。眉标：IBM Plex Mono 500 12px 全大写、字距 0.14em，前置 24px 珊瑚橙横线。H1：Archivo Black clamp(58px, 8.6vw, 124px)、行高 0.9、字距 -0.035em。H2：Archivo Black clamp(42px, 5.8vw, 78px)、行高 0.94、字距 -0.025em。H3：Manrope 800 24px / 1.2。导语：Manrope 500 19px / 1.6，最大行宽 56ch。正文：Manrope 400 16px / 1.7，最大行宽 66ch。按钮：最小高度 48px、胶囊形、左右内边距 24px、Manrope 800 13px 全大写配 0.06em 字距；主按钮珊瑚橙底配墨紫字，次按钮 1px currentColor 描边透明底。输入框高 52px、16px 字号。所有交互元素均配 2px 珊瑚橙焦点外框、3px 偏移。"
radius: "大型摄影与内容面板 24px，课表行与小卡片 16px，输入框 12px，999px 仅用于按钮、筛选标签、胶囊徽章与状态圆点。避免在圆角卡片内嵌套同圆角卡片。"
---

# 舞蹈工作室网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **墨紫** `#17111C` — 主页面背景、暖纸白与珊瑚橙上的深色文字、页脚与弹窗遮罩底色。
- **梅紫** `#281A32` — 首屏渐变、交替深色区块、课程体系卡片与移动端全屏菜单。
- **浮层紫** `#382443` — 课表条目行、表单输入框、侧滑抽屉与深色抬升表面。
- **暖纸白** `#F4EEE5` — 浅色区块、体验课表单面板、通票区块背景，以及深色背景上的主文字。
- **柔白** `#FFFCF7` — 高亮标题、人像卡片文字与选中态高光。
- **珊瑚橙** `#FF7452` — 主操作按钮填充、激活筛选项、倒计时强调色、焦点环与小型编辑装饰线；填充时始终配墨紫文字。
- **深珊瑚** `#E95C3B` — 珊瑚橙按钮与筛选标签的悬停及按压态。
- **丁香紫** `#C7B9FF` — 次级强调色，用于难度徽章、汇演信息、描边字与深色背景上的链接；作背景填充时配墨紫文字。
- **灰紫** `#B9AFBF` — 墨紫或梅紫背景上的次级文字、元数据与图注；在暖纸白底上改用 68% 不透明度的墨紫。
- **分割线紫** `#4B3954` — 深色区块边框与分割线；浅色区块分割线使用 16% 不透明度的墨紫。

## 字体排版
- **展示标题：文字标识、H1、H2、大号价格、课程名与倒计时数字；全大写、紧凑行距** — Archivo Black（OFL），字重 400。请自托管字体文件。
- **正文与界面：正文、导航、按钮、课表行、导师简介、表单标签与常见问题** — Manrope（OFL），字重 400/500/600/700/800。请自托管字体文件。
- **等宽字体：眉标、区块序号、上课时间、年龄与难度标签、剩余名额、预约编号与小字说明** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：以 8px 为基础单位。容器最大宽度 1240px 居中，左右内边距桌面端 40px、平板 28px、640px 以下 20px。12 列网格，栏间距 24px。区块上下内边距桌面端 112px、平板 80px、移动端 64px。眉标：IBM Plex Mono 500 12px 全大写、字距 0.14em，前置 24px 珊瑚橙横线。H1：Archivo Black clamp(58px, 8.6vw, 124px)、行高 0.9、字距 -0.035em。H2：Archivo Black clamp(42px, 5.8vw, 78px)、行高 0.94、字距 -0.025em。H3：Manrope 800 24px / 1.2。导语：Manrope 500 19px / 1.6，最大行宽 56ch。正文：Manrope 400 16px / 1.7，最大行宽 66ch。按钮：最小高度 48px、胶囊形、左右内边距 24px、Manrope 800 13px 全大写配 0.06em 字距；主按钮珊瑚橙底配墨紫字，次按钮 1px currentColor 描边透明底。输入框高 52px、16px 字号。所有交互元素均配 2px 珊瑚橙焦点外框、3px 偏移。
- 圆角：大型摄影与内容面板 24px，课表行与小卡片 16px，输入框 12px，999px 仅用于按钮、筛选标签、胶囊徽章与状态圆点。避免在圆角卡片内嵌套同圆角卡片。

## 动效语言
- 使用 --ease-out cubic-bezier(0.22, 1, 0.36, 1) 驱动照片与内容显现，使用 --ease-beat cubic-bezier(0.76, 0, 0.24, 1) 驱动遮罩升起、跑马灯过渡与抽屉滑出。
- MaskedHeading 将每行包在 overflow-hidden 中，内部 span 在 720ms --ease-beat 内由 translateY(110%) 升至 0，行间错峰 80ms；H2 于 25% 可见时触发一次。
- Reveal 在区块 15% 可见时自 opacity 0 与 translateY(22px) 用 650ms --ease-out 落位；网格子项错峰 70ms。若无 IntersectionObserver 绝不永久隐藏内容。
- 首屏照片加载时用 1600ms 从 1.07 缩至 1，滚离首屏时纵向视差不超过 5%；标题与按钮延迟 120ms 入场。
- ProgramRail 两条相同轨道在 32s 内线性平移 -50%，悬停或聚焦时暂停；向屏幕阅读器暴露一份视觉隐藏的静态列表。
- 筛选更新采用 Motion AnimatePresence 的 180ms 透明度与 10px 纵向过渡；保持布局稳定并通过 aria-live polite 播报结果数。
- 汇演倒计时数字仅在数值变动时交叉淡变并位移 8px，秒格不引发抖动；按钮悬停上移 -2px、按下回弹；人像悬停在裁切框内缩放至 1.035。
- 课程详情抽屉在 360ms --ease-beat 内自右侧滑入，遮罩 180ms 淡入；预约确认券以 12px 上升与 250ms 淡入替换表单，报错展开时不将提交按钮顶出屏幕。
- prefers-reduced-motion：所有内容静止呈现，停止跑马灯，移除视差、缩放、错峰与数字位移，关闭平滑滚动，菜单与弹窗仅留 100ms 透明度变化，倒计时静默无障碍更新。

## 视觉与图像风格
仅使用「素材」一节列出的六张生成编辑风格舞蹈摄影，构成统一拍摄系列：纪实动态摄影、深茄紫暗部、暖珊瑚轮廓光、柔丁香补光、无品牌深色练功服、细腻胶片颗粒与干净舞室空间。首屏为留白充裕的宽幅群舞，非人脸特写；课堂与汇演照片呈现全身律动且人脸侧转、遮挡或动态柔化；三位导师为明确虚构的成年人胸像肖像，涵盖多元年龄与族裔。严禁替换为真实舞者、名人、图库照或纯首字母卡片。应用 object-fit cover 与指定 object-position 并保留自然肌肤质感。其余图形全部由代码绘制，图标仅用 1.75px 描边的 lucide-react，任何图片中无可读招牌、服装 Logo 或品牌标志。

## 品牌语气
充满活力、鼓励人心且精准具体。多用简短陈述句，写明具体时间、年龄、时长与价格。赞美投入与练习，而非身材焦虑或竞技比拼。杜绝舞蹈套话、成名承诺、感叹号轰炸与催单压迫感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/dance-studio-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
