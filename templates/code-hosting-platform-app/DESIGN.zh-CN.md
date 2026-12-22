---
name: "代码托管平台应用"
name_en: "Code Hosting Platform App"
colors:
  midnight_ink: "#0D1321"
  deep_slate: "#141C2F"
  border_slate: "#25324D"
  crisp_mist: "#E6EDF7"
  muted_steel: "#8FA2C2"
  mint_signal: "#3DDC97"
  coral_alert: "#FF6B6B"
  amber_highlight: "#FFB547"
  light_canvas: "#F4F7FB"
typography:
  display_headings: { family: "Space Grotesk", weights: [600, 700] }
  body_ui_controls: { family: "Inter", weights: [400, 500, 600] }
  code_diffs_hashes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "紧凑的开发者工具信息密度：56px 粘性顶栏、1280px 最大宽度工作区容器、16px–20px 面板槽距、8px–12px 控件节奏、舒展的 20px 代码阅读内边距。"
radius: "按钮、输入框、徽章与文件行 6px；面板、代码框与弹窗 10px；状态胶囊与头像环 999px。"
---

# 代码托管平台应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **午夜墨蓝** `#0D1321` — 深色模式主页面画布
- **深板岩蓝** `#141C2F` — 卡片、面板、顶部导航栏与代码块背景
- **边框岩灰** `#25324D` — 1px 利落结构细线与 Diff 表格分隔线
- **清冽雾白** `#E6EDF7` — 深色模式主前景文字
- **沉静钢蓝** `#8FA2C2` — 次要标签、提交哈希、行号与元信息
- **薄荷信号绿** `#3DDC97` — Diff 新增行、开启态议题/PR、激活指示与热力图高活跃格（浅色模式下加深至 #0E8A58 以满足 AA 对比度）
- **珊瑚警示红** `#FF6B6B` — Diff 删除行、关闭/拒绝徽章与危险操作（浅色模式下加深至 #D63B3B）
- **琥珀高亮黄** `#FFB547` — 已星标状态、置顶徽章、评审警告与发布标签（浅色模式下加深至 #B8730B）
- **浅色画布** `#F4F7FB` — 浅色模式页面底色，搭配 #FFFFFF 浮层表面与 #0D1321 前景文字

## 字体排版
- **展示与标题** — Space Grotesk（OFL），字重 600/700。请自托管字体文件。
- **正文与界面控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **代码、Diff 与哈希值** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：紧凑的开发者工具信息密度：56px 粘性顶栏、1280px 最大宽度工作区容器、16px–20px 面板槽距、8px–12px 控件节奏、舒展的 20px 代码阅读内边距。
- 圆角：按钮、输入框、徽章与文件行 6px；面板、代码框与弹窗 10px；状态胶囊与头像环 999px。

## 动效语言
- 文件行、标签页与表态胶囊采用克制的 140ms 悬停过渡。
- 移动端文件树抽屉与命令搜索面板配备 180ms 顺滑滑入与遮罩淡入动画。
- 遵循 prefers-reduced-motion，关闭抽屉/弹窗滑动过渡与图表柱条入场动画。

## 视觉与图像风格
纯代码绘制的技术视觉元素：[BRAND] 定制几何 SVG 平台徽标、虚构贡献者的几何 SVG 头像徽章、清晰 Lucide 图标、定制 SVG 52 周贡献热力图、SVG 提交分支轨道图，以及 SVG 代码增删频率面积/柱状图。严禁外部照片或 emoji 图标。

## 品牌语气
干练、硬核、不杂乱，贴近真实系统工程团队的日常质感——具体扎实的提交信息、逼真的多语言源码文件，零空洞营销话术。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/code-hosting-platform-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
