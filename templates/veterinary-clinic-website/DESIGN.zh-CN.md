---
name: "宠物诊所网站"
name_en: "Veterinary Clinic Website"
colors:
  warm_white: "#FDFBF7"
  mist: "#F0EFE9"
  card: "#FFFFFF"
  teal: "#2C6E63"
  teal_deep: "#1F5349"
  teal_mist: "#E3EEEA"
  ink: "#22302C"
  slate: "#5E6B66"
  honey: "#D9A441"
  honey_deep: "#B8862F"
  coral_alert: "#C75146"
  rule: "#E4E1D8"
typography:
  display_h1_h2_h3_service_and_vet_names_the_wordmark_form_headings: { family: "Comfortaa", weights: [500, 700] }
  text_and_ui_body_eyebrows_buttons_forms_captions_hours_tabular_numerals_for_times: { family: "Albert Sans", weights: [400, 600, 700] }
spacing: "8px 基础单位。容器 max-width 1160px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 栏网格，栏距 24px。区块上下内边距桌面端 104px、1024px 以下 80px、640px 以下 64px。字阶：H1 clamp(42px, 6vw, 76px) Comfortaa 700、行高 1.05；H2 clamp(30px, 4vw, 48px) Comfortaa 700；H3 22px Comfortaa 700；导语 Albert Sans 400 18px / 1.7 墨青黑 90%；正文 16px / 1.7（max-width 64ch）；眉标 Albert Sans 700 12px 大写 0.16em 字距岩灰，前置松石青手绘爪印；图注 13px 岩灰。按钮高 52px、Albert Sans 700 15px：主按钮松石青底配纯白卡片字，次按钮 1px 松石青描边，急诊按钮珊瑚警示红描边（绝不实心填红）。输入框高 50px、1px 细线米灰边框、聚焦松石青边框。全局焦点环 2px 松石青轮廓配 3px 偏移。"
radius: "卡片、按钮、输入框、标签芯片、照片与表单面板统一 16px；999px 仅用于胶囊标签、当前营业圆点、兽医首字母圆徽与爪印圆点。"
---

# 宠物诊所网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖白** `#FDFBF7` — 两页共用的页面主背景色。
- **晨雾灰** `#F0EFE9` — 交替区块背景（诊疗服务、养宠贴士）与悬停底色。
- **纯白卡片** `#FFFFFF` — 卡片、表单面板、确认卡与营业时间卡底色。
- **松石青** `#2C6E63` — 主色：标题强调、主按钮、服务图标、当前营业圆点与焦点环。
- **深松石** `#1F5349` — 主色悬停态、页脚背景与急诊带文字。
- **浅青雾** `#E3EEEA` — 选中标签芯片、兽医头像底圆与服务图标衬底。
- **墨青黑** `#22302C` — 标题、正文与图标颜色。
- **岩灰** `#5E6B66` — 次要文字、图注、眉标与营业时间标签。
- **蜂蜜金** `#D9A441` — 温暖点缀色：重点高亮、星标瞬间、爪印、贴士图标与「新患宠」标签。
- **深蜜金** `#B8862F` — 蜂蜜金悬停态与表单聚焦对勾。
- **珊瑚警示红** `#C75146` — 仅用于急诊带：边框、电话数字与呼吸圆点——冷静克制，绝不闪烁。
- **细线米灰** `#E4E1D8` — 1px 细分隔线、卡片边框、输入框边框与地图等高线。

## 字体排版
- **展示标题：H1、H2、H3、服务与兽医名称、文字标志、表单标题** — Comfortaa（OFL），字重 500/700。请自托管字体文件。
- **正文与界面：正文、眉标、按钮、表单、图注、营业时间（时间使用等宽数字）** — Albert Sans（OFL），字重 400/600/700。请自托管字体文件。

## 间距与圆角
- 间距：8px 基础单位。容器 max-width 1160px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 栏网格，栏距 24px。区块上下内边距桌面端 104px、1024px 以下 80px、640px 以下 64px。字阶：H1 clamp(42px, 6vw, 76px) Comfortaa 700、行高 1.05；H2 clamp(30px, 4vw, 48px) Comfortaa 700；H3 22px Comfortaa 700；导语 Albert Sans 400 18px / 1.7 墨青黑 90%；正文 16px / 1.7（max-width 64ch）；眉标 Albert Sans 700 12px 大写 0.16em 字距岩灰，前置松石青手绘爪印；图注 13px 岩灰。按钮高 52px、Albert Sans 700 15px：主按钮松石青底配纯白卡片字，次按钮 1px 松石青描边，急诊按钮珊瑚警示红描边（绝不实心填红）。输入框高 50px、1px 细线米灰边框、聚焦松石青边框。全局焦点环 2px 松石青轮廓配 3px 偏移。
- 圆角：卡片、按钮、输入框、标签芯片、照片与表单面板统一 16px；999px 仅用于胶囊标签、当前营业圆点、兽医首字母圆徽与爪印圆点。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于入场显隐，--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于表单切换与折叠交互。舒缓从容，如同候诊室的节奏。
- 入场显隐：<Reveal> 包裹的区块从 opacity 0、translateY(14px) 起步，露出 15% 时以 700ms --ease-out 落位（Motion whileInView，viewport once）；同级元素依次错开 80ms。
- 首屏照片加载时在 2400ms 内由 scale 1.05 缓降至 1.0；首屏底缘三枚小 SVG 爪印以 200ms 间隔依次淡入（减弱动效下关闭）。
- 急诊带圆点轻柔呼吸（scale 1→1.2，1800ms 循环，减弱动效下关闭）；急诊带本身静止不动——传达紧迫而不制造惊慌。
- 服务卡片悬停轻抬 3px，图标底块填充浅青雾，图标描边每次悬停重新勾勒一遍。
- 兽医卡片悬停将头像轻抬 2px，并以 240ms 交叉淡换将专长行切换为诊室寄语。
- 表单：选择宠物品种芯片时 150ms 填充浅青雾；校验未通过时轻微晃动 4px 一次并显示行内提示；提交后表单以 280ms --ease-io 滑换至 ConfirmationCard，同步缩放弹出一枚手绘心形爪印章；点击「再登记一只」平滑反转。
- 营业时间：仅在营业时段内「当前营业」圆点脉动；今日所在行左侧带 2px 松石青竖线，跨零点时交叉淡入切换至次日。
- 微缩地图：进入视口时道路线条以 900ms 绘制成型，随后诊所图钉带一次轻柔回弹落位，公园色块最后填满。
- 链接：.link-draw 在悬停与 focus-visible 时以 280ms 展开 1px currentColor 下划线。
- prefers-reduced-motion: reduce 下取消全部脉动、路径绘制、错峰延迟与缩放，保留颜色与边框悬停态。在 index.css 中使用 CSS @media，并在组件中使用 Motion 的 useReducedMotion。

## 视觉与图像风格
温暖真实的实拍风格摄影，六张均为本模板统一风格制作：柔和自然日光、暖白与木质搭配松石青点缀、动物神态放松；三位兽医肖像为 AI 生成的虚构人物工作照（保持统一温暖诊室光线），作为真实诊所替换自家医生照片的占位示范；其余照片仅呈现动物与诊室空间。每张照片均采用 object-fit cover 与素材中指定的 object-position，16px 圆角、无阴影；位于暖白底上的照片配 1px 细线米灰描边。图注使用 Albert Sans 13px 岩灰。代码绘制元素包括爪印、心形爪印章、微缩地图、标签芯片与 favicon；服务图标仅使用 lucide-react，描边粗细 1.75。

## 品牌语气
温暖、平实、不急不躁——就像人人盼望遇到的那位前台接待员。多用短句，绝不堆砌未经解释的医学术语；可以对毛孩子略带温和幽默，但绝不调侃主人。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/veterinary-clinic-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
