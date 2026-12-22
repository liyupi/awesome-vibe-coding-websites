---
name: "帮助中心知识库"
name_en: "Help Center Knowledge Base"
colors:
  warm_white: "#FBFAF7"
  panel: "#FFFFFF"
  line: "#E7E4DC"
  ink: "#1E2126"
  soft_ink: "#5D6167"
  trust_blue: "#2C55E0"
  blue_deep: "#1F40B4"
  blue_mist: "#EDF1FD"
  good: "#3E8E5A"
  warn: "#C24141"
typography:
  text_and_display_h1_h2_body_ui_figtree_friendly_grotesque: { family: "Figtree", weights: [400, 500, 600] }
  mono_kbd_shortcut_chips_slugs_in_breadcrumbs: { family: "IBM Plex Mono", weights: [400] }
spacing: "8px 基础单位。容器最大宽度 1160px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px；阅读正文列最大 720px。区块上下内边距桌面端 88px、1024px 以下 64px、640px 以下 48px。字号层级：首页搜索 H1 为 34px Figtree 600；文章页 H1 为 30px 600；文内 H2 为 20px 600 配 28px 上外边距；正文 16px / 1.7 墨灰黑；摘要 15px / 1.65 柔炭灰；眉标 12px 600 大写字距 0.14em 柔炭灰；面包屑 13px 柔炭灰。按钮高 46px，Figtree 600 14px，主按钮信赖蓝底白字，次按钮卡片白底配 1px 细线灰边框。输入框高 46px（搜索框 56px），卡片白底、1px 细线灰边框，聚焦为信赖蓝边框加 2px 偏移环。全局聚焦环：2px 信赖蓝外框、3px 偏移。"
radius: "卡片、输入框、按钮与投票区 8px；标签胶囊 999px。"
---

# 帮助中心知识库 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖纸白** `#FBFAF7` — 全站页面背景。
- **卡片白** `#FFFFFF` — 搜索结果卡片、分类卡片、表单与投票面板。
- **细线灰** `#E7E4DC` — 全站 1px 细线、边框、表格行与分隔线。
- **墨灰黑** `#1E2126` — 标题、正文与图标。
- **柔炭灰** `#5D6167` — 摘要、图注、面包屑与眉标。
- **信赖蓝** `#2C55E0` — 唯一强调色：链接、输入框聚焦环、激活胶囊、主按钮与分类图标。
- **深信赖蓝** `#1F40B4` — 悬停与按压态。
- **雾蓝浅底** `#EDF1FD` — 激活胶囊、悬停结果行与投票选中底色。
- **畅通绿** `#3E8E5A` — 成功提示、有用投票与留言确认。
- **警示红** `#C24141` — 仅用于表单校验错误。

## 字体排版
- **正文与展示：H1、H2、正文、界面——亲和无衬线 Figtree** — Figtree（OFL），字重 400/500/600。请自托管字体文件。
- **等宽：kbd 快捷键胶囊、面包屑中的 slug** — IBM Plex Mono（OFL），字重 400。请自托管字体文件。

## 间距与圆角
- 间距：8px 基础单位。容器最大宽度 1160px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px；阅读正文列最大 720px。区块上下内边距桌面端 88px、1024px 以下 64px、640px 以下 48px。字号层级：首页搜索 H1 为 34px Figtree 600；文章页 H1 为 30px 600；文内 H2 为 20px 600 配 28px 上外边距；正文 16px / 1.7 墨灰黑；摘要 15px / 1.65 柔炭灰；眉标 12px 600 大写字距 0.14em 柔炭灰；面包屑 13px 柔炭灰。按钮高 46px，Figtree 600 14px，主按钮信赖蓝底白字，次按钮卡片白底配 1px 细线灰边框。输入框高 46px（搜索框 56px），卡片白底、1px 细线灰边框，聚焦为信赖蓝边框加 2px 偏移环。全局聚焦环：2px 信赖蓝外框、3px 偏移。
- 圆角：卡片、输入框、按钮与投票区 8px；标签胶囊 999px。

## 动效语言
- 缓动曲线 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)。帮助中心应当如拉开纸质档案抽屉般安静利落。
- 首页搜索卡片载入时上移 12px（500ms）；分类卡片入场时以 60ms 错峰显现。
- InstantResults 结果面板以 160ms 淡入并下移 4px 落位；方向键激活行在 120ms 内柔和填充雾蓝浅底；推荐词胶囊悬停上浮 1px。
- 分类页文章行以 40ms 错峰显现；悬停文章行时标题转为信赖蓝，且一枚 16px 细线灰箭头在 160ms 内自左侧滑入。
- 文章页正文列载入时轻柔落位 8px；滚动时 TocRail 的激活圆点在 200ms 内沿小节标题滑动；锚点跳转为吸顶页眉预留偏移。
- VoteWidget 按钮图标点击时 1→1.15→1 轻弹（140ms）；感谢文案 200ms 交叉淡变。
- 联系表单提交时在 240ms 内交叉淡变为确认态；错误文案在 160ms 内淡入字段下方。
- 链接类 .link-draw 在悬停与 focus-visible 时于 240ms 内绘出 1px currentColor 下划线。
- prefers-reduced-motion: reduce 下关闭所有入场动画、滑动圆点与箭头滑动，一切元素静止就位且功能完整。同时在 index.css 中使用 CSS @media 并在组件中使用 Motion 的 useReducedMotion。

## 视觉与图像风格
不使用任何摄影图片、插画、人物或头像（文章署名统一为无头像的「[BRAND] 团队」）：视觉全靠排版、1px 细线以及置于雾蓝浅底上的 lucide 分类图标撑起。图标仅用 lucide-react，描边宽度 1.75。favicon 为代码绘制 SVG。

## 品牌语气
客服台般的温和实在：说人话、列清编号步骤，杜绝官方套话与推诿。每个分类至多带一句轻巧的幽默。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/help-center-knowledge-base · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
