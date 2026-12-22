---
name: "社交轮播封面图工作室"
name_en: "Social Carousel Cover Image Studio"
colors:
  studio_obsidian: "#0D0F14"
  inspector_slate: "#151922"
  stage_well: "#090B0F"
  studio_violet: "#7C3AED"
  mint_ready: "#10B981"
  hairline_chrome: "#242A36"
typography:
  studio_chrome_ui_and_clean_sans_artwork: { family: "Inter", weights: [400, 500, 600] }
  bold_display_artwork_headlines: { family: "Space Grotesk", weights: [600, 700] }
  editorial_paper_theme_serif_headlines: { family: "Newsreader", weights: [600] }
  dimensions_slide_counters_and_badges: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全视口高度的响应式创意工作台：56px 顶部工具栏、lg+ 断点下 360px 可滚动左侧检查器、宽阔居中的预览舞台配底部轮播胶片条；移动端（< 1024px）自动切换为上方画布预览、下方分标签编辑控件的堆叠布局，绝无横向溢出。"
radius: "利落的专业工具几何语言：主题色卡与预览容器采用 12px 圆角，输入框与工具栏按钮采用 8px 圆角。"
---

# 社交轮播封面图工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作室曜石黑** `#0D0F14` — 外围深色专业创作工具界面底色
- **检查器板岩灰** `#151922` — 左侧编辑面板、底部胶片缩略轨与顶部工具栏表面色
- **舞台暗井** `#090B0F` — 实时预览卡片后方的细腻点阵画板舞台
- **工作室电光紫** `#7C3AED` — 「导出 PNG」主按钮与当前激活工具高亮
- **就绪薄荷绿** `#10B981` — 导出成功状态反馈与安全边距参考线开关指示
- **细线边框灰** `#242A36` — 分隔工具栏、检查器与舞台的利落 1px 界面边框

## 字体排版
- **工作室工具界面与清爽无衬线画作文本** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **粗体展示型画作主标题** — Space Grotesk（OFL），字重 600/700。请自托管字体文件。
- **「编辑纸页」主题的衬线大标题** — Newsreader（OFL），字重 600。请自托管字体文件。
- **像素尺寸、轮播页码计数与标签徽章** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：全视口高度的响应式创意工作台：56px 顶部工具栏、lg+ 断点下 360px 可滚动左侧检查器、宽阔居中的预览舞台配底部轮播胶片条；移动端（< 1024px）自动切换为上方画布预览、下方分标签编辑控件的堆叠布局，绝无横向溢出。
- 圆角：利落的专业工具几何语言：主题色卡与预览容器采用 12px 圆角，输入框与工具栏按钮采用 8px 圆角。

## 动效语言
- 用户输入文案或切换主题/画幅比例时，画布零延迟实时重绘。
- 下载单张 2x PNG 或批量导出全部页面时弹出利落的轻提示反馈。

## 视觉与图像风格
100% 纯代码绘制的艺术主题，在实时 React 预览与 HTML5 Canvas 2D 导出器中像素级一致呈现（程序化瑞士网格、柔和曜石极光径向辉光、编辑纸页标尺排版、酸性粗野主义网点/粗边框、暖日落弥散渐变及极简单色画框）。

## 品牌语气
专注沉静、专业创作工具般的精密感、视觉表现力出众且操作毫不费力。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/social-carousel-cover-image-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
