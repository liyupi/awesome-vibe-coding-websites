> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 证书奖状文凭生成器

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
一款利落的离线证书与课程文凭视觉资产工作室，提供双栏实时编辑器、4 套典藏级出版主题、压纹矢量印章与手写体签名样式、批量结业学员姓名切换器、基于 `localStorage` 的预设模板保存、真正的 2x 高 DPI HTML5 Canvas PNG 导出，以及全出血横向 `@media print` PDF 打印导出。

- 目标受众：训练营讲师、工作坊主办方、设计学院以及需要签发高质感无水印结业证书的技术社区。
- 核心目标：让设计证书、面向整批结业学员快速个性化定制并离线导出高清 2x PNG 或 PDF 证书变得轻松高效。
- 视觉基调：隽永的典仪印刷工艺——克制优雅的字形排版、比例精妙的边框纹饰与干练利落的工作室控件。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - `npm install`

## 变量
- [ACADEMY_NAME] — 颁证学院或机构名称（默认：「子午线设计学院」）。原创学院或工作坊主办方名称
- [RECIPIENT_NAME] — 默认获证者姓名（默认：「苏明禾」）。显示在文凭上的原创结业学员姓名
- [COURSE_TITLE] — 课程或荣誉名称（默认：「交互排版与动效系统」）。课程项目或奖项名称
- [INSTRUCTOR_NAME] — 签发导师姓名（默认：「沈知远 · 课程总监」）。显示于矢量签名线下方
- [COHORT_LABEL] — 期次或荣誉徽章（默认：「秋季研修班 · 优异结业」）。无公历年份的典雅颁证标记
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/certificate-award-diploma-generator（默认：是；删除此行即可移除）

「页面与区块」中的文案按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同的篇幅、语气与结构。布局、色彩、字体与动效保持如下规范。
请将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中，按区块键值组织，以便后续无需修改组件即可替换内容。

## 设计规范
### 色彩
- 工作室炭黑 `#14161A` — 衬托明亮纸质文凭的深色工作室工具栏
- 面板岩灰 `#1C1F26` — 左侧紧凑编辑控件表面
- 象牙羊皮纸 `#FAF6EE` — 默认「经典象牙雕花」文凭纸底色
- 文凭墨黑 `#1A1917` — 浅色证书主题的主衬线排版墨色
- 古董烫金 `#B89047` — 压纹徽章印章、双线边框与烫金装饰
- 午夜海军蓝 `#102136` — 「午夜藏蓝烫金」备选证书主题底色

### 字体排版
- 获证者大标题姓名、文凭主标与学院刊头：Cormorant Garamond (OFL)，字重 500/600/700
- 工作室控件、课程嘉奖词与签发人头衔：Plus Jakarta Sans (OFL)，字重 400/500/600
- 证书编号（#MDA-8492）、期次标记与 PNG 规格参数：IBM Plex Mono (OFL)，字重 400/500

### 布局与动效
- 间距：在 1440x900 桌面端采用全视口双栏工作室（左侧 360px 可滚动编辑器 + 右侧居中 1.414:1 横向文凭舞台）；在 390x844 移动端转为「上方文凭 / 下方控件」的堆叠布局。
- 圆角：工作室按钮与控件采用 8px 圆角，证书纸张边缘保持利落挺括的 2px 档案纸切角。
- 动效：在 4 套证书主题、印章纹章与批量结业学员名单之间切换时实现即时顺滑的视觉更新
- 动效：导出 2x PNG 或保存预设时呈现清晰利落的确认反馈
- 图像风格：100% 矢量 SVG 与确定性 HTML5 Canvas 2D 渲染（精细几何双线/角花边框、扇贝边金属压纹印章、风格化 SVG/Canvas 手写签发人笔触）。零外部位图，确保 Canvas PNG 导出永不触发跨域污染。

## 页面与区块
### 子午线设计学院 — 证书与文凭生成器（`index.html`）
1. **顶部工作室导出栏** — 展示工作室标识（「VellumCert 证书工坊」）、快捷「保存预设」按钮（`localStorage`）、「打印横向 PDF」按钮（由干净的 `@media print` 规则驱动，打印时隐藏全部界面外框），以及高对比度主按钮「导出 2x PNG」。
   布局：紧凑的 60px 深色工作室顶栏，确保导出按钮始终触手可及。
2. **左侧实时编辑器与批量获证者栏** — 清晰划分为 3 组紧凑控件：（1）证书文案：颁证学院（[ACADEMY_NAME]）、证书主标（「结业荣誉证书」）、获证者姓名（[RECIPIENT_NAME]）、课程项目名称（[COURSE_TITLE]）、嘉奖正文、期次标记（[COHORT_LABEL]）、签发导师（[INSTRUCTOR_NAME]）以及「自动生成证书编号」按钮（`MDA-8492`）；（2）视觉工艺：4 张主题色卡（经典象牙雕花、现代瑞士网格、午夜藏蓝烫金、植物鼠尾草专刊）、压纹印章开关与样式（月桂花环 / 几何星徽 / 极简字母章）以及烫金强调色选择；（3）批量结业名单：预置 4 位当期学员姓名的文本区或标签列表，支持点击「上一位/下一位」或任意姓名即刻更新实时证书并逐份导出。
   布局：桌面端 360px 可滚动控制侧栏。
3. **右侧实时等比例证书舞台与 2x Canvas PNG 导出器** — 置于沉稳深色工作台之上的居中 1.414:1 横向文凭纸页，实时呈现边框、徽章、自动换行的书法/衬线体获证者姓名、课程嘉奖词、矢量手写签名笔触与证书编号。点击「导出 2x PNG」后等待 `document.fonts.ready`，在 2400x1700 高分辨率 HTML5 Canvas 2D 上精准重绘当前主题、边框、印章、文案与签名，并触发以获证者姓名命名的纯净 `.png` 下载。
   布局：宽敞的居中预览舞台，配以清晰的尺寸规格读数（`2400 × 1700 px · 300 DPI 印刷级`），在 390x844 移动端自适应全宽展示。

## 素材
- 字体：在 `src/main.tsx` 中通过 npm 导入自托管 `@fontsource/cormorant-garamond`、`@fontsource/plus-jakarta-sans` 与 `@fontsource/ibm-plex-mono`
- 图标：使用 `lucide-react` 图标，涵盖 `Award`、`Download`、`Printer`、`Users`、`Sparkles`、`RefreshCw`、`Save`、`Check`、`ChevronLeft` 与 `ChevronRight`

## 禁忌事项
- 禁止提及真实高校、认证机构或课程平台品牌（不得出现 Coursera、Udemy、Harvard、MIT、AWS、Accredible、Canva）。
- 禁止在期次日期或页脚中硬编码具体公历年份（请使用「秋季研修班 · 优异结业」、「证书编号 #MDA-8492」）。
- 禁止向 Canvas 绘制外部图片——所有边框、印章与签名均须保持 100% 矢量 / Canvas 2D 实现，确保离线 2x PNG 下载不会抛出 `SecurityError`。
- 禁止让 `@media print` 失效——打印时必须隐藏深色工作室界面，仅输出居中的横向证书本体。
- 禁止在课程名称较长或 390x844 移动端视图下发生证书文字裁切。

---
— Prompt by VibeFather · https://vibefather.ai/t/certificate-award-diploma-generator · CC BY-NC 4.0（非商业用途；商业用途需 VibeFather Pro 授权）· 申请移除：https://vibefather.ai/takedown
