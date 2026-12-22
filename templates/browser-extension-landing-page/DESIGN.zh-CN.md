---
name: "浏览器扩展落地页"
name_en: "Browser Extension Landing Page"
colors:
  graphite: "#15171C"
  panel: "#1D2026"
  panel_2: "#242830"
  line: "#2E333C"
  paper: "#F1ECE1"
  mist: "#9BA1AC"
  amber: "#E2A13C"
  amber_deep: "#C4842A"
  amber_mist: "#3A2E1B"
  ink: "#191510"
  good: "#7FB069"
typography:
  display_h1_h2_review_quotes_newsreader_warm_editorial_serif: { family: "Newsreader", weights: [400, 600] }
  text_and_ui_body_buttons_forms_captions_mockup_ui: { family: "Inter", weights: [400, 500, 600] }
  mono_shortcut_keys_the_url_pill_small_labels_in_the_mockup: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "以 8px 为基础单位。容器最大宽度 1180px 并居中，侧边内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 100px、1024px 以下 76px、640px 以下 60px。字阶规范：H1 clamp(40px, 5.4vw, 66px) Newsreader 600、行高 1.06；H2 clamp(26px, 3.5vw, 42px) Newsreader 600；特性标题 Inter 600 17px；导语 Inter 400 17.5px / 1.65 暖纸白 90% 透明度；正文 15.5px / 1.7；眉标 Inter 600 12px 大写、字距 0.16em 雾银灰；图注 13px 雾银灰；等宽标签 JetBrains Mono 400 12.5px。按钮：高 50px，Inter 600 14px；主按钮琥珀金填充配深墨文字，次按钮 1px 细线灰边框配暖纸白文字。全局聚焦样式：2px 琥珀金外框，偏移 3px。"
radius: "卡片、面板与按钮 10px；胶囊与步骤圆点 999px；浏览器模型窗口 14px。"
---

# 浏览器扩展落地页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **石墨深灰** `#15171C` — 全局页面背景色。
- **面板深灰** `#1D2026` — 卡片、浏览器模型顶栏与 FAQ 行背景。
- **抬升炭灰** `#242830` — 悬停填充、抬升面板与地址栏胶囊底色。
- **细线灰** `#2E333C` — 1px 分割细线、卡片边框、占位文本条与输入框边框。
- **暖纸白** `#F1ECE1` — 主文字、弹出面板卡片、净化后正文条与标题色。
- **雾银灰** `#9BA1AC` — 次级文字、图注、眉标与占位文本条。
- **琥珀金** `#E2A13C` — 唯一强调色：扩展图标、主按钮、当前步骤圆点、开关控件、聚焦光环与星级图标。
- **深琥珀** `#C4842A` — 主按钮的悬停与按压态。
- **琥珀暗雾** `#3A2E1B` — 标签底色、选中态背景与浅染色面板。
- **深墨** `#191510` — 暖纸白或琥珀金填充上的文字色。
- **安心绿** `#7FB069` — 权限勾选、完成态与隐私确认对勾。

## 字体排版
- **展示字体：H1、H2、用户评价引语 —— Newsreader，温润的杂志编辑衬线体** — Newsreader（OFL），字重 400/600。请自托管字体文件。
- **正文与界面：正文、按钮、表单、图注、模型界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **等宽字体：快捷键、地址栏胶囊、模型内小标签** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：以 8px 为基础单位。容器最大宽度 1180px 并居中，侧边内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 100px、1024px 以下 76px、640px 以下 60px。字阶规范：H1 clamp(40px, 5.4vw, 66px) Newsreader 600、行高 1.06；H2 clamp(26px, 3.5vw, 42px) Newsreader 600；特性标题 Inter 600 17px；导语 Inter 400 17.5px / 1.65 暖纸白 90% 透明度；正文 15.5px / 1.7；眉标 Inter 600 12px 大写、字距 0.16em 雾银灰；图注 13px 雾银灰；等宽标签 JetBrains Mono 400 12.5px。按钮：高 50px，Inter 600 14px；主按钮琥珀金填充配深墨文字，次按钮 1px 细线灰边框配暖纸白文字。全局聚焦样式：2px 琥珀金外框，偏移 3px。
- 圆角：卡片、面板与按钮 10px；胶囊与步骤圆点 999px；浏览器模型窗口 14px。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于入场显现；弹簧参数（stiffness: 260, damping: 24）用于扩展弹出面板，稳健如工坊器物。
- 显现：由 <Reveal> 包裹的区块从 opacity: 0、translateY(14px) 起步，进入视口 15% 时经 700ms --ease-out 落位（Motion whileInView 单次触发），同级元素交错 70ms。
- 浏览器模型脚本演示按「初始化配置」循环运行（每步 2.6s，悬停/聚焦暂停，点击圆点跳转）；在 prefers-reduced-motion 下停驻于完成态第 3 步且所有控件仍可操作。
- 首屏：浏览器模型自 translateY(20px) scale(0.98) 入场；H1 逐行上升；快捷键帽以 40ms 交错轻弹入场。
- 步骤条：激活步骤行左侧点亮琥珀金竖条，图标由雾银灰切换为琥珀金；状态变化以 200ms 交叉淡入淡出。
- 隐私区块：四条承诺的安心绿对勾在首次可见时以 90ms 交错绘制 SVG 描边。
- 评价区块：卡片以 70ms 交错显现；五颗琥珀星以 40ms 间隔逐颗填色。
- 安装按钮：主按钮在悬停时浮现顶部 1px 琥珀金细亮边；版本标签始终静止不位移。
- FAQ：问答行 240ms 展开收起，加号图标旋转变为叉号。
- 链接：.link-draw 在悬停与 focus-visible 时于 260ms 内绘制出 1px currentColor 下划线。
- prefers-reduced-motion: reduce — 演示固定在完成态，关闭对勾描边绘制、关闭逐颗点星（直接呈琥珀色静态）、关闭弹窗弹簧（静态展开）；保留色彩与边框悬停效果。结合 index.css 的 @media 与 Motion 的 useReducedMotion 实现。

## 视觉与图像风格
全站不使用任何照片。所有视觉元素均由代码绘制：浏览器窗口与顶栏、虚拟文章页（仅用占位条，绝无可读段落）、广告占位块、弹出面板、步骤图标、星级行与站点图标。严禁任何浏览器厂商标识（不得出现 Chrome/Firefox/Edge/Safari 名称、Logo 或商店徽章）——安装按钮统一使用 lucide 图标与「安装至你的浏览器」文案通用绘制。图标仅使用 lucide-react，描边宽度 1.75。

## 品牌语气
工坊式的坦诚直白：讲清它做什么、接触什么、绝不碰什么，再附上一句关于权限的冷幽默。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/browser-extension-landing-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
