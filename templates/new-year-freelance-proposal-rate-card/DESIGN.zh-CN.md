---
name: "新年自由职业与工作室报价方案生成器"
name_en: "New Year Freelance Proposal Rate Card"
rounded: "full"
colors:
  warm_archival_paper: "#F6F1E7"
  bright_drafting_sheet: "#FFFDF8"
  warm_stone_well: "#EBE3D3"
  espresso_carbon_ink: "#181614"
  signal_terracotta: "#C84323"
  studio_forest_emerald: "#14634A"
  warm_graphite: "#5A534A"
  archival_hairline_rule: "#D6CCB9"
typography:
  editorial_display_serif: { family: "Newsreader", weights: [400, 500, 600] }
  swiss_ui_body_sans: { family: "DM Sans", weights: [400, 500, 600, 700] }
  tabular_rate_ledger_mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "在 max-w-[1260px] 容器内遵循严谨 12 列瑞士信笺网格，桌面端列间距 24px，移动端左右内边距 16px，区块纵向节奏 64px–84px，以 1px #D6CCB9 账页细线与 2px #181614 章节粗线分隔，确保 390px 移动端零横向溢出。"
radius: "纸面文具几何圆角：主按钮、账簿标签与模块复选框 2px，抬升制图卡片与滑出抽屉 6px，仅档期状态胶囊与分段节奏切换器使用 999px。"
---

# 新年自由职业与工作室报价方案生成器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **温润档案纸** `#F6F1E7` — 主棉纸质感画布底色，叠加细腻的 32px 制图账页细线
- **明净制图纸** `#FFFDF8` — 抬升态提案总账卡片、已选中服务模块卡片与打印纯白纸面
- **暖石凹槽** `#EBE3D3` — 分段控件轨道、未选档期底槽与辅助徽章背景
- **浓缩碳墨** `#181614` — Newsreader 主标题、2px 瑞士总账顶线、等宽价格数值与正文主墨色
- **信号陶红** `#C84323` — 激活服务模块强调色、选中冲刺节奏胶囊、主操作按钮与时间轴高亮节点
- **森林翠绿** `#14634A` — Q1 档期开放状态信标、多模块组合抵扣优惠徽章与已确认里程碑标记
- **暖调石墨** `#5A534A` — 次级交付说明、单价明细与口径注释（符合 WCAG AA 对比度）
- **档案极细线** `#D6CCB9` — 1px 瑞士账页边框、报价单分隔线与时间轴网格线

## 字体排版
- **编辑展示衬线** — Newsreader（OFL），字重 400/500/600。请自托管字体文件。
- **瑞士界面与正文无衬线** — DM Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **账簿报价等宽体** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1260px] 容器内遵循严谨 12 列瑞士信笺网格，桌面端列间距 24px，移动端左右内边距 16px，区块纵向节奏 64px–84px，以 1px #D6CCB9 账页细线与 2px #181614 章节粗线分隔，确保 390px 移动端零横向溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：零照片与外部图库素材。全部视觉核心均以高精内联 SVG 绘制：瑞士工作室几何徽标、实时动态 SVG 冲刺甘特图、精选案例库与抽屉中的 4 幅建筑/UI 标本图版、制图网格底纹以及手写风格主理人 SVG 签名与几何工作室印章。

## 形状与圆角
- 圆角规范：纸面文具几何圆角：主按钮、账簿标签与模块复选框 2px，抬升制图卡片与滑出抽屉 6px，仅档期状态胶囊与分段节奏切换器使用 999px。（规范档位：`full`）

## 动效语言
- 实时报价与排期联动：240ms cubic-bezier(0.22, 1, 0.36, 1) 平滑过渡 SVG 甘特图条宽、里程碑菱形坐标与高亮总额读数。
- 档期开放信标：Q1 开放圆点 2400ms 柔和翠绿脉冲呼吸环（prefers-reduced-motion 下自动静默）。
- 精选案例侧滑抽屉：260ms 自右侧平滑滑入并搭配暖墨遮罩与焦点锁定管理。
- 微交互反馈：模块勾选 150ms 陶红描边激活，交付清单 200ms 手风琴展开，导出或复制时弹出即时确认轻提示。

## 品牌语气
直接坦诚、手作工坊质感、沉着克制、财务高度透明且极度尊重客户时间。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/new-year-freelance-proposal-rate-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
