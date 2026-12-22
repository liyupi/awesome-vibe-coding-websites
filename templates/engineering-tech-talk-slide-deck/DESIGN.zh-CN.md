---
name: "工程技术演讲幻灯片"
name_en: "Engineering Tech Talk Slide Deck"
colors:
  obsidian_stage: "#0B1016"
  terminal_surface: "#121A24"
  terminal_mint: "#34D399"
  electric_cyan: "#38BDF8"
  muted_slate: "#94A3B8"
  crisp_frost: "#F1F5F9"
  diff_rose: "#FB7185"
typography:
  display_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy: { family: "Inter", weights: [400, 500, 600] }
  code_diffs_telemetry_and_shortcuts: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "桌面端采用居中 16:9 暗色舞台（最大宽度 1320px，内边距 44px），搭配细腻 1px #1E293B 边框与 56px 底部状态栏。移动端（<768px）纵向堆叠各面板，代码块仅在其自有边框容器内横向滚动（全页零横向溢出）。"
radius: "代码窗口与遥测面板 10px、节点方框与开关 6px、键盘快捷键胶囊 999px。"
---

# 工程技术演讲幻灯片 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜石舞台** `#0B1016` — 主暗色演示画布底色
- **终端表面** `#121A24` — 抬升代码块、架构图面板与数据卡片表面
- **终端薄荷绿** `#34D399` — 新增代码行、吞吐量提升、健康节点与激活数据包流
- **电光青** `#38BDF8` — 主技术高亮色、批注徽章与激活架构阶段
- **柔和石板灰** `#94A3B8` — 次级元数据、代码注释与坐标轴标签
- **澄澈霜白** `#F1F5F9` — 高对比度标题与核心代码文本
- **差异玫瑰红** `#FB7185` — 删除代码行、性能瓶颈与延迟尖峰

## 字体排版
- **展示标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **正文说明** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **代码 Diff、遥测指标与快捷键** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：桌面端采用居中 16:9 暗色舞台（最大宽度 1320px，内边距 44px），搭配细腻 1px #1E293B 边框与 56px 底部状态栏。移动端（<768px）纵向堆叠各面板，代码块仅在其自有边框容器内横向滚动（全页零横向溢出）。
- 圆角：代码窗口与遥测面板 10px、节点方框与开关 6px、键盘快捷键胶囊 999px。

## 动效语言
- 干脆的 180ms 翻页过渡配以微幅水平位移；遵循 prefers-reduced-motion 时禁用动画。
- 第 4 页高亮管道路径上呈现流畅流动的 SVG 数据包光点动画。
- 代码 Diff 行级批注与基准测试负载切换配备灵敏的悬停/点击过渡。
- 所有内容默认立即可见，绝不设置 clip-path 显现陷阱。

## 视觉与图像风格
纯代码绘制技术图形：细腻点阵暗色画布、可交互 SVG 分布式管道拓扑图、p99 延迟与吞吐量 SVG 图表、终端风格代码窗口，以及问答页的确定性几何 SVG 二维码图案。

## 品牌语气
直截了当、技术严谨、坦诚务实、零水分的纯正工程师口吻。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/engineering-tech-talk-slide-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
