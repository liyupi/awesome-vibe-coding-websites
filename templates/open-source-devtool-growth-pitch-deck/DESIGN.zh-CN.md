---
name: "开源 DevTool 增长路演 Deck"
name_en: "Open Source DevTool Growth Pitch Deck"
colors:
  drafting_paper: "#FAF8F2"
  crisp_terminal_sheet: "#FFFFFF"
  terminal_ink: "#111827"
  terminal_emerald: "#16A34A"
  runtime_violet: "#7C3AED"
  signal_amber: "#D97706"
  slate_rule: "#D6D3C9"
typography:
  swiss_editorial_slide_headlines_big_stats: { family: "Space Grotesk", weights: [500, 600, 700] }
  narrative_bullets_table_cells: { family: "Inter", weights: [400, 500, 600] }
  cli_commands_funnel_percentages_slide_index: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 桌面端采用视口居中 16:9 演示舞台（`aspect-video max-w-[1360px]`）；390x844 移动端提供清爽响应式舞台与滑动翻页控件。"
radius: "瑞士建筑感 6px 方框、利落 2px 锐角深色 1px 边框（`border-[#111827]/15`）与精致等宽代码胶囊。"
---

# 开源 DevTool 增长路演 Deck — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **制图暖白纸** `#FAF8F2` — 主瑞士编辑风浅色 16:9 幻灯片底面
- **纯净终端白** `#FFFFFF` — 浮起指标卡片、图表与对比矩阵底卡
- **终端炭墨** `#111827` — 高对比主标题、边框与嵌入式暗色 CLI 终端模块
- **终端翡翠绿** `#16A34A` — 开源增长主强调色、CLI 提示光标与进度条
- **运行时紫罗兰** `#7C3AED` — 商业企业云层级强调色与扩张柱体
- **信号琥珀** `#D97706` — 亮点徽章、回收期提示与转化拐点标签
- **岩灰细格线** `#D6D3C9` — 利落 1px 瑞士网格分割线

## 字体排版
- **瑞士编辑风幻灯片大标题与核心指标大数字** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **要点叙述与表格单元格** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **CLI 命令、漏斗百分比与页码索引** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端采用视口居中 16:9 演示舞台（`aspect-video max-w-[1360px]`）；390x844 移动端提供清爽响应式舞台与滑动翻页控件。
- 圆角：瑞士建筑感 6px 方框、利落 2px 锐角深色 1px 边框（`border-[#111827]/15`）与精致等宽代码胶囊。

## 动效语言
- 利落 220ms 水平切页过渡（在 `prefers-reduced-motion` 下瞬时切换）
- 投资人在第 4 页拖动 PLG 滑块时，SVG 比例漏斗宽度平滑变形

## 视觉与图像风格
100% 定制精密瑞士终端 SVG 图表：无 macOS 装饰条的 CLI 输出卡片、交互式比例 PLG 漏斗 SVG、开源核心与商业云边界示意图以及同期群扩张曲线。

## 品牌语气
工程级透明度——瑞士杂志排版清晰度、等宽字体精确感、零空洞商业黑话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/open-source-devtool-growth-pitch-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
