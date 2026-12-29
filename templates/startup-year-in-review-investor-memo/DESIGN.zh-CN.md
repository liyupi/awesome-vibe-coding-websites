---
name: "创业公司年度投资人备忘录"
name_en: "Startup Year in Review Investor Memo"
rounded: "full"
colors:
  daylight_mist: "#F4F6FA"
  frosted_daylight: "#FFFFFF"
  alpine_slate_well: "#E9EEF6"
  deep_alpine_ink: "#0B1324"
  international_vermilion: "#E03A1E"
  precision_cobalt: "#1D4ED8"
  pine_ledger_emerald: "#0F766E"
  technical_slate: "#4B5972"
  hairline_grid_rule: "#D8E0EC"
typography:
  editorial_display: { family: "Instrument Serif", weights: [400] }
  swiss_grotesque_ui_body: { family: "IBM Plex Sans", weights: [400, 500, 600, 700] }
  financial_telemetry_mono: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "在 max-w-[1280px] 容器内遵循严格 12 列瑞士编辑网格，桌面端列间距 24px，移动端左右内边距 16px，区块纵向节奏 64px–88px，以 1px #D8E0EC 通栏细线与 2px #0B1324 章节顶栏分隔，确保 390px 移动端零横向溢出。"
radius: "精密建筑感圆角体系：主按钮与索引标签 2px，磨砂数据面板与输入槽 6px，仅分段式方案切换胶囊使用 999px。"
---

# 创业公司年度投资人备忘录 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **日光薄雾** `#F4F6FA` — 主页面画布，叠加细腻的 24px 瑞士建筑坐标网格线
- **日光磨砂** `#FFFFFF` — 半透明磨砂玻璃卡片（82% 不透明度，16px 背景模糊）及打印纯白纸面
- **阿尔卑斯岩灰槽** `#E9EEF6` — 下凹式分段控件轨道、表头底色与图表辅助区间带
- **深海阿尔卑斯墨** `#0B1324` — 主展示标题、瑞士 2px 结构顶线、正文内容与核心数据数值
- **国际朱红** `#E03A1E` — 瑞士编辑章节编号强调色、当前周期 ARR 曲线、激活态与效率基准线
- **精密钴蓝** `#1D4ED8` — 冲刺方案预测曲线、同期群热力图高密峰值色与交互焦点环
- **松针账簿绿** `#0F766E` — 周期同比正增长标签、NRR 扩容柱条与资本效率达标徽章
- **技术石板灰** `#4B5972` — 次级说明文字、坐标轴刻度与口径脚注（满足 WCAG AA 对比度）
- **极细网格线** `#D8E0EC` — 1px 瑞士分栏线、卡片描边与图表基线

## 字体排版
- **编辑展示衬线** — Instrument Serif（OFL），字重 400。请自托管字体文件。
- **瑞士无衬线界面与正文** — IBM Plex Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **财务遥测等宽体** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1280px] 容器内遵循严格 12 列瑞士编辑网格，桌面端列间距 24px，移动端左右内边距 16px，区块纵向节奏 64px–88px，以 1px #D8E0EC 通栏细线与 2px #0B1324 章节顶栏分隔，确保 390px 移动端零横向溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：零照片与外部图库位图。所有视觉锚点由高 DPI 内联 SVG 与 HTML Canvas 绘制：瑞士建筑坐标网格底纹、交互式双周期 ARR 曲线与 NRR 瀑布图、分级同期群热力图、定制矢量产品架构简图、手写 SVG 高管签名与几何部门印章徽记。

## 形状与圆角
- 圆角规范：精密建筑感圆角体系：主按钮与索引标签 2px，磨砂数据面板与输入槽 6px，仅分段式方案切换胶囊使用 999px。（规范档位：`full`）

## 动效语言
- 方案切换过渡：280ms cubic-bezier(0.22, 1, 0.36, 1) 平滑形变 SVG 折线坐标、等宽 KPI 数值与冲刺方案高亮层。
- 交互图表十字准线与提示卡：指针悬停即时追踪垂直瑞士标尺线，并伴随 140ms 淡入磨砂读数卡。
- 滚动阅读进度与显隐：顶部 2px 国际朱红进度线映射滚动深度；内容默认 100% 可见，辅以尊重 prefers-reduced-motion 的 240ms 轻微过渡。
- 微交互反馈：卡片悬停 150ms 细描边加深，致敬按钮与抽屉切换采用 180ms 清脆弹簧顿挫反馈。

## 品牌语气
沉稳克制、理性分析、瑞士编辑质感、坦诚务实，以可核验的运营数字而非营销空话建立信任。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/startup-year-in-review-investor-memo · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
