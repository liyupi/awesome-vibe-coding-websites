> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 功能发布公告卡片工作室（Feature Release Announcement Card Studio）

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个快速、实用的离线发布公告与更新日志图形工作室，配备分屏实时编辑器、6 款精选工作室背景、3 个代码绘制的产品模型框架（浏览器 UI（Browser UI）/ 终端 CLI（Terminal CLI）/ 速度基准测试（Speed Benchmark））、16:9 与 4:5 宽高比切换、localStorage 预设库，以及通过 HTML5 Canvas 2D 渲染的真正 2x 高 DPI PNG 导出。

- 受众：独立开发者、技术创始人、开发者关系倡导者和产品营销人员，他们频繁发布功能更新，并希望几秒内生成干净的发布图形。
- 目标：让任何人都能自定义一张锐利、设计师级的产品发布卡片，并完全离线导出清晰的 2x PNG，无需打开笨重的设计软件。
- 基调：清爽、以创客为中心、充满活力且极致实用——每个控件都直接改变画板，并带来即时的视觉清晰度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist` 中的静态文件。无后端、无服务器代码、无外部 API。
- 安装：
  - npm install

## 变量
- [BRAND] — 产品名称（默认："OrbitShip"）。显示在卡片上的虚构 SaaS 或开发者工具名称
- [DEFAULT_VERSION] — 默认版本徽章（默认："v2.4 SHIP LOG"）。发布版本胶囊标签
- [DEFAULT_HEADLINE] — 初始标题（默认："Zero-Config Preview Environments"）。显示在画板上的加粗发布标题
- [DEFAULT_HANDLE] — 页脚 URL 或账号标识（默认："orbitship.io/releases"）。底部卡片的 URL 标签
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/feature-release-announcement-card-studio（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色
- studio-shell `#0D0F13` — 深色工作室工作区框架，突出实时卡片
- panel-surface `#151821` — 左侧编辑器面板与工具栏背景
- border-subtle `#262B38` — 细线工作室界面分隔线
- text-bright `#F8FAFC` — 主编辑器排版
- electric-indigo `#6366F1` — 主工作室导出 CTA 与默认卡片强调色
- acid-emerald `#10B981` — 速度增量指标与终端成功状态

### 排版
- 卡片展示标题与工作室标题：Space Grotesk (OFL)，字重 600/700
- 编辑器控件与卡片功能要点：Plus Jakarta Sans (OFL)，字重 400/500/600
- 版本胶囊标签、CLI 终端模拟与遥测数字：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：在 1440x900 桌面端采用零冗余全视口工作室界面（左侧 380px 可滚动编辑器栏 + 右侧宽敞居中的画板画布，带细微点阵舞台），在 390x844 移动端干净地堆叠为画板在上 / 控件在下。
- 圆角：工作室卡片/按钮为 10px，导出的公告图形可自定义边角框架。
- 动效：切换宽高比（16:9 <-> 4:5）、背景主题或样机框架时即时平滑过渡
- 动效：复制卡片配置或触发 2x PNG 下载时呈现细微的触觉确认状态
- 图像：100% 矢量与 HTML5 Canvas 2D 画板渲染（清晰的程序化网格渐变、蓝图网格线、代码绘制的 Browser UI 窗口、Terminal CLI 部署输出与 Speed Benchmark 对比条）。零外部位图，因此 canvas.toDataURL('image/png') 永不污染。

## 页面与区块
### OrbitShip — 功能发布公告卡片工作室（`index.html`）
1. **顶部工作室工具栏** — 工作室字标（'ReleaseForge Studio'）、快速起始模板切换器（3 个内置发布预设：'Major Launch'、'CLI Speed Drop'、'Editorial Light'）、宽高比分段切换（'16:9 Social / Changelog' 1600x900 对比 '4:5 Portrait Feed' 1080x1350）、保存预设按钮，以及主高对比度 'Export 2x PNG' 按钮。
   布局：紧凑的 60px 顶部深色工具栏，让整个工作室工作区在首屏即可直接使用。
2. **左侧实时编辑器栏** — 组织为清晰紧凑的区块：(1) 文案：产品品牌（[BRAND]）、版本胶囊（[DEFAULT_VERSION]）、标题（[DEFAULT_HEADLINE]）、页脚 URL（[DEFAULT_HANDLE]），以及 3 条可编辑的功能亮点条目；(2) 模型框选择器：在 'Browser UI'（迷你分析/部署仪表盘预览）、'Terminal CLI'（带计时条的命令行发布输出）和 'Speed Benchmark'（前后 ms 条形对比，指标标签可自定义）之间切换；(3) 视觉风格：6 种精选工作室背景（Obsidian Indigo Mesh、Emerald Terminal Dark、Swiss Paper Grid、Warm Sunset Gradient、Midnight Slate Blueprint、Crimson Mono Editorial）、品牌强调色色板，以及网格纹理/微妙辉光开关。
   布局：桌面端为 380px 固定可滚动控制列，控件分组清晰，字符清晰度实时可见。
3. **右侧实时画板舞台与 2x 画布导出器** — 居中的实时预览舞台，在干净的虚线工作台背景中渲染精确的公告图形，并配有尺寸读数（'1600 x 900 px @ 2x' 或 '1080 x 1350 px @ 2x'）和快捷操作栏（'Export 2x PNG'、'Copy Highlights Markdown'、'Reset Starter'）。PNG 导出会将完整图形确定性地绘制到与实时预览匹配的离屏高 DPI HTML5 Canvas 2D 上（背景渐变、可选蓝图网格、品牌胶囊、自动换行标题、3 条亮点条目、选定的代码绘制模型框，以及页脚 URL），并立即触发文件下载。
   布局：灵活的右侧舞台将按比例缩放的卡片居中，桌面端具有干净的缩放适配内边距，390px 移动端为响应式全宽舞台。
4. **已保存发布预设条** — 紧凑的 localStorage 支持的预设抽屉/条，允许用户保存自定义发布配置、一键重新加载，或删除已保存的草稿。
   布局：干净的紧凑条，锚定在实时舞台下方。

## 资源
- 字体：通过 `src/main.tsx` 中的 npm 导入自托管 @fontsource/space-grotesk、@fontsource/plus-jakarta-sans 和 @fontsource/jetbrains-mono
- 图标：使用 lucide-react 图标，包括 Download、Terminal、Monitor、Gauge、Sparkles、Copy、Save、Trash2 和 Check

## 不要做
- 不要展示任何真实的 SaaS 品牌或平台标志（不要 Linear、Vercel、Raycast、X/Twitter、GitHub、Product Hunt）。
- 不要在入门版发布卡片、更新日志标签或 UI 界面元素上放置具体的日历年（使用 'v2.4 SHIP LOG'、'Release 14'）。
- 不要把外部或跨域图片绘制到 Canvas 上；让所有卡片视觉效果 100% 由 Canvas 2D / 本地字体程序化生成，以便 2x PNG 下载在离线状态下干净运行，不会出现 SecurityError。
- 不要让导出的 PNG 空白或错位——通过 document.fonts.ready 验证字体加载，并在 Canvas 渲染器内精确处理换行。
- 不要把实时画板埋在营销主视觉下方——打开后立即进入分栏卡片工作室。

---
— Prompt by VibeFather · https://vibefather.ai/t/feature-release-announcement-card-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
