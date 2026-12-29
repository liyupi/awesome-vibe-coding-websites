---
name: "全球薪酬、承包商结算与 EOR 合规 SaaS 官网"
name_en: "Global Payroll Contractor EOR SaaS"
rounded: "full"
colors:
  warm_alabaster_canvas: "#F8F6F1"
  pure_porcelain_surface: "#FFFFFF"
  luminous_cobalt: "#1E40AF"
  settlement_teal: "#0D9488"
  warm_amber_ochre: "#D97706"
  deep_midnight_ink: "#101828"
  warm_graphite_ink: "#475467"
  soft_sand_hairline: "#E4E0D8"
typography:
  warm_humanist_editorial_serif_for_hero_headline_section_titles_and_executive_pull_quotes: { family: "Fraunces", weights: [500, 600, 700] }
  crisp_modern_sans_serif_for_navigation_controls_feature_prose_and_faq: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_monospace_for_salaries_fx_rates_statutory_tax_percentages_and_settlement_timing: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "最大宽度 1320px 容器，桌面端 24px / 移动端 16px 外边距，利落 1px #E4E0D8 边框，首屏发薪模拟器后方辅以克制的径向柔光网格，桌面端 92px / 移动端 56px 疏朗纵向区块节奏，确保 1440px 与 390px 视口均实现 0px 横向溢出。"
radius: "温润人文柔和圆角：主展示卡片与发薪模拟器外框采用 16px，内部指标磁贴采用 12px，按钮与输入框采用 10px，通道徽章与国家芯片采用 999px 全圆角。"
---

# 全球薪酬、承包商结算与 EOR 合规 SaaS 官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖白石膏底** `#F8F6F1` — 温润人文主义主页面画布背景
- **纯瓷白表面** `#FFFFFF` — 抬升计算器卡片、发薪模拟器账本、定价卡片与模态弹窗表面
- **辉光钴蓝** `#1E40AF` — 金融科技品牌主强调色，用于主行动按钮、激活标签、税前薪资柱与信任标识
- **清算青绿** `#0D9488` — 发光第二强调色，用于已清算通道徽章、合规就绪度圆环与法定社保条
- **暖珀赭黄** `#D97706` — 温润人文第三强调色，用于汇损节省提示、法定福利计提及首屏光晕网格点缀
- **深夜墨黑** `#101828` — 主展示标题、加粗金额数字与高对比标签（满足 WCAG AAA）
- **暖石墨灰** `#475467` — 正文段落、辅助说明与表格描述（满足 WCAG AA）
- **柔砂细边** `#E4E0D8` — 1px 暖调结构卡片边框、表格行分隔线与控件描边

## 字体排版
- **首屏主标题、区块标题与高管引语使用的温润人文展示衬线体** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **导航、表单控件、功能说明与问答使用的利落现代无衬线体** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **薪资金额、汇率、法定税率与清算耗时使用的等宽数字字体** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：最大宽度 1320px 容器，桌面端 24px / 移动端 16px 外边距，利落 1px #E4E0D8 边框，首屏发薪模拟器后方辅以克制的径向柔光网格，桌面端 92px / 移动端 56px 疏朗纵向区块节奏，确保 1440px 与 390px 视口均实现 0px 横向溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码响应式内联 SVG 财务成本拆解图、合规就绪度圆环、全球支付通道走廊示意图、[BRAND] 几何地球标志与 Lucide 图标。零外部图片或 CDN 请求。

## 形状与圆角
- 圆角规范：温润人文柔和圆角：主展示卡片与发薪模拟器外框采用 16px，内部指标磁贴采用 12px，按钮与输入框采用 10px，通道徽章与国家芯片采用 999px 全圆角。（规范档位：`full`）

## 动效语言
- 首屏批量发薪模拟器内的逐行本地通道清算演进动画（选中行按约 320ms 阶梯依次从待清算 → 已锁汇 → 已到账推进并点亮翠绿对勾）
- 切换国家、拖动薪资滑块或切换雇佣模式时，SVG 堆叠成本条与环状图弧长以 280ms 缓出平滑插值过渡
- 三步全球人力运营面板标签切换与手风琴问答展开/收起保持利落 200ms 过渡
- 首屏金融科技模拟器背后铺设纯 CSS 径向柔光网格晕染，绝不引发布局偏移
- 完整尊重 prefers-reduced-motion：批量发薪模拟瞬时完成并关闭多余过渡动画

## 品牌语气
温润、可信赖、高管视角且数值透明——自信的现代金融科技质感，拒绝冰冷官僚腔与加密货币陈词滥调。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/global-payroll-contractor-eor-saas · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
