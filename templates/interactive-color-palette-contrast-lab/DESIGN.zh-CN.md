---
name: "交互式调色板对比度实验室"
name_en: "Interactive Color Palette Contrast Lab"
colors:
  swiss_paper: "#FAFAFA"
  panel_white: "#FFFFFF"
  ink_black: "#0A0A0C"
  neutral_hairline: "#E4E4E7"
  pass_emerald: "#059669"
  fail_rose: "#E11D48"
typography:
  studio_title_section_headers: { family: "Space Grotesk", weights: [500, 600, 700] }
  controls_ui_specimen_body_copy: { family: "Inter", weights: [400, 500, 600] }
  hex_codes_oklch_coordinates_wcag_ratios_code_export: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "利落的瑞士 8px 网格与紧凑顶栏，确保 11 阶色卡条、OKLCH 滑块与 WCAG 矩阵在 1440x900 桌面端首屏立即可见，并在 390x844 移动端清爽堆叠。"
radius: "矩阵单元格与代码块采用 4px 圆角，控件与工作室卡片采用 8px 圆角。"
---

# 交互式调色板对比度实验室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瑞士纸白** `#FAFAFA` — 避免偏色干扰的中性画廊画布
- **面板纯白** `#FFFFFF` — 带细线边框的利落工作室卡片
- **铅墨纯黑** `#0A0A0C` — 主标题、等宽对比度数值与强调边框
- **中性细线** `#E4E4E7` — 1px 网格线与矩阵分隔线
- **通过翠绿** `#059669` — WCAG AAA / AA 达标状态胶囊
- **未达标玫红** `#E11D48` — 低于阈值的 WCAG 未通过警告徽章

## 字体排版
- **工作室标题与区块主标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **控件标签与 UI 标本正文** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **Hex 色值、OKLCH 坐标、WCAG 对比度与导出代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：利落的瑞士 8px 网格与紧凑顶栏，确保 11 阶色卡条、OKLCH 滑块与 WCAG 矩阵在 1440x900 桌面端首屏立即可见，并在 390x844 移动端清爽堆叠。
- 圆角：矩阵单元格与代码块采用 4px 圆角，控件与工作室卡片采用 8px 圆角。

## 动效语言
- 拖动色相、色度与曲线滑块时，以 60fps 实时刷新色卡与对比度矩阵
- 每个色块与导出代码片段在点击复制到剪贴板时均给出利落的对勾确认反馈

## 视觉与图像风格
纯代码驱动的色彩科学可视化：交互式 11 阶 OKLCH 亮度/色度 SVG 曲线图、NxN WCAG 对比度矩阵，以及经 CVD 矩阵实时模拟的 UI 组件标本展示。零外部图片。

## 品牌语气
瑞士编辑风技术精密感——纯净克制的单色界面框架，让用户的实时色阶占据 100% 视觉焦点。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/interactive-color-palette-contrast-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
