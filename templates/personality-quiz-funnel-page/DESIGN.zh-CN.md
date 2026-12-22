---
name: "性格测试引流落地页"
name_en: "Personality Quiz Funnel Page"
colors:
  paper: "#F5F0E6"
  ink: "#20231F"
  chalk: "#FFFDF7"
  coral: "#F28C78"
  lime: "#CBE47A"
  lilac: "#C8B9E8"
  teal: "#70B8A7"
  muted_ink: "#62665E"
typography:
  display_headlines_and_result_archetype_names: { family: "Fraunces Variable, self-hosted with @fontsource-variable/fraunces; optical sizing enabled", weights: [600, 700] }
  body_navigation_buttons_form_labels_and_small_metadata: { family: "DM Sans Variable, self-hosted with @fontsource-variable/dm-sans", weights: [400, 500, 600, 700] }
spacing: "采用 8px 基准网格。落地页各区块上下内边距在桌面端为 104px、移动端为 72px。内容区最大宽度 1240px，左右留白桌面端 40px、移动端 20px。首屏文案区最大宽度 610px。卡片内边距桌面端 28–36px、移动端 20–24px；按钮间距为 12px。"
radius: "主卡片与测试主舞台圆角为 24px，选项卡片与输入框为 16px，按钮与小标签为 999px。主卡片使用 2px 墨黑边框及 6px 6px 0 #20231F 硬偏移阴影；悬停上浮时阴影缩减至 3px 3px 0。"
---

# 性格测试引流落地页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纸白** `#F5F0E6` — 页面主背景与克制的留白空间
- **墨黑** `#20231F` — 标题、正文、描边边框与深色面板
- **粉笔白** `#FFFDF7` — 卡片表面、输入框以及墨黑面板上的文字
- **珊瑚红** `#F28C78` — 火花型点缀色、选中态与装饰圆环
- **青柠绿** `#CBE47A` — 主按钮底色、进度条填充与锚定型点缀色
- **丁香紫** `#C8B9E8` — 织网型卡片与报告预览点缀色
- **青碧绿** `#70B8A7` — 探路型点缀色与辅助图形
- **柔墨灰** `#62665E` — 次要说明文案与元信息

## 字体排版
- **展示标题与结果原型名称** — Fraunces Variable, self-hosted with @fontsource-variable/fraunces; optical sizing enabled（OFL），字重 600/700。请自托管字体文件。
- **正文、导航、按钮、表单标签与小号元信息** — DM Sans Variable, self-hosted with @fontsource-variable/dm-sans（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与圆角
- 间距：采用 8px 基准网格。落地页各区块上下内边距在桌面端为 104px、移动端为 72px。内容区最大宽度 1240px，左右留白桌面端 40px、移动端 20px。首屏文案区最大宽度 610px。卡片内边距桌面端 28–36px、移动端 20–24px；按钮间距为 12px。
- 圆角：主卡片与测试主舞台圆角为 24px，选项卡片与输入框为 16px，按钮与小标签为 999px。主卡片使用 2px 墨黑边框及 6px 6px 0 #20231F 硬偏移阴影；悬停上浮时阴影缩减至 3px 3px 0。

## 动效语言
- 落地页区块入场采用 500ms ease-out 过渡，透明度从 0 至 1、位移由 translateY(18px) 至 0，同网格内子项错开 70ms；当 IntersectionObserver 不可用时绝不可隐藏内容。
- 主按钮与选项卡片悬停上移 2px、按下回位，时长 160ms。选中答案后以青柠绿填充并显示勾选图标，随后自动进入下一题。
- 点击开始测试时，落地页与测试页在 280ms 内淡入淡出并伴随轻微滑动切换。每次作答后保持 240ms 选中态再切题；旧题向左移出 8px，新题从右侧 8px 滑入。
- 进度条与激活分段在 240ms 内平滑过渡宽度或颜色。计算过渡界面持续 1100ms 并轮换三条状态语；随后结果内容以 420ms 淡入并上浮 14px。
- 首屏装饰几何图形在 6 秒周期内上下漂浮不超过 8px，环形轨道标签以 24 秒周期缓慢旋转；在 prefers-reduced-motion 模式下两者均须关闭。
- 在 prefers-reduced-motion 模式下，移除入场显隐、漂浮、旋转、平滑滚动及位移变换；改用即时状态切换或不超过 80ms 的纯透明度过渡。

## 视觉与图像风格
不使用任何照片、AI 生成人像、外部插画或位图占位图。首屏视觉锚点是一组层次丰富的测试界面模拟卡片，结合原创 CSS/SVG 几何图形、选项卡片、进度条、纸纹方格底图及错位色块卡片。为四种原型各自设计可复用的原创 SVG 徽章：火花型为放射线条，锚定型为精密模块网格，织网型为交织圆环，探路型为蜿蜒等高路径。所有几何图形均保持抽象与通用。

## 品牌语气
温暖、敏锐、有活力且具体。使用鼓舞人心的直白语言，避免空泛的鸡汤式肯定。将测试结果视为灵活可变的创作模式，而非固定身份标签、诊断结论、优劣排名或科学测评。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/personality-quiz-funnel-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
