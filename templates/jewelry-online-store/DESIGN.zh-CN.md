---
name: "珠宝在线商店"
name_en: "Jewelry Online Store"
colors:
  ivory: "#F4EFE6"
  porcelain: "#FFFDF8"
  sand: "#E8DFD1"
  ink: "#211C19"
  taupe: "#6E6258"
  oxblood: "#6F1D2C"
  oxblood_dark: "#50131F"
  antique_gold: "#A17C43"
  rule: "#D8CCBC"
typography:
  display_for_the_text_wordmark_h1_h3_product_names_large_prices_and_engraving_preview: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  body_navigation_buttons_filters_forms_tables_captions_and_numeric_totals: { family: "Manrope", weights: [400, 500, 600, 700] }
spacing: "采用 8px 基准单位与居中 1360px 容器，左右内边距桌面 48px、平板 28px、移动 18px。区块上下内边距桌面 104–128px、平板 80px、移动 56–64px。使用 12 列网格与 24px 列间距。H1 为 Cormorant Garamond 500、clamp(48px, 6vw, 88px)、行高 0.96、字距 -0.025em；H2 clamp(36px, 4vw, 58px)、行高 1.02；H3 26–32px；正文 Manrope 400 16px/1.75、最大宽 62ch；导语 18px/1.7。眉标为 Manrope 700 11px 大写、字距 0.2em。按钮高 50px、左右内边距 24px，Manrope 700 12px 大写、字距 0.12em。输入框高度不低于 50px、字号 16px。所有交互元素配 2px 勃艮第红焦点外框（偏移 3px）。"
radius: "近乎方正的编辑风几何：按钮、输入框、卡片、图片、抽屉与弹窗使用 2px，大型编辑色带使用 0px，仅色板圆点、计数徽章与极小状态点使用 999px。避免悬浮圆角卡片仪表盘与厚重阴影。"
---

# 珠宝在线商店 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **象牙白** `#F4EFE6` — 页面主背景，与静物摄影负空间自然呼应。
- **瓷白** `#FFFDF8` — 卡片、表单、抽屉、弹窗与交替区块表面。
- **暖沙** `#E8DFD1` — 图片底槽、选中筛选背景与柔和区块带。
- **墨褐** `#211C19` — 主标题、正文、主图标与深色页脚背景。
- **灰褐** `#6E6258` — 辅助文本、元信息、图注与占位文案。
- **勃艮第红** `#6F1D2C` — 主按钮、激活控件、焦点环与精致编辑风强调色。
- **深勃艮第** `#50131F` — 按钮悬停与按压状态。
- **古董金** `#A17C43` — 仅用于装饰细线、金属色板与非文字点缀。
- **细线米灰** `#D8CCBC` — 极细边框、表格线、输入框描边与分隔线。

## 字体排版
- **用于文字徽标、H1–H3、商品名称、大号价格与刻字预览的展示字体** — Cormorant Garamond（OFL），字重 400/500/600。请自托管字体文件。
- **正文、导航、按钮、筛选器、表单、表格、图注与金额数字** — Manrope（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与圆角
- 间距：采用 8px 基准单位与居中 1360px 容器，左右内边距桌面 48px、平板 28px、移动 18px。区块上下内边距桌面 104–128px、平板 80px、移动 56–64px。使用 12 列网格与 24px 列间距。H1 为 Cormorant Garamond 500、clamp(48px, 6vw, 88px)、行高 0.96、字距 -0.025em；H2 clamp(36px, 4vw, 58px)、行高 1.02；H3 26–32px；正文 Manrope 400 16px/1.75、最大宽 62ch；导语 18px/1.7。眉标为 Manrope 700 11px 大写、字距 0.2em。按钮高 50px、左右内边距 24px，Manrope 700 12px 大写、字距 0.12em。输入框高度不低于 50px、字号 16px。所有交互元素配 2px 勃艮第红焦点外框（偏移 3px）。
- 圆角：近乎方正的编辑风几何：按钮、输入框、卡片、图片、抽屉与弹窗使用 2px，大型编辑色带使用 0px，仅色板圆点、计数徽章与极小状态点使用 999px。避免悬浮圆角卡片仪表盘与厚重阴影。

## 动效语言
- 使用 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)。主要区块在可见度达 15% 时以 Motion whileInView（viewport once）触发一次显现，从 opacity 0 与 translateY(16px) 在 650ms 内归位，同级错峰 70ms。
- 首屏主图从 scale 1.035 在 1600ms 内缓和落定至 1；主标题逐行上浮 18px、错峰 100ms。确保标题立即可读，切勿对字距做动画。
- 悬停商品卡片时，商品图在 450ms 内放大至 1.025，同时商品名称下方勾勒出一条精细的勃艮第红下划线。筛选切换使用 Motion layout 与 AnimatePresence（250–350ms）；结果计数淡入淡出切换，不延迟新结果呈现。
- 购物袋遮罩在 240ms 内淡入至 38%，抽屉在 360ms 内从 x 100% 滑入至 0。数量与总价变更在 180ms 内淡入淡出。指圈指南与灯箱弹窗在 220ms 内伴随 scale 0.985 → 1 淡入；启用焦点陷阱并支持 Escape 关闭。
- 画廊切图 220ms 淡入淡出，手风琴高度 260ms 过渡，结账步骤 280ms 淡入淡出伴随 12px 水平轻移，确认对勾在 450ms 内单次勾勒完成。
- 在 prefers-reduced-motion 下所有内容直接呈静止终态，移除图片缩放、入场显现、布局动画、滑动与对勾绘制；保留即时状态变化与纯色彩悬停反馈。

## 视觉与图像风格
使用专门为本模板生成的六张写实轻奢编辑风影棚摄影。每一帧共享温暖象牙洞石、深勃艮第真丝、古董金高光、左上方柔和定向光、细腻长影与中画幅微距质感。首饰本身保持通用无品牌：无签名、无知名注册商标款式、无清晰印记、无文字、无标志、无人物、人脸或手部入镜。采用 object-fit cover 与精准 object-position、2px 圆角且不加装饰阴影。首页首屏必须以大幅摄影画面为主角，切勿仅靠排版撑场。图标仅取自 lucide-react（线宽 1.5px）。favicon、色板、焦点态、进度线、指圈对照表、礼盒折纸示意图与确认对勾全部由代码绘制。

## 品牌语气
亲密、精准且笃定。使用凝练的感官表达与具体的工艺事实，避免浮夸最高级、紧迫感催促或陈旧的奢侈品套话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/jewelry-online-store · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
