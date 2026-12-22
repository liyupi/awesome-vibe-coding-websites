---
name: "个人博客网站"
name_en: "Personal Blog Website"
colors:
  warm_paper: "#FBF8F1"
  paper_card: "#F3EDE0"
  editorial_ink: "#1B1B1B"
  muted_graphite: "#5A564E"
  tomato_accent: "#E5533D"
  sepia_paper: "#F3E8D2"
  night_ink: "#171717"
typography:
  editorial_display_essay_body: { family: "Newsreader", weights: [400, 500, 600, 700] }
  navigation_tags_controls: { family: "Inter", weights: [400, 500, 600] }
  code_blocks_issue_numbers: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "文学期刊排印韵律：64px 顶部导航栏集成阅读主题与字号控件、1080px 页面外壳宽度、68ch 最佳随笔阅读行宽，以及舒展的 48px–64px 纵向节奏。"
radius: "纸感标签与按钮采用 4px 微圆角；代码块框架、插图卡片与订阅盒采用 8px 圆角。"
---

# 个人博客网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖调纸白** `#FBF8F1` — 默认阅读画布底色
- **纸感卡片** `#F3EDE0` — 柔和交替的提示框、引文区与插图衬底
- **编辑墨黑** `#1B1B1B` — 主展示衬线标题与正文阅读文字
- **柔灰石墨** `#5A564E` — 图注、阅读时长、脚注与次级元数据
- **番茄红点缀** `#E5533D` — 阅读进度条、当前导航下划线、首字下沉装饰、标签胶囊与链接
- **复古棕纸** `#F3E8D2` — 复古棕阅读主题画布，配 #2E2418 墨色正文与 #C9442E 强调色
- **暗夜墨底** `#171717` — 暗色阅读主题画布，配 #EFECE6 浅色文字与 #FF6F59 强调色

## 字体排版
- **编辑展示标题与随笔正文** — Newsreader（OFL），字重 400/500/600/700。请自托管字体文件。
- **导航栏、标签与阅读控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **代码块与期号标识** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：文学期刊排印韵律：64px 顶部导航栏集成阅读主题与字号控件、1080px 页面外壳宽度、68ch 最佳随笔阅读行宽，以及舒展的 48px–64px 纵向节奏。
- 圆角：纸感标签与按钮采用 4px 微圆角；代码块框架、插图卡片与订阅盒采用 8px 圆角。

## 动效语言
- 随笔阅读页顶部固定 3px 番茄红滚动联动阅读进度条。
- 140ms 柔和悬停下划线与阅读主题切换过渡。
- 所有过渡动效严格遵循 prefers-reduced-motion。

## 视觉与图像风格
纯代码绘制的定制麻胶版画风格编辑 SVG 插图（呼应暖调纸白、编辑墨黑与番茄红点缀），分别描绘海岸夜班列车、手工线装压书机、黄铜袖珍指南针与极简终端工作台——每幅均配印刷套准十字标与编辑图注，让每一页都充满作者气韵与视觉质感。

## 品牌语气
深思熟虑、敏锐克制、脚踏实地的第一人称随笔风格，围绕手艺、小工具与慢旅行展开——绝不流于企业腔或标题党。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/personal-blog-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
