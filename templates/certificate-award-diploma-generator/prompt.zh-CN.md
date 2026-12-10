> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 证书颁发文凭生成器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个简洁的离线证书与课程文凭视觉素材工作室，配备分屏实时编辑器、4 个博物馆级编辑主题、浮雕矢量印章与书法签名样式、批量毕业生姓名切换器、localStorage 保存的模板、真正的 2x 高 DPI HTML5 Canvas PNG 导出，以及全出血横向 @media print PDF 导出。

- 受众：队列课程讲师、工作坊主办方、设计学校和技术社区，无需外部 SaaS 水印即可颁发高工艺结业证书。
- 目标：让设计、为一批毕业生个性化定制，以及导出清晰的 2x PNG 或 PDF 证书变得轻松且完全离线。
- 基调：永恒的仪式印刷工艺——克制的排版、比例精细的边框，以及清晰的演播室控件。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/ibm-plex-mono（OFL-1.1）
- 构建：`npm run build` → `dist` 中的静态文件。无后端、无服务器代码、无外部 API。
- 安装：
  - npm install

## 变量
- [ACADEMY_NAME] — 颁发学校或公会（默认：“Meridian Design Academy”）。虚构的学院或工作坊主办方名称
- [RECIPIENT_NAME] — 默认收件人姓名（默认：“Soraia Mendes”）。显示在文凭上的虚构毕业生姓名
- [COURSE_TITLE] — 项目或奖项名称（默认：“Interactive Typography & Motion Systems”）。课程或荣誉名称
- [INSTRUCTOR_NAME] — 签署人讲师（默认：“Julian Mercer, Program Director”）。矢量签名线下方的姓名
- [COHORT_LABEL] — 届别或荣誉徽章（默认：“Autumn Cohort · With Distinction”）。不标注日期的期号标签（不含年份）
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/certificate-award-diploma-generator（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

## 设计
### 颜色
- studio-charcoal `#14161A` — 深色工作室工具栏，框住明亮的纸张文凭
- panel-stone `#1C1F26` — 左侧紧凑编辑器控件表面
- ivory-vellum `#FAF6EE` — 默认经典象牙白玑镂纹文凭纸张
- diploma-ink `#1A1917` — 浅色证书主题上的主衬线字体排版
- antique-gold `#B89047` — 压印徽章印章、双边框与烫金点缀
- navy-folio `#102136` — 午夜海军蓝烫金备选证书主题

### 字体排版
- 收件人显示姓名、文凭标题与学院刊头：Cormorant Garamond（OFL），字重 500/600/700
- 工作室控件、课程引文与签署人头衔：Plus Jakarta Sans（OFL），字重 400/500/600
- 凭证 ID（#MDA-8492）、队列标记与 PNG 规格：IBM Plex Mono（OFL），字重 400/500

### 布局与动效
- 间距：在 1440x900 桌面端为全视口分栏工作室（左侧 360px 可滚动编辑器 + 右侧居中的横向 1.414:1 文凭舞台），在 390x844 移动端为文凭在上 / 控件在下的堆叠布局。
- 圆角：工作室按钮与控件为 8px，证书纸张边缘为清晰锐利的 2px 档案纸边。
- 动效：全部 4 种证书主题、印章徽章与批量毕业生姓名之间即时平滑视觉切换
- 动效：导出 2x PNG 或保存预设时给出清晰确认反馈
- 图像：100% 矢量 SVG 与确定性 HTML5 Canvas 2D 渲染（精细几何双线 / 角饰边框、扇贝形金属压印印章徽章、风格化 SVG/Canvas 书法签署人笔迹）。零外部位图，因此 Canvas PNG 导出绝不会被污染。

## 页面与区块
### Meridian Design Academy — 证书与文凭生成器（`index.html`）
1. **顶部工作室导出栏** — 工作室徽章（'VellumCert Studio'）、快速保存预设按钮（localStorage）、'Print Landscape PDF' 按钮（由干净的 @media print 规则支持，隐藏所有界面元素），以及主高对比度 'Export 2x PNG' 按钮。
   布局：紧凑的 60px 深色工作室页头，使导出按钮始终可见。
2. **左侧实时编辑器与批量收件人栏** — 整齐地组织为 3 个紧凑的控制组：(1) 证书文案：颁发学院（[ACADEMY_NAME]）、证书标题（'Certificate of Completion'）、收件人姓名（[RECIPIENT_NAME]）、项目名称（[COURSE_TITLE]）、引文句子、队列标签（[COHORT_LABEL]）、签署人（[INSTRUCTOR_NAME]），以及自动生成凭证 ID 按钮（`MDA-8492`）；(2) 视觉工艺：4 张主题色卡（Classic Ivory Guilloche、Modern Swiss Grid、Midnight Navy Gold Foil、Botanical Sage Monograph）、浮雕印章开关与样式（Laurel Crest / Geometric Star / Minimal Monogram），以及点缀箔色色板；(3) 批量毕业生队列：预加载 4 个队列姓名的文本区域或标签列表，让用户点击 Prev/Next 或任意姓名即可立即更新实时证书并单独导出。
   布局：桌面端为 360px 可滚动控制栏。
3. **右侧实时比例证书舞台与 2x Canvas PNG 导出器** — 居中的横向 1.414:1 文凭纸张，置于平静的深色工作台表面上，显示实时边框、徽章纹章、自动换行的收件人书法/衬线姓名、课程引文、矢量签署人笔迹和凭证 ID。点击 'Export 2x PNG' 会等待 `document.fonts.ready`，绘制与当前主题、边框、印章、文本和签名完全匹配的高分辨率 2400x1700 HTML5 Canvas 2D，并触发以收件人命名的干净 `.png` 下载。
   布局：宽敞的居中预览舞台，带有干净的尺寸读数（'2400 × 1700 px · 300 DPI Print Ready'），并在 390x844 移动端提供响应式全宽预览。

## 资产
- 字体：通过 `src/main.tsx` 中的 npm 导入自托管 `@fontsource/cormorant-garamond`、`@fontsource/plus-jakarta-sans` 和 `@fontsource/ibm-plex-mono`
- 图标：使用 `lucide-react` 图标，包括 Award、Download、Printer、Users、Sparkles、RefreshCw、Save、Check、ChevronLeft 和 ChevronRight

## 不要做
- 不要引用真实的大学、认证机构或课程品牌（不要出现 Coursera、Udemy、Harvard、MIT、AWS、Accredible、Canva）。
- 不要在学员批次日期或页脚中硬编码具体的日历年（使用 'Autumn Cohort · With Distinction'、'Credential #MDA-8492'）。
- 不要把外部图片绘制到 Canvas 上——所有边框、印章和签名都要保持 100% 矢量 / Canvas 2D，这样 2x PNG 下载在离线状态下也能干净完成，不会出现 SecurityError。
- 不要让 @media print 失效——打印时必须隐藏深色工作室外框，只输出居中的横向证书。
- 不要在长课程名称上或在 390x844 移动端上裁切证书排版。

---
— Prompt by VibeFather · https://vibefather.ai/t/certificate-award-diploma-generator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
