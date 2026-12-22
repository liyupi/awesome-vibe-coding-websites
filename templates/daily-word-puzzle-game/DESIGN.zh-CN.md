---
name: "每日单词拼图游戏"
name_en: "Daily Word Puzzle Game"
colors:
  cream: "#FBF3E4"
  panel: "#FFFBF0"
  card: "#FFFFFF"
  line: "#E5D9C0"
  ink: "#241F16"
  soft_ink: "#6E6552"
  marigold: "#E8A33C"
  marigold_deep: "#C4842A"
  marigold_mist: "#F8E8CB"
  hit: "#E8A33C"
  near: "#F3D9A4"
  miss: "#D8CFBC"
  slate_ink: "#241F16"
  good: "#5E8C4A"
typography:
  display_wordmark_result_headings_big_answer_reveal_bricolage_grotesque: { family: "Bricolage Grotesque", weights: [400, 600] }
  text_and_ui_tiles_keys_stats_help_inter_tabular_numerals_for_stats: { family: "Inter", weights: [400, 500, 700] }
spacing: "8px 基准单位。外框最大宽 560px 居中；棋盘宽 350px（单格 62px、间距 8px；小屏自适应至 92vw，单格 min(62px, 16vw)）；虚拟键盘撑满外框宽度，按键高 40px、间距 6px。顶栏高 56px。字号层级：文字标 22px Bricolage 600；方格字母 Inter 700 26px 大写；按键字母 Inter 600 14px 大写；结算标题 24px Bricolage 600；统计数字 Inter 700 22px 等宽数字；正文与帮助 14.5px / 1.6；轻提示 13px。按钮高 44px、Inter 600 13.5px；主按钮金盏花底配板岩墨字，次按钮 1px 浅麦线描边。全局焦点态统一为 2px 金盏花外框、偏移 3px。"
radius: "方格与主按钮 12px；键盘按键 10px；面板与弹窗 8px；轻提示与状态胶囊 999px。"
---

# 每日单词拼图游戏 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **奶油纸** `#FBF3E4` — 页面底色——温暖晴朗的日光街机氛围。
- **暖面板** `#FFFBF0` — 结算面板、帮助弹窗底色。
- **卡片白** `#FFFFFF` — 未提交方格、键盘按键与轻提示背景。
- **浅麦线** `#E5D9C0` — 2px 方格与按键边框（面板用 1px）。
- **炭墨** `#241F16` — 未提交字母、标题与正文。
- **柔墨** `#6E6552` — 辅助提示、统计标签与示例轮换注释。
- **金盏花** `#E8A33C` — 唯一主强调色：命中方格、主按钮、本局胜出分布柱、焦点环与文字标圆点。
- **深金盏** `#C4842A` — 主按钮悬停与按压态。
- **浅金雾** `#F8E8CB` — 轻提示底色与选中态背景。
- **命中金** `#E8A33C` — 字母与位置全对的方格填充（与品牌强调色合一）。
- **错位杏** `#F3D9A4` — 字母存在但位置不对的方格填充：浅金盏底配 2px 可可色描边，避免与命中色混淆。
- **未中灰** `#D8CFBC` — 答案中不存在的字母方格底色与失效按键。
- **板岩墨** `#241F16` — 金盏花底面上的深色文字，保持整体暖意。
- **连胜绿** `#5E8C4A` — 连胜标记与已复制确认提示。

## 字体排版
- **展示体：文字标、结算标题、大号答案揭晓 —— Bricolage Grotesque** — Bricolage Grotesque（OFL），字重 400/600。请自托管字体文件。
- **正文与界面：方格、按键、统计与帮助 —— Inter；统计数据启用等宽数字** — Inter（OFL），字重 400/500/700。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。外框最大宽 560px 居中；棋盘宽 350px（单格 62px、间距 8px；小屏自适应至 92vw，单格 min(62px, 16vw)）；虚拟键盘撑满外框宽度，按键高 40px、间距 6px。顶栏高 56px。字号层级：文字标 22px Bricolage 600；方格字母 Inter 700 26px 大写；按键字母 Inter 600 14px 大写；结算标题 24px Bricolage 600；统计数字 Inter 700 22px 等宽数字；正文与帮助 14.5px / 1.6；轻提示 13px。按钮高 44px、Inter 600 13.5px；主按钮金盏花底配板岩墨字，次按钮 1px 浅麦线描边。全局焦点态统一为 2px 金盏花外框、偏移 3px。
- 圆角：方格与主按钮 12px；键盘按键 10px；面板与弹窗 8px；轻提示与状态胶囊 999px。

## 动效语言
- 缓动曲线：--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于翻牌；弹簧（stiffness 420，damping 26）用于结算面板。爽利如街机，毫不拖泥带水。
- 键入字母：每输入一个字母，方格轻弹一下（scale 0.9→1，90ms）。
- 方格翻转：该行五格依次翻转（每格间隔 110ms、单格 520ms，rotateX 0→90→0），在中点揭示状态色；按键随每格落定同步变色。
- 无效词抖动：整行左右 ±6px 往返三次，总时长 300ms 后归位。
- 通关雀跃：答对当行的五枚方格依次轻跳一次（translateY -8px，每格 80ms，依次错开）——克制的小喜悦，不撒彩纸。
- 结算面板（ResultPanel）：以弹簧动效在面板内滑出；分布柱体在 400ms 内自 0 展开、每柱间隔 40ms；胜出柱体呈金盏花填充。
- 帮助弹窗：遮罩 160ms 淡入，面板以弹簧动效由 scale 0.96→1 弹出。
- 轻提示（Toast）：上浮 6px、160ms 显现，2.2s 后自动消失。
- prefers-reduced-motion: reduce：状态直接切换（无翻转、无抖动位移、无跳动），柱状图直接呈最终宽度，面板仅淡入淡出，整款游戏保持完全可玩。在 index.css 中结合 CSS @media 与 Motion 的 useReducedMotion 双重落实。

## 视觉与图像风格
完全不使用图片：方格、按键、标签、分布图与网站图标全部由代码绘制。分享格式采用纯文本 Unicode 方框字符，绝不使用彩色方块 Emoji。图标仅使用 lucide-react，统一描边宽度 1.75。

## 品牌语气
暖调街机感——简短、友善、失利时带一点轻巧调侃；帮助弹窗里留一句冷幽默点睛。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/daily-word-puzzle-game · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
