---
name: "团队 Wiki 工作区应用"
name_en: "Team Wiki Workspace App"
colors:
  soft_white: "#FAF9F6"
  warm_sidebar: "#F2EFE9"
  charcoal_ink: "#2B2B2B"
  tangerine_accent: "#FF7A2F"
  pastel_sage: "#D8F3DC"
  pastel_sky: "#DBEAFE"
  pastel_lavender: "#EDE9FE"
  pastel_butter: "#FEF3C7"
typography:
  page_titles_headings: { family: "Plus Jakarta Sans", weights: [600, 700, 800] }
  editor_body_sidebar: { family: "Inter", weights: [400, 500, 600] }
  code_blocks_shortcuts: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "均衡的工作区比例：264px 可折叠左侧边栏、52px 吸顶面包屑/操作栏、820px 居中文档画布（遇到内嵌数据库时自然舒展至 960px）。"
radius: "侧边栏条目、块级控件与按钮使用 6px；封面横幅、提示块、数据库外框与斜杠命令菜单使用 10px。"
---

# 团队 Wiki 工作区应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **柔白纸面** `#FAF9F6` — 浅色模式主文档画布背景
- **暖米侧边栏** `#F2EFE9` — 左侧页面树导航栏、面包屑顶栏与数据库表头表面
- **炭灰墨色** `#2B2B2B` — 主正文、标题与深色模式浮起表面（深色画布底色 #1E1E1E）
- **橘红强调** `#FF7A2F` — 当前激活页面指示、主按钮、拖拽落点参考线与斜杠菜单高亮
- **淡鼠尾草绿** `#D8F3DC` — 「已完成」状态胶囊与「已发布」标签（文字墨色 #1B4332）
- **淡晴空蓝** `#DBEAFE` — 「进行中」状态胶囊与「研发」标签（文字墨色 #1E3A8A）
- **淡薰衣草紫** `#EDE9FE` — 「设计评审」状态胶囊与「系统」标签（文字墨色 #4C1D95）
- **淡黄油暖黄** `#FEF3C7` — 「已规划」状态胶囊与提示块背景（文字墨色 #78350F）

## 字体排版
- **页面标题与各级标题** — Plus Jakarta Sans（OFL），字重 600/700/800。请自托管字体文件。
- **编辑器正文与侧边栏** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **代码块与快捷键** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：均衡的工作区比例：264px 可折叠左侧边栏、52px 吸顶面包屑/操作栏、820px 居中文档画布（遇到内嵌数据库时自然舒展至 960px）。
- 圆角：侧边栏条目、块级控件与按钮使用 6px；封面横幅、提示块、数据库外框与斜杠命令菜单使用 10px。

## 动效语言
- 块拖拽手柄与页面操作按钮呈现利落的 140ms 悬停渐显。
- 折叠块、侧边栏树形目录与 Cmd+K 搜索浮层采用顺滑的 160ms 展开/收起过渡。
- 所有过渡动画均严格尊重 prefers-reduced-motion。

## 视觉与图像风格
定制几何建筑感 SVG 封面横幅（橘红与炭灰工作室孔版印刷色带、网格地形线与包豪斯几何图形）搭配 Lucide 页面图标——绝不使用 Emoji 图标或空白单调页眉。

## 品牌语气
温润、井然有序、极具工作室匠心的清晰质感——聚焦具体交付物、负责人与迭代里程碑，零空洞企业黑话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/team-wiki-workspace-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
