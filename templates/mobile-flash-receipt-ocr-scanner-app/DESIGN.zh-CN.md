---
name: "移动端极速票据 OCR 扫描报销应用"
name_en: "Mobile Flash Receipt OCR Scanner App"
rounded: "full"
colors:
  swiss_alabaster: "#F4F5F2"
  thermal_paper_white: "#FFFFFF"
  grid_hairline: "#E4E6E0"
  carbon_graphite: "#111315"
  optical_vermilion: "#E63B2E"
  ledger_cobalt: "#1D5BFF"
  verified_emerald: "#0F9D6E"
  slate_caption: "#646B73"
typography:
  swiss_display_headers_and_section_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  clean_workspace_ui_body_and_forms: { family: "Inter", weights: [400, 500, 600, 700] }
  receipt_thermal_lines_tax_figures_totals_ocr_json: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "桌面端 402px 展示视口内采用严谨的 4px 瑞士基线网格（<=640px 下 100vw 贴边全幅）：水平内边距 16px、卡片垂直间距 12px、底部导航与交互控件触控高度 >=44px。"
radius: "桌面端展示外框 28px、相机取景器模块 18px、账本卡片与操作按钮 12px、OCR 识别框与分类标签 6px、状态胶囊 999px。"
---

# 移动端极速票据 OCR 扫描报销应用 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瑞士雪花石** `#F4F5F2` — 桌面端展台画布与柔和凹陷面板底色
- **热敏纸白** `#FFFFFF` — 移动端应用外壳主表面与费用卡片底色
- **网格细线** `#E4E6E0` — 1px 建筑感分割线、卡片描边与图表底轨
- **碳黑石墨** `#111315` — 主文字、深色光学取景器机身与高对比胶囊
- **光学朱红** `#E63B2E` — OCR 激光扫描线、取景器四角准星、主闪拍按钮与合规提醒
- **账本钴蓝** `#1D5BFF` — 激活分类标签、环形图主扇区与选中态高亮
- **核验翠绿** `#0F9D6E` — OCR 置信度锁定徽章、合规通过标识与已提交印章
- **石板灰注** `#646B73` — 次级说明文字、相对时间戳与税率元信息

## 字体排版
- **瑞士感展示标题与区块标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **清爽工作台界面正文与表单** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **票据热敏行项、税额、总计与 OCR JSON** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：桌面端 402px 展示视口内采用严谨的 4px 瑞士基线网格（<=640px 下 100vw 贴边全幅）：水平内边距 16px、卡片垂直间距 12px、底部导航与交互控件触控高度 >=44px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创代码绘制 SVG 视觉，零外部请求：4 张锯齿边缘矢量热敏纸小票（含等宽行项与纸面折痕明暗）、取景器光学四角准星与 OCR 字段识别叠加层、带动态弧段的互动多扇区 SVG 周期预算环形图，以及七日支出速率柱状图。

## 形状与圆角
- 圆角规范：桌面端展示外框 28px、相机取景器模块 18px、账本卡片与操作按钮 12px、OCR 识别框与分类标签 6px、状态胶囊 999px。（规范档位：`full`）

## 动效语言
- 深色取景器内光学朱红激光线以 1.8s 平滑扫过票据预览（在 prefers-reduced-motion 下暂停）
- 点击闪拍扫描触发 180ms 瞬时白色快门闪光脉冲，并以 90ms 错峰依次点亮商户、税额与总计的 OCR 识别框
- 240ms cubic-bezier(0.22, 1, 0.36, 1) 标签页过渡与互动 SVG 环形图 stroke-dashoffset 流畅形变
- 提交报销批次时呈现利落的印章弹性落章动效（scale 1.18 -> 1，-4deg 倾角）

## 品牌语气
瑞士静谧工作台清晰感——利落的纸墨层级、等宽表格数字严谨度、光学扫描仪精度与零冗余视觉。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-flash-receipt-ocr-scanner-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
