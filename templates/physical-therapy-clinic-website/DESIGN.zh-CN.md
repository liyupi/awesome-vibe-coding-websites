---
name: "物理治疗诊所网站"
name_en: "Physical Therapy Clinic Website"
colors:
  white_page: "#FDFDFB"
  slate_mist: "#EFF3F2"
  card: "#FFFFFF"
  teal: "#1F7A6D"
  teal_deep: "#155F55"
  teal_mist: "#E0F0ED"
  ink: "#22302D"
  slate: "#5C6B68"
  coral: "#E2795B"
  rule: "#DEE5E2"
  good: "#2E8B62"
typography:
  display_h1_h2_h3_condition_names_therapist_names_the_wordmark_nunito_rounded_and_friendly: { family: "Nunito", weights: [600, 700] }
  text_and_ui_body_eyebrows_buttons_forms_captions_tabular_numerals_for_hours_and_prices: { family: "Source Sans 3", weights: [400, 600, 700] }
spacing: "以 8px 为基准单位。容器最大宽度 1160px，居中对齐，两侧内边距桌面端 48px、平板端 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号阶梯：H1 clamp(40px, 6vw, 72px) Nunito 700、行高 1.06；H2 clamp(28px, 3.8vw, 44px) Nunito 700；H3 20px Nunito 700；导语 Source Sans 400 17.5px / 1.65 深墨绿 90%；正文 15.5px / 1.7（最大行宽 62ch）；眉标 Source Sans 700 12px 全大写、字距 0.14em 石板灰；图注 13px 石板灰。按钮：高度 50px，Source Sans 700 14px。主按钮：松石青填充、纯白文字；新患者 CTA：暖珊瑚填充、纯白文字；次按钮：1px 松石青边框、松石青文字。输入框：高度 50px，1px 细线灰边框、纯白填充，聚焦时变为松石青边框。全局焦点环：2px 松石青轮廓线，偏移 3px。"
radius: "卡片、按钮、输入框、标签芯片和照片统一使用 14px。999px 仅用于胶囊标签、营业中状态圆点和康复历程圆点。"
---

# 物理治疗诊所网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖白页面** `#FDFDFB` — 两页通用的页面背景色。
- **雾灰底色** `#EFF3F2` — 交替区块背景色（常见病症、保险说明）、标签芯片、悬停填充。
- **纯白卡片** `#FFFFFF` — 病症卡片、理疗师卡片、初诊登记面板、提交确认面板。
- **松石青** `#1F7A6D` — 主色调：标题点缀、主按钮、选中标签、步骤编号、焦点轮廓线。
- **深松石青** `#155F55` — 悬停与按压态、页脚背景色。
- **浅青雾** `#E0F0ED` — 选中标签填充、图标底槽、营业中绿点光晕。
- **深墨绿** `#22302D` — 标题与正文文字、图标主色。
- **石板灰** `#5C6B68` — 辅助说明文字、图注、眉标、休息中状态。
- **暖珊瑚** `#E2795B` — 唯一的暖色点缀：新患者预约 CTA、康复历程圆点、示例疗效标签、悬停小标记。
- **细线灰** `#DEE5E2` — 1px 细分割线、卡片边框、输入框边框、分隔线。
- **确认绿** `#2E8B62` — 确认勾选图标、医保支持勾选、营业中状态圆点。

## 字体排版
- **展示标题：H1、H2、H3、病症名称、理疗师姓名、品牌文字标识——圆润亲和的 Nunito** — Nunito（OFL），字重 600/700。请自托管字体文件。
- **正文与界面：正文段落、眉标、按钮、表单、图注；营业时间与价格使用等宽数字** — Source Sans 3（OFL），字重 400/600/700。请自托管字体文件。

## 间距与圆角
- 间距：以 8px 为基准单位。容器最大宽度 1160px，居中对齐，两侧内边距桌面端 48px、平板端 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号阶梯：H1 clamp(40px, 6vw, 72px) Nunito 700、行高 1.06；H2 clamp(28px, 3.8vw, 44px) Nunito 700；H3 20px Nunito 700；导语 Source Sans 400 17.5px / 1.65 深墨绿 90%；正文 15.5px / 1.7（最大行宽 62ch）；眉标 Source Sans 700 12px 全大写、字距 0.14em 石板灰；图注 13px 石板灰。按钮：高度 50px，Source Sans 700 14px。主按钮：松石青填充、纯白文字；新患者 CTA：暖珊瑚填充、纯白文字；次按钮：1px 松石青边框、松石青文字。输入框：高度 50px，1px 细线灰边框、纯白填充，聚焦时变为松石青边框。全局焦点环：2px 松石青轮廓线，偏移 3px。
- 圆角：卡片、按钮、输入框、标签芯片和照片统一使用 14px。999px 仅用于胶囊标签、营业中状态圆点和康复历程圆点。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于显现动画；--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于表单切换和手风琴展开。整体温和沉稳。
- 滚动显现：包裹在 <Reveal> 中的区块初始为 opacity 0、translateY(12px)，在 15% 可见时以 700ms --ease-out 落位（Motion whileInView，viewport once）。同级元素交错 70ms。
- 首屏：治疗室照片在 2000ms 内从 1.04 缩放至 1.0；H1 向上浮现；暖珊瑚历程圆点轻柔脉动一次。
- 病症卡片：悬停上浮 3px，图标底槽填充浅青雾色。
- 诊疗方式：三张步骤卡的连接线随区块滚动从左向右绘制；步骤数字依次弹出。
- 理疗师卡片：悬停时肖像放大至 1.03；专长胶囊平滑交叉淡变为一句话简介。
- 保险条目：已支持的医保网络勾选按 60ms 交错出现。
- 初诊表单：病史复选框选中时绘制对勾；校验未通过提交时轻晃 4px 一次并显示友善行内提示；提交后在 300ms --ease-io 内切换至确认态，伴随确认绿打勾绘制、提示语「很快见面，[NAME]。」以及回显的病症信息。
- 链接：.link-draw 在悬停和 focus-visible 时用 280ms 生长出 1px currentColor 下划线。
- prefers-reduced-motion: reduce —— 禁用缩放、绘制、弹出与交错显现，全部静止呈现；保留颜色和边框悬停反馈。在 index.css 中使用 CSS @media，并在组件中结合 Motion 的 useReducedMotion。

## 视觉与图像风格
明亮真实的摄影风格，全站 6 张图片均为本模板定制、风格高度统一：柔和自然光下的治疗室、浅色原木与温和绿植、无人物实景——不出现患者与人脸。理疗师肖像为 AI 生成的虚构人物工作照（指导肩部拉伸、观察步态、演示弹力带训练），作为真实诊所替换自有团队照片的占位图。无可读文字或标牌。所有照片使用 object-fit cover 并按素材说明设置 object-position，圆角 14px，无阴影；位于暖白页面上的照片加 1px 细线灰边框。图注采用 Source Sans 13px 石板灰。代码绘制元素：favicon、历程圆点、勾选、标签芯片与确认对勾。图标仅使用 lucide-react，描边宽度 1.75。

## 品牌语气
充满鼓励且实事求是，就像一位看过上千个同款肩膀的物理治疗师。用大白话讲解解剖部位，用典型康复历程（标注“示例”）说明预期过程，再带一句关于家庭康复练习依从性的小玩笑。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/physical-therapy-clinic-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
