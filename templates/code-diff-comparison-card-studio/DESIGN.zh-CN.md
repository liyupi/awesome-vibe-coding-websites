---
name: "代码 Diff 对比卡片工作室"
name_en: "Code Diff Comparison Card Studio"
colors:
  proofing_desk_gray: "#F1F0EC"
  control_panel_white: "#FFFFFF"
  graphite_ink: "#13161B"
  added_diff_emerald: "#0F766E"
  removed_diff_coral: "#C83E2B"
  action_cobalt: "#1D4ED8"
typography:
  card_headline_window_title_studio_toolbar: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  inspector_labels_refactor_captions_preset_names: { family: "Inter", weights: [400, 500, 600] }
  syntax_highlighted_diff_code_lines_line_numbers_12_8_stats_px_dimensions: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "以 7 列实时 Diff 校样台为主角 + 5 列分标签 Before/After 代码与样式检查器，完整契合 1440x900 桌面端；在 390x844 移动端切换为清晰的纵向流式布局。"
radius: "利落的 8px 工作室面板与可自定义圆角的代码窗口。"
---

# 代码 Diff 对比卡片工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **校样台浅灰** `#F1F0EC` — 导出 Diff 卡片背后的中性工作室校样台底色
- **控制面板纯白** `#FFFFFF` — 顶部导出栏、右侧代码编辑栏与预设条
- **石墨深墨** `#13161B` — 利落标题、工具栏标签与建筑感细线
- **新增代码绿** `#0F766E` — 新增代码行 `+` 标记、正向差异胶囊与导出提示
- **删除代码红** `#C83E2B` — 删除代码行 `-` 标记与重构前强调色
- **主操作钴蓝** `#1D4ED8` — 主要「下载 2x PNG」按钮与激活布局开关

## 字体排版
- **卡片主标题、窗口标题与工作室工具栏** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **检查器标签、重构标注与预设名称** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **语法高亮 Diff 代码行、行号、`+12 -8` 统计与像素尺寸** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：以 7 列实时 Diff 校样台为主角 + 5 列分标签 Before/After 代码与样式检查器，完整契合 1440x900 桌面端；在 390x844 移动端切换为清晰的纵向流式布局。
- 圆角：利落的 8px 工作室面板与可自定义圆角的代码窗口。

## 动效语言
- 用户编辑 Before 或 After 代码框时，以 60fps 实时响应 LCS 差异重算
- 导出完成时弹出利落提示，标明精确的 2x 视网膜像素尺寸（`已保存 3200 × 1800 px PNG`）

## 视觉与图像风格
100% 确定性纯矢量 SVG / HTML5 Canvas 代码 Diff 卡片（零外部图片文件）。

## 品牌语气
瑞士排版美学与精密 IDE 校样台的结合——沉静的日光石底画布、锐利清晰的等宽 Diff 语法高亮、克制的祖母绿/珊瑚红变更底带，以及丝滑利落的导出体验。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/code-diff-comparison-card-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
