---
name: "SaaS 定价页"
name_en: "SaaS Pricing Page"
colors:
  white: "#FFFFFF"
  mist: "#F5F6F8"
  fog: "#EBEDF1"
  ink: "#101319"
  slate_ink: "#565E6C"
  hairline: "#E1E4EA"
  indigo: "#4F46E5"
  indigo_deep: "#4338CA"
  indigo_mist: "#EEF2FF"
  good: "#0E9F6E"
typography:
  display_h1_h2_h3_tier_names_prices_in_large_sizes_the_wordmark: { family: "Space Grotesk", weights: [500, 700] }
  text_and_ui_body_eyebrows_buttons_nav_table_cells_faq_all_money_font_variant_numeric_tabular_nums: { family: "Inter", weights: [400, 500, 600] }
spacing: "以 8px 为基础单位。容器最大宽度 1120px 居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px——工具型页面比品牌画册更紧凑利落。字阶：H1 clamp(40px, 5.6vw, 72px) Space Grotesk 700、行高 1.02、字距 -0.02em；H2 clamp(28px, 3.6vw, 44px) Space Grotesk 700、字距 -0.01em；H3 20px Space Grotesk 700；价格大数字 44px Space Grotesk 700 配 tabular-nums；导语 17px / 行高 1.65 Inter 400（85% 深墨）；正文 15.5px / 行高 1.7 Inter 400（最大宽度 66ch）；眉标 12px 大写 Inter 600、字距 0.14em 板岩灰；辅助说明 13px Inter 400 板岩灰。按钮：高 46px，左右内边距 22px，14px Inter 600；主按钮为靛蓝底纯白字，次按钮为 1px Ink/20% 边框配深墨字，小号按钮高 34px。输入框：不需要（除 mailto 外无表单）。全局统一焦点环：2px 靛蓝轮廓配 3px 偏移。"
radius: "卡片、周期开关、滑块手柄、标签与 FAQ 行统一 12px。999px 仅用于胶囊（推荐徽章、立省标签）与开关轨道。"
---

# SaaS 定价页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纯白** `#FFFFFF` — 页面底色、套餐卡片与表头背景。
- **浅雾灰** `#F5F6F8` — 交替区块底色（对比表、FAQ）、输入填充与标签底色。
- **淡雾** `#EBEDF1` — 滑块轨道、表格隔行底色与禁用态。
- **深墨** `#101319` — 大标题、正文、对比表特性名称与图标色。
- **板岩灰** `#565E6C` — 次级文案、说明文字、眉标与单席价格行。
- **细线灰** `#E1E4EA` — 1px 分隔线、卡片边框与表格网格线。
- **靛蓝** `#4F46E5` — 全站唯一强调色：主按钮、推荐套餐描边环、开关激活态、滑块进度条、勾选图标与焦点环。
- **深靛蓝** `#4338CA` — 主按钮悬停与按压态、开关深色激活态。
- **浅靛雾** `#EEF2FF` — 推荐套餐柔色底、选中单元格与「立省 20%」标签底色。
- **翠绿** `#0E9F6E` — 信任条勾选图标与企业版可用状态圆点。

## 字体排版
- **展示字体：H1、H2、H3、套餐名称、大号价格数字、字标** — Space Grotesk（OFL），字重 500/700。请自托管字体文件。
- **正文与界面字体：正文、眉标、按钮、导航、表格单元格、FAQ 及全部金额数字（启用 font-variant-numeric: tabular-nums）** — Inter（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：以 8px 为基础单位。容器最大宽度 1120px 居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px——工具型页面比品牌画册更紧凑利落。字阶：H1 clamp(40px, 5.6vw, 72px) Space Grotesk 700、行高 1.02、字距 -0.02em；H2 clamp(28px, 3.6vw, 44px) Space Grotesk 700、字距 -0.01em；H3 20px Space Grotesk 700；价格大数字 44px Space Grotesk 700 配 tabular-nums；导语 17px / 行高 1.65 Inter 400（85% 深墨）；正文 15.5px / 行高 1.7 Inter 400（最大宽度 66ch）；眉标 12px 大写 Inter 600、字距 0.14em 板岩灰；辅助说明 13px Inter 400 板岩灰。按钮：高 46px，左右内边距 22px，14px Inter 600；主按钮为靛蓝底纯白字，次按钮为 1px Ink/20% 边框配深墨字，小号按钮高 34px。输入框：不需要（除 mailto 外无表单）。全局统一焦点环：2px 靛蓝轮廓配 3px 偏移。
- 圆角：卡片、周期开关、滑块手柄、标签与 FAQ 行统一 12px。999px 仅用于胶囊（推荐徽章、立省标签）与开关轨道。

## 动效语言
- 缓动曲线：--ease-out: cubic-bezier(0.22, 0.61, 0.36, 1) 用于入场与数字切换；--ease-io: cubic-bezier(0.65, 0, 0.35, 1) 用于周期开关与手风琴。克制、产品级质感——短距离、快落位。
- 入场：由 <Reveal> 包裹的区块从 opacity: 0、translateY(12px) 起步，在 15% 进入视口时以 500ms --ease-out 落位（Motion whileInView，viewport 仅触发一次）。相邻兄弟元素交错 60ms。
- 周期开关：滑块拇指以 200ms --ease-io 滑动并伴随轻微 scaleX 压缩感；页面内所有价格数字在 400ms --ease-io 内平滑过渡至新值（tabular-nums 保持等宽不抖动）；「立省 20%」标签仅在年付模式下淡入。
- 席位滑块：按住拖拽时手柄按 1.0→1.1→1.0 轻弹；已选进度条即时跟随；总价在松手或步进时以 200ms 过渡更新。推荐套餐的总价字号略大，数值变化时轻跳一次。
- 套餐卡片：悬停时上浮 3px 并伴细线阴影；推荐套餐常驻上浮 6px，配 2px 靛蓝描边环与浅靛雾柔和底色。
- 功能对比表：表头行吸顶于页眉下方（top: 76px），采用 White/95% 叠加背景虚化；向下滚动时推荐套餐整列带一抹浅靛雾底色带；勾选单元格滚入视口时描边绘制一次（60ms 交错，减弱动态效果下禁用）。
- FAQ 手风琴：高度由 0 过渡至 auto、不透明度 0 至 1，260ms --ease-io；加号图标旋转 45 度化作关闭叉号。
- 页眉：全程吸顶，White/90% 叠加背景虚化与底部细线边框（不做首屏透明态——这是实用工具型页面）。
- 链接：.link-draw 在悬停与 focus-visible 时在 250ms 内从无到有绘出 1px currentColor 下划线。
- prefers-reduced-motion: reduce：禁用数字滚动（直接瞬时替换）、开关挤压、勾选描边与交错延迟；保留颜色、边框与阴影的悬停变化。在 index.css 中编写 CSS @media 并在组件中配合 Motion 的 useReducedMotion 实现。

## 视觉与图像风格
完全不使用照片——所有视觉元素均由代码绘制。首屏的 AppPanel 是一幅精炼的 SVG 产品界面示意（周视图排班条、班次色块、右侧统计栏与指针圆点），以细线灰描边搭配靛蓝与浅雾灰填充，严格呈现抽象 UI 几何感。勾选、破折号、滑块、开关、徽章与站点图标均以 SVG/CSS 实现。图标仅限 lucide-react，描边宽度 2。

## 品牌语气
直率且略带冷幽默，像一张真正尊重读者的定价页。数字实在，不写「为每支团队量身定制的灵活方案」这类空话，全页最多保留一处克制的冷笑话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/saas-pricing-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
