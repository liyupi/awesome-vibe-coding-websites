---
name: "幼儿园网站"
name_en: "Preschool Website"
colors:
  warm_white: "#FBF8F2"
  milkyway: "#F1EDE3"
  card: "#FFFFFF"
  skydeep: "#3A6EA5"
  skymist: "#E3EDF7"
  ink: "#2F3338"
  slate: "#66707A"
  crayon: "#EE8B4A"
  crayon_deep: "#D2742F"
  rule: "#E2DCCE"
  good: "#3E8E6D"
typography:
  display_h1_h2_h3_program_names_teacher_names_the_wordmark_baloo_2_rounded_and_storybook: { family: "Baloo 2", weights: [600, 700] }
  text_and_ui_body_eyebrows_buttons_forms_captions_tabular_numerals_for_tuition_and_hours: { family: "Nunito Sans", weights: [400, 600, 700] }
spacing: "8px 基准单位。容器最大宽 1120px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 栏网格，栏间距 24px。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号阶梯：H1 clamp(40px, 6vw, 72px) Baloo 2 700、行高 1.08；H2 clamp(28px, 3.8vw, 44px) Baloo 700；H3 21px Baloo 700；学费金额 Baloo 700 32px 蜡笔橘等宽数字；导语 Nunito 400 17.5px / 1.65 90% 炭墨灰；正文 15.5px / 1.7（最大行宽 62ch）；眉标 Nunito 700 12px 大写风格、字距 0.15em 石板灰；图注 13px 石板灰。按钮：高 50px，Nunito 700 14px；主按钮深晴蓝底配白字；探园 CTA 蜡笔橘底配白字；次按钮 1px 深晴蓝描边。输入框：高 50px，1px 细线米灰边框、纯白底，聚焦切换深晴蓝边框。全局焦点环：2px 深晴蓝轮廓、偏移 3px。"
radius: "卡片、按钮、输入框、选项与照片统一 16px。仅胶囊标签、时间轴圆点与状态小点使用 999px 全圆角。"
---

# 幼儿园网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖纸白** `#FBF8F2` — 全站页面主背景色。
- **奶雾米** `#F1EDE3` — 交替区块背景（班型课程、学费标准）、标签底色与悬停填充。
- **卡片纯白** `#FFFFFF` — 课程卡片、教师卡片、探园预约面板与已预约状态。
- **深晴蓝** `#3A6EA5` — 主色：标题强调色、主按钮、选中标签、时间轴圆点与焦点环。
- **浅云蓝** `#E3EDF7` — 选中标签底色、图标底槽与时间轴基线。
- **炭墨灰** `#2F3338` — 标题、正文与图标主色。
- **石板灰** `#66707A` — 次级文字、图注、眉标与关闭状态。
- **蜡笔橘** `#EE8B4A` — 唯一暖调强调色：预约探园主 CTA、学费金额、时间轴高亮节点与焦点装饰。
- **深蜡笔橘** `#D2742F` — CTA 悬停与按压态。
- **细线米灰** `#E2DCCE` — 1px 细分隔线、卡片边框与输入框边框。
- **草木绿** `#3E8E6D` — 在园状态圆点、预约成功对勾与资质核验勾。

## 字体排版
- **展示字体：H1、H2、H3、班型名称、教师姓名与字标——圆润如绘本的 Baloo 2** — Baloo 2（OFL），字重 600/700。请自托管字体文件。
- **正文与界面：正文、眉标、按钮、表单、图注；学费与时间启用等宽数字** — Nunito Sans（OFL），字重 400/600/700。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。容器最大宽 1120px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 栏网格，栏间距 24px。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号阶梯：H1 clamp(40px, 6vw, 72px) Baloo 2 700、行高 1.08；H2 clamp(28px, 3.8vw, 44px) Baloo 700；H3 21px Baloo 700；学费金额 Baloo 700 32px 蜡笔橘等宽数字；导语 Nunito 400 17.5px / 1.65 90% 炭墨灰；正文 15.5px / 1.7（最大行宽 62ch）；眉标 Nunito 700 12px 大写风格、字距 0.15em 石板灰；图注 13px 石板灰。按钮：高 50px，Nunito 700 14px；主按钮深晴蓝底配白字；探园 CTA 蜡笔橘底配白字；次按钮 1px 深晴蓝描边。输入框：高 50px，1px 细线米灰边框、纯白底，聚焦切换深晴蓝边框。全局焦点环：2px 深晴蓝轮廓、偏移 3px。
- 圆角：卡片、按钮、输入框、选项与照片统一 16px。仅胶囊标签、时间轴圆点与状态小点使用 999px 全圆角。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于入场显现与时间轴绘制；--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于表单状态切换。温和稳健——贴合幼儿园的从容节奏。
- 显现：包裹在 <Reveal> 中的模块初始 opacity 0、translateY(12px)，进入视口 15% 时以 750ms --ease-out 落定（Motion whileInView，仅触发一次）。同级元素错峰 75ms。
- 首屏：教室照片用 2200ms 从 scale 1.04 缓落至 1.0；H1 缓缓上浮；眉标旁一枚手绘小太阳轻晃一次（减弱动态效果下关闭）。
- 一日时间轴：水平基线随区块滚动自左向右展开绘制；各时间节点圆点以 120ms 错峰依次弹出；高亮节点（午餐时间）填充蜡笔橘。
- 课程卡片：悬停轻抬 3px，图标底槽填充浅云蓝；年龄徽章轻跳一次。
- 教师卡片：悬停时肖像轻放至 scale 1.03，同时个人趣味短评柔和淡入。
- 学费行：悬停划出一条 2px 深晴蓝细线；金额数字保持静止不做跳动。
- 探园表单：选择星期标签时 150ms 填充深晴蓝；未填完整提交时轻晃 4px 并显示温和内联提示；提交后 300ms --ease-io 切换至 Booked 已预约面板——一枚代码绘制的蜡笔橘「期待相见」贴纸缩放弹出，文案「迫不及待想见到 [NAME]（还有陪着来的大人）。」，回显日期/年龄，并附「修改探园预约」按钮（保留预填内容）。持久化至 localStorage。
- 链接：.link-draw 在悬停及 focus-visible 时用 280ms 生长出 1px currentColor 下划线。
- prefers-reduced-motion: reduce——取消缩放、绘制、弹出与错峰；一切保持静止；保留颜色与边框悬停反馈。在 index.css 中使用 CSS @media 并在组件中配合 Motion 的 useReducedMotion。

## 视觉与图像风格
明亮通透的实景风格摄影，六张均为本模板统一定制：阳光洒满的空教室与活动角落——绝不出现任何儿童面孔或身体，让积木玩具与小椅子替空间说话。教师肖像为 AI 生成的虚构人物（温暖、愿意蹲下来交流的气质），作为真实园所替换为自家教职工照片的占位图。画面中无可读文字或标牌。所有照片使用 object-fit: cover 与「素材」指定的 object-position，圆角 16px，无阴影；置于暖纸白上的照片带 1px 细线米灰描边。图注用 Nunito 13px 石板灰。纯代码绘制元素：favicon、太阳图标、时间轴圆点、贴纸与标签。图标仅使用 lucide-react，描边宽度 1.75。

## 品牌语气
温暖亲切的幼师口吻：短句真诚、细节具体、对幼儿奇思妙想报以温柔幽默。若提及教育术语，必附通俗大白话解释。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/preschool-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
