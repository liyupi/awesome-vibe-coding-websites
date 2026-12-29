---
name: "AI 语音配音云端 SaaS 官网"
name_en: "AI Voice Dubbing Cloud SaaS Website"
rounded: "full"
colors:
  warm_alabaster: "#FAF6F0"
  studio_parchment: "#F1E8DC"
  crisp_ivory: "#FFFDF9"
  espresso_ink: "#1F1815"
  umber_slate: "#5B4C43"
  warm_sand_rule: "#DFD2C3"
  studio_vermilion: "#D94E28"
  acoustic_cobalt: "#1D5299"
  warm_ochre: "#C9851E"
typography:
  display_serif_headings: { family: "Fraunces", weights: [500, 600, 700] }
  ui_and_body_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  timecodes_telemetry_and_sdk_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "最大容器宽度 1240px，390px 移动端水平内边距 20px、桌面端 32px；主要区块间保持 88px–112px 舒展纵向节奏，卡片内边距 24px，搭配利落的 1px #DFD2C3 分割线。"
radius: "外层工作室面板与 Bento 卡片 16px，内部音轨槽与输入框 12px，胶囊按钮与语种筛选标签 9999px，等宽快捷键角标 6px。"
---

# AI 语音配音云端 SaaS 官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖雪花石膏** `#FAF6F0` — 主页面背景色，呈现温润的编辑纸张质感
- **工作室羊皮纸** `#F1E8DC` — 次级分栏背景与调音台托盘底色
- **清透象牙白** `#FFFDF9` — 浮层交互卡片与配音控台面板表面色
- **浓缩深咖墨** `#1F1815` — 主展示标题、激活标签与高对比度正文文字
- **暖褐岩灰** `#5B4C43` — 次级说明段落、技术参数与轻量注释文字
- **暖砂细线** `#DFD2C3` — 1px 建筑感分割线、音轨分隔线与卡片边框
- **录音棚朱红** `#D94E28` — 首屏主强调色：主 CTA 填充、录音指示灯、实时播放头与源声波曲线
- **声学钴蓝** `#1D5299` — 首屏辅强调色：译制谐波音轨条、激活语种胶囊与口型同步遥测标识
- **暖赭石金** `#C9851E` — 共振峰能量峰值高亮、韵律标记与成本节省提示

## 字体排版
- **展示型衬线标题** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **界面与正文内容** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **时间码、声学遥测与 SDK 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：最大容器宽度 1240px，390px 移动端水平内边距 20px、桌面端 32px；主要区块间保持 88px–112px 舒展纵向节奏，卡片内边距 24px，搭配利落的 1px #DFD2C3 分割线。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的工作室视觉元素：实时 HTML Canvas 双通道波形示波器、定制 SVG 口型发声指示器、矢量声学底噪频谱图、极简几何安全认证印章，以及温暖双色调矢量编辑风人物肖像徽章，零外部图片与摄影图。

## 形状与圆角
- 圆角规范：外层工作室面板与 Bento 卡片 16px，内部音轨槽与输入框 12px，胶囊按钮与语种筛选标签 9999px，等宽快捷键角标 6px。（规范档位：`full`）

## 动效语言
- Web Audio 播放期间，首屏 Canvas 波形示波器以 60fps 平滑跳动；暂停闲置时呈现柔和的呼吸驻波。
- 声线角色胶囊、走带控制按钮与音轨静音开关具备 160ms 物理弹性按压反馈（scale 0.98）。
- 时间码在音素块间移动时，播放头拖拽流畅跟手，SVG 口型视素轮廓在 120ms ease-out 内平滑变形。
- 能力卡片悬停时呈现克制的 translateY(8px) 位移与边框加深；所有区块默认 opacity: 1 直接可见，绝不使用滚动隐藏陷阱。

## 品牌语气
温暖、清晰、富有触感的编辑出版与模拟母带控台质感——沉稳专业，避免冰冷刻板的传统企业软件气息。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ai-voice-dubbing-cloud-saas-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
