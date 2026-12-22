---
name: "无人机服务公司网站"
name_en: "Drone Services Company Website"
colors:
  cloud: "#FFFFFF"
  skywash: "#F2F6F9"
  mist: "#E3ECF2"
  line: "#D3DEE6"
  sky: "#2F6DA8"
  ink: "#16242E"
  slate: "#4E6272"
  faint: "#8AA0AF"
  signal: "#F25C05"
  signal_deep: "#C94804"
  signal_tint: "#FDEADD"
typography:
  display_h1_clamp_40px_5vw_68px_line_height_1_04_letter_spacing_0_02em_weight_700_h2_clamp_30px_3_6vw_46px_weight_700_card_titles_22px_weight_600: { family: "Space Grotesk Variable", weights: [500, 600, 700] }
  text_body_16px_1_6_subheads_17_18px_nav_14px_buttons_15px_weight_600: { family: "Archivo Variable", weights: [400, 500, 600] }
  mono_telemetry_chips_deliverable_chips_section_labels_11_12px_letter_spacing_0_12em_uppercase_gallery_captions_form_labels: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "8px 基准。容器最大宽度 1200px，左右内边距 24px（640px 以下为 20px）。区块上下内边距桌面端 104px，移动端 72px。区块头部下方留白 48px。卡片内边距 24px；测绘滑块画框在容器内通宽。"
radius: "卡片与图卡 14px；标签 6px；输入框 8px；滑块画框 16px；主按钮与描边按钮为全胶囊圆角（999px）；画廊图砖 10px。"
---

# 无人机服务公司网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **云白** `#FFFFFF` — 界面主承载面：页眉、卡片、表单、页脚底色
- **晴空浅灰** `#F2F6F9` — 交替区块浅色背景
- **雾蓝灰** `#E3ECF2` — 标签底色、内嵌面板、输入框填充
- **细线灰** `#D3DEE6` — 1px 细线边框与分隔线
- **数据天蓝** `#2F6DA8` — 冷静数据蓝：白底链接、等高线着色基底与小型标记专用
- **深墨蓝** `#16242E` — 标题、滑块分割线、浅底主文字
- **石板灰蓝** `#4E6272` — 正文文案
- **淡岩灰** `#8AA0AF` — 图注、等宽标签、脚注
- **信号橙** `#F25C05` — 唯一强调色：行动按钮、滑块手柄、航点标记、激活态、实绩数字
- **深信号橙** `#C94804` — 悬停与按下状态
- **柔橙浅底** `#FDEADD` — 柔和橙色高亮、选中标签背景

## 字体排版
- **展示标题：H1 clamp(40px, 5vw, 68px) 行高 1.04 字距 -0.02em 字重 700；H2 clamp(30px, 3.6vw, 46px) 字重 700；卡片标题 22px 字重 600** — Space Grotesk Variable（OFL），字重 500/600/700。请自托管字体文件。
- **正文文本：正文 16px/1.6、副标题 17–18px、导航 14px、按钮 15px 字重 600** — Archivo Variable（OFL），字重 400/500/600。请自托管字体文件。
- **等宽字体：遥测标签、交付物标签、区块眉标（11–12px，字距 0.12em，大写）、画廊图注、表单标签** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准。容器最大宽度 1200px，左右内边距 24px（640px 以下为 20px）。区块上下内边距桌面端 104px，移动端 72px。区块头部下方留白 48px。卡片内边距 24px；测绘滑块画框在容器内通宽。
- 圆角：卡片与图卡 14px；标签 6px；输入框 8px；滑块画框 16px；主按钮与描边按钮为全胶囊圆角（999px）；画廊图砖 10px。

## 动效语言
- 首屏视差：在页面向下滚动前 120vh 过程中，背景航拍图向下平移自身高度的 0 -> 8%（rAF 驱动，仅操作 transform），遥测标签不透明度从 1 淡至 0.7；减弱动态效果下禁用。
- 测绘对比滑块：支持指针或键盘拖动，位置限定在 0–100；当画框首次有 50% 进入视口且尚未被操作过时，执行一次 1.6s 提示扫动（50 -> 62 -> 40 -> 50）；减弱动态效果下禁用。
- 滚动显现：上浮 20px、时长 0.6s、缓动 [0.22, 1, 0.36, 1]、仅触发一次，交错 0.06–0.1s。
- 卡片悬停：图片在 400ms 内缩放 1 -> 1.04，卡片上浮 3px；画廊图注中的项目名称出现信号橙下划线。
- prefers-reduced-motion：禁用视差、提示扫动与缩放；区块直接原地显现；滑块依然可正常拖拽（属直接操控）。

## 视觉与图像风格
六张专为本模板生成的航拍图，呈现同一家机构作品集的统一质感：每张均为约 120 米高空垂直俯拍（正射 nadir 视角），晴朗上午自然光，投影锐利统一，冷静自然影调——涵盖河口滩涂、光伏阵列、条带农田、森林湖岸、梯级矿坑与小型码头。画面中无人物、无清晰车牌、无标牌或可读文字。白色界面叠加其上；滑块中的测绘叠加层完全由代码绘制，非修图合成。

## 品牌语气
直白务实、注重可量化表达。使用短句、测绘专业术语（GSD、正射影像、等高线）与具体的虚构数据；不讲极限冒险口号，不谈空域法规，不浮夸吹捧。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/drone-services-company-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
