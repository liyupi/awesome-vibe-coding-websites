---
name: "会计师事务所网站"
name_en: "Accounting Firm Website"
colors:
  paper: "#F7F4EC"
  ledger: "#EFEAD9"
  card: "#FFFDF8"
  ink: "#26221A"
  slate: "#6B675C"
  green_ledger: "#2E5641"
  green_deep: "#21402F"
  green_mist: "#E4EBE2"
  brass: "#A87C2F"
  rule: "#DFD8C4"
typography:
  display_h1_h2_h3_service_titles_the_estimate_figures_the_wordmark: { family: "Libre Franklin", weights: [400, 600] }
  text_and_ui_body_eyebrows_buttons_chips_form_fields_captions_tabular_numerals_for_all_figures_and_dates: { family: "IBM Plex Sans", weights: [400, 500, 600] }
spacing: "8px 基准单位。容器最大宽度 1160px 并居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 栏网格，栏间距 24px。区块垂直内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字阶规范：H1 clamp(40px, 6vw, 72px) Libre Franklin 600，行高 1.06；H2 clamp(28px, 3.8vw, 46px) Libre Franklin 600；H3 21px Libre Franklin 600；估算金额 Libre Franklin 600 40px 黄铜金等宽数字；导语 IBM Plex 400 17.5px / 1.65 墨褐 90%；正文 15.5px / 1.7（最大宽度 64ch）；眉标 IBM Plex 600 12px 大写、字距 0.16em 石板灰；图注 13px 石板灰；截止日行 IBM Plex 15px 配等宽日期。按钮：高 50px，IBM Plex 600 14px。主按钮：账簿绿填充、卡片白文字。次按钮：1px 账簿绿边框、账簿绿文字。输入框：高 50px，1px 细线灰边框、卡片白填充，聚焦态为绿色边框。全局焦点环：2px 账簿绿轮廓线配 3px 偏移。"
radius: "卡片、按钮、输入框、标签与照片统一使用 6px——呈现账簿般干练利落的边角。999px 仅用于胶囊标签、圆点与徽标。"
---

# 会计师事务所网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纸白** `#F7F4EC` — 两个页面的主背景色。
- **账簿米** `#EFEAD9` — 交替区块背景（服务项目、费用估算器）、选项标签与悬停填充。
- **卡片白** `#FFFDF8` — 估算器面板、截止日期行、表单面板与确认卡片。
- **墨褐** `#26221A` — 标题、正文与图标颜色。
- **石板灰** `#6B675C` — 次级文字、图注、眉标与截止日期备注。
- **账簿绿** `#2E5641` — 主色调：标题点缀、主按钮、选中标签、台账线条与焦点环。
- **深森绿** `#21402F` — 悬停态与页脚背景。
- **雾绿** `#E4EBE2` — 选中标签底色、截止日期月份标记与浅底槽填充。
- **黄铜金** `#A87C2F` — 唯一强调色：估算区间数字、黄铜回形针细节、截止日圆点与键盘焦点点缀。
- **细线灰** `#DFD8C4` — 1px 发丝分隔线、卡片边框、输入框边框与台账线。

## 字体排版
- **展示字体：H1、H2、H3、服务标题、估算金额数字与字标** — Libre Franklin（OFL），字重 400/600。请自托管字体文件。
- **正文与界面：正文、眉标、按钮、标签、表单字段与图注；所有金额与日期使用等宽数字** — IBM Plex Sans（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。容器最大宽度 1160px 并居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 栏网格，栏间距 24px。区块垂直内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字阶规范：H1 clamp(40px, 6vw, 72px) Libre Franklin 600，行高 1.06；H2 clamp(28px, 3.8vw, 46px) Libre Franklin 600；H3 21px Libre Franklin 600；估算金额 Libre Franklin 600 40px 黄铜金等宽数字；导语 IBM Plex 400 17.5px / 1.65 墨褐 90%；正文 15.5px / 1.7（最大宽度 64ch）；眉标 IBM Plex 600 12px 大写、字距 0.16em 石板灰；图注 13px 石板灰；截止日行 IBM Plex 15px 配等宽日期。按钮：高 50px，IBM Plex 600 14px。主按钮：账簿绿填充、卡片白文字。次按钮：1px 账簿绿边框、账簿绿文字。输入框：高 50px，1px 细线灰边框、卡片白填充，聚焦态为绿色边框。全局焦点环：2px 账簿绿轮廓线配 3px 偏移。
- 圆角：卡片、按钮、输入框、标签与照片统一使用 6px——呈现账簿般干练利落的边角。999px 仅用于胶囊标签、圆点与徽标。

## 动效语言
- 缓动函数：显现与区间变化使用 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)；表单切换使用 --ease-io cubic-bezier(0.65, 0, 0.35, 1)。整体保持沉稳——财务页面绝不轻浮跳动。
- 区块显现：由 <Reveal> 包裹的区块初始处于 opacity 0、translateY(12px)，进入视口 15% 时经 650ms --ease-out 落定（Motion whileInView，viewport once）。同级元素错峰 70ms。
- 首屏：书桌照片在 2200ms 内从 1.03 缓慢缩至 1.0；标题平稳上浮；眉标旁的小号黄铜回形针细节单次旋转 6deg 入位。
- 截止日台账：各行以 50ms 错峰显现；台账左侧竖线随页面滚动向下绘制（scaleY）；下一个即将到来的节点圆点填充黄铜金并轻柔脉动一次（减弱动态效果模式下关闭）。
- 费用估算器：标签选中时于 150ms 内填充雾绿；每次区间变更时，上下限两个数字在 450ms --ease-io 内同步平滑滚动（等宽数字）；假设说明行随附表数量交叉淡入淡出。
- 团队卡片：悬停上浮 2px，姓名缩写徽章浮现一圈黄铜金边框。
- 预约页：日期标签选中时填充账簿绿；校验失败提交时横向轻晃 4px 并显示行内提示；提交后经 300ms --ease-io 切换至确认态——绘制一枚黄铜色「已预约」印章由 -5deg 旋至 -2deg 盖下，并呼应「手头有什么就带什么——鞋盒也欢迎。」
- 链接：.link-draw 在悬停与 focus-visible 时于 280ms 内展开 1px currentColor 下划线。
- prefers-reduced-motion: reduce —— 关闭缩放、脉动、数字滚动与印章动画（直接呈现即时数值），仅保留颜色与边框悬停效果。同时在 index.css 中使用 CSS @media 并在组件中使用 Motion 的 useReducedMotion。

## 视觉与图像风格
沉稳纪实摄影，本模板专属定制、风格高度一致：柔和纸白窗光下的办公桌，摆放账簿、计算器、铅笔与咖啡——会计师肖像为在办公桌前的 AI 生成虚构人物（统一的温暖窗光与账簿般沉静氛围），作为占位肖像供真实事务所替换为自家团队照片；其余照片不出现人物且不含任何可读文字。所有照片使用 object-fit cover 及「素材」中指定的 object-position，6px 圆角、无阴影；铺于纸白底色上的照片配 1px 细线灰描边。图注采用 IBM Plex 13px 石板灰。代码绘制元素：回形针、截止日圆点、「已预约」印章、缩写徽章与 favicon。图标仅使用 lucide-react，描边宽度 1.75。

## 品牌语气
直白、耐心，聊起票据时带一点不动声色的幽默。交付物与费用区间具体明确，绝不出现未经解释的专业术语，并保留一处关于「鞋盒票据」的会心调侃。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/accounting-firm-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
