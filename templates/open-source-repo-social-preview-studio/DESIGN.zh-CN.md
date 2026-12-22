---
name: "开源仓库社交预览图工作室"
name_en: "Open Source Repo Social Preview Studio"
colors:
  studio_slate: "#0D1017"
  inspector_panel: "#151923"
  terminal_emerald: "#10B981"
  swiss_vermilion: "#E63946"
  midnight_violet: "#8B5CF6"
  export_cobalt: "#2563EB"
  paper_monograph: "#F7F4EC"
  studio_chalk: "#F8FAFC"
typography:
  repository_display_title_studio_header: { family: "Space Grotesk", weights: [500, 600, 700] }
  taglines_inspector_controls: { family: "Inter", weights: [400, 500, 600] }
  owner_slug_prefix_cli_install_pill_stat_counters: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 桌面端采用利落的工作室分栏：54px 顶部导出栏 + 390px 可滚动左侧检查器 + 宽敞居中的 2:1 实时预览舞台（下方配可切换的社交链接展开模拟卡片）；390x844 移动端采用预览优先的纵向堆叠布局。"
radius: "利落的 12px Open Graph 外框预览卡片圆角、6px CLI 安装胶囊圆角以及 8px 主题预设瓦片圆角。"
---

# 开源仓库社交预览图工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作室岩板黑** `#0D1017` — 深色工作室画布框架，突出 1280x640 横幅主体
- **检查器面板灰** `#151923` — 左侧配置边栏与顶部工具栏底色
- **终端翡翠绿** `#10B981` — 矩阵终端主题的主辉光色与活跃状态徽章
- **瑞士朱砂红** `#E63946` — 瑞士网格主题标志性红色强调
- **午夜紫罗兰** `#8B5CF6` — 全息午夜主题强调色与徽标高光
- **导出钴蓝** `#2563EB` — 主「导出 2x PNG」操作按钮色
- **专著暖纸白** `#F7F4EC` — 暖纸专著浅色横幅主题画布底色
- **工作室粉白** `#F8FAFC` — 高对比度工作室界面文字

## 字体排版
- **仓库主视觉标题与工作室顶栏标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **项目简介与检查器控件文案** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **组织/仓库前缀、CLI 安装胶囊与统计计数器** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端采用利落的工作室分栏：54px 顶部导出栏 + 390px 可滚动左侧检查器 + 宽敞居中的 2:1 实时预览舞台（下方配可切换的社交链接展开模拟卡片）；390x844 移动端采用预览优先的纵向堆叠布局。
- 圆角：利落的 12px Open Graph 外框预览卡片圆角、6px CLI 安装胶囊圆角以及 8px 主题预设瓦片圆角。

## 动效语言
- 每次按键输入、点击几何徽标或切换主题时，画布预览即时零延迟刷新
- 在「纯净 2:1 舞台视图」与「社交链接展开情境视图」之间切换时呈现干脆利落的过渡动画

## 视觉与图像风格
100% 锐利矢量 Open Graph 卡片图形，内置 8 款可选几何 SVG 徽标（六角内核、脉冲波纹、棱镜立方、终端提示符、护盾节点、轨道圆环、晶格网格、闪电印记），在 React 与 HTML5 Canvas 中实现像素级一致绘制。

## 品牌语气
开发者匠心精密感——锐利克制的字体排版、充裕的呼吸留白与即点即得的视网膜级导出体验。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/open-source-repo-social-preview-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
