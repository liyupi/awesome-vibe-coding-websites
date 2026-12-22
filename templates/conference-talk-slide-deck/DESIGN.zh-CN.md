---
name: "会议演讲幻灯片"
name_en: "Conference Talk Slide Deck"
colors:
  stage: "#0C0D10"
  stage_2: "#131519"
  line: "#23262D"
  bone: "#F2EFE9"
  mist: "#8E939D"
  spotlight: "#E8B44A"
  spotlight_deep: "#C99633"
  spotlight_mist: "#2E2712"
  good: "#7FB069"
typography:
  display_title_statements_bullet_leads_bricolage_grotesque_big_and_warm: { family: "Bricolage Grotesque", weights: [400, 600] }
  text_and_ui_agenda_two_column_copy_notes_counters: { family: "Inter", weights: [400, 500, 600] }
  mono_code_key_hints_slide_numbers: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "幻灯片撑满整个视口（100dvh），桌面端左右内边距 72px、640px 以下 24px；每页内容垂直居中。舞台字号铁律：如果最后一排观众看不清，那就是字太小。封面主标题 clamp(56px, 9vw, 120px) Bricolage 600；金句页 clamp(44px, 7vw, 96px)；要点领起句 34px；议程条目 26px；双栏正文 20px / 1.65；代码 20px / 1.7；元信息与快捷键提示 13px 等宽/Inter。按钮高 40px，Inter 600 13px；幽灵按钮配 1px 舞台暗线边框。全站焦点环：2px 聚光灯金轮廓配 3px 偏移。"
radius: "代码面板与总览微缩卡采用 8px；快捷键提示胶囊与页码胶囊采用 999px。"
---

# 会议演讲幻灯片 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **舞台黑** `#0C0D10` — 整套幻灯片的全局画布底色。
- **次舞台黑** `#131519` — 代码面板、总览微缩卡片与备注抽屉底色。
- **舞台暗线** `#23262D` — 1px 极细分割线：进度条底轨、代码面板边框与抽屉顶边。
- **骨白** `#F2EFE9` — 幻灯片主文字——标题、要点与宣言金句。
- **柔灰雾** `#8E939D` — 元信息文字：页码计数、快捷键提示、辅助说明与演讲者备注。
- **聚光灯金** `#E8B44A` — 全站唯一暖色强调：进度条填充、当前选中框、快捷键提示胶囊、代码聚焦下划线与链接。
- **深聚光金** `#C99633` — 按钮按压态。
- **聚光暗底** `#2E2712` — 选中态总览卡片底色与代码关键字高亮底晕。
- **舒绿** `#7FB069` — 代码字符串高亮与尾页致谢圆点。

## 字体排版
- **展示字体：封面标题、金句宣言、要点领起句 — Bricolage Grotesque，硕大而富有温度** — Bricolage Grotesque（OFL），字重 400/600。请自托管字体文件。
- **正文与界面字体：议程、双栏正文、演讲备注、页码计数** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **等宽字体：代码片段、快捷键提示、页码编号** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：幻灯片撑满整个视口（100dvh），桌面端左右内边距 72px、640px 以下 24px；每页内容垂直居中。舞台字号铁律：如果最后一排观众看不清，那就是字太小。封面主标题 clamp(56px, 9vw, 120px) Bricolage 600；金句页 clamp(44px, 7vw, 96px)；要点领起句 34px；议程条目 26px；双栏正文 20px / 1.65；代码 20px / 1.7；元信息与快捷键提示 13px 等宽/Inter。按钮高 40px，Inter 600 13px；幽灵按钮配 1px 舞台暗线边框。全站焦点环：2px 聚光灯金轮廓配 3px 偏移。
- 圆角：代码面板与总览微缩卡采用 8px；快捷键提示胶囊与页码胶囊采用 999px。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1)。投影仪级克制从容：每次操作只做一处明确位移。
- 翻页过渡按上述规范执行：原地淡入 320ms；要点行与议程行在单页入场时以 60ms 错峰显现；金句页关键词下方一次性绘出下划线（400ms）。
- 代码行聚焦：聚光灯金下划线以 160ms ease 在行间移动；非聚焦行在 180ms 内柔暗。
- 总览网格：遮罩 160ms 淡入；微缩卡片以 30ms 错峰上浮 8px；选中环以 160ms ease 平滑移动。
- 备注抽屉：200ms 向上滑出；按 Escape 反向收起。
- 顶部进度条：填充宽度随页码索引以 260ms ease 伸展；页码数字切换时交叉淡化。
- prefers-reduced-motion: reduce —— 瞬间切页、关闭错峰延迟、取消选中环缓动（即时跳变）、关闭下划线自绘；确保全部内容清晰可读且完整可用。在 index.css 中使用 CSS @media 并结合 Motion 的 useReducedMotion 实现。

## 视觉与图像风格
零图片设计：整套幻灯片完全以纯黑舞台上的凌厉字体与聚光灯金点缀构筑；代码语法配色严格取自调色板（字符串为舒绿、关键字带聚光暗底晕染、数字为亮雾灰、注释为暗雾灰）。图标仅限 lucide-react，描边宽度 1.75。favicon 为手绘 SVG。严禁照片、商标或赞助商横幅。

## 品牌语气
舞台级自信从容：短句有力，每一句掷地有声的论断都在下一页得到印证。每三页自然埋入一个冷幽默笑点。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/conference-talk-slide-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
