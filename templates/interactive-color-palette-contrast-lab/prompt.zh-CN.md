> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 交互式调色板对比度实验室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个具有触感、瑞士精密风格的设计系统色彩与 WCAG 无障碍工作站，具备真实的数学 OKLCH 11 级色阶生成、实时 NxN WCAG 2.1 对比度矩阵、实时色觉缺陷（CVD）模拟、实时 UI 组件预览、localStorage 调色板保存，以及一键导出 CSS / Tailwind / JSON token。

- 受众：构建设计系统与经验证的 UI 色彩 token 的设计工程师、产品设计师和前端团队。
- 目标：提供一个超响应、真正数学化的色彩与对比度工作台，打开即可在首屏上方直接使用。
- 基调：瑞士编辑式技术精密感——干净的单色界面外壳，让用户的实时色阶占据 100% 的视觉焦点。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建（Build）：`npm run build` → 静态文件输出到 `dist`。无后端、无服务端代码、无外部 API。
- 安装（Setup）：
  - npm install

## 变量
- [BRAND] — 色彩实验室名称（默认："ChromaGrid"）。虚构的设计系统色彩工具名称
- [DEFAULT_PALETTE_NAME] — 起始色阶名称（默认："Studio Indigo"）。初始生成的 50-950 色阶的标签
- [DEFAULT_HUE] — 初始 OKLCH 色相（0-360）（默认："264"）。11 级色阶的默认色相角
- [SPECIMEN_PRODUCT] — 预览组件品牌（默认："Fieldnote UI"）。显示在实时 UI 预览卡片内的虚构产品名称
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接指向 https://vibefather.ai/t/interactive-color-palette-contrast-lab（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

## 设计
### 颜色
- swiss-paper `#FAFAFA` — 中性画廊画布，防止色彩偏移
- panel-white `#FFFFFF` — 清爽细边框工作室卡片
- ink-black `#0A0A0C` — 主标题、等宽比例和边框
- neutral-hairline `#E4E4E7` — 1px 网格线和矩阵分隔线
- pass-emerald `#059669` — WCAG AAA / AA 通过状态胶囊
- fail-rose `#E11D48` — 低于阈值的 WCAG Fail 警告徽章

### 排版
- 工作室标题与章节标题：Space Grotesk（OFL），字重 500/600/700
- 控件与 UI 样本正文：Inter（OFL），字重 400/500/600
- 十六进制色值、OKLCH 坐标、WCAG 对比度与代码导出：JetBrains Mono（OFL），字重 400/500/600

### 布局与动效
- 间距：清爽瑞士 8px 网格，紧凑顶部工具栏，使 11 级色板条、OKLCH 滑块和 WCAG 矩阵在 1440x900 桌面端首屏即完全可见，并在 390x844 移动端整齐堆叠。
- 圆角：矩阵单元格和代码块为 4px，控件和工作室卡片为 8px。
- 动效：拖动 Hue、Chroma 和 Curve 滑块时，色板与对比度矩阵以实时 60fps 更新
- 动效：每个色板和导出片段上都有清爽的复制到剪贴板确认勾选标记
- 图像：纯代码驱动的色彩科学视觉：交互式 11 级 OKLCH 明度/彩度 SVG 曲线图、NxN WCAG 对比度矩阵、CVD 矩阵模拟 UI 组件展示。零外部图片。

## 页面与区块
### ChromaGrid — 交互式 OKLCH 调色板与 WCAG 对比度实验室（`index.html`）
1. **紧凑瑞士工作室风格页头与 CVD 模式栏** — [BRAND] 字标、5 个精选即时起始预设（[DEFAULT_PALETTE_NAME]、Forest Sage、Vermilion Ink、Amber Terracotta、Slate Cobalt）、实时色觉缺陷（Color Vision Deficiency）分段切换（Normal / Protanopia / Deuteranopia / Tritanopia / Mono）、Save Palette 按钮（localStorage），以及主按钮 'Export Tokens' 跳转/弹窗触发器。
   布局：清爽的 60px 顶栏，底部 1px 细线，移动端响应式换行。
2. **实时 11 级 OKLCH 色阶条与曲线滑块** — 全宽交互式 11 色块条（级别 50、100、200、300、400、500、600、700、800、900、950），显示实时 HEX、OKLCH `L C H` 读数、白/黑 WCAG 比值胶囊标签，以及点击复制 HEX。正下方：用于基础色相（Base Hue，0-360°，起始值 [DEFAULT_HUE]）、峰值彩度（Peak Chroma，0.00-0.30）、明度对比跨度（Lightness Contrast Spread）和暖/冷色相偏移（Warm/Cool Hue Shift）的触感范围滑块，并配有实时 SVG 明度-彩度分布曲线。
   布局：全宽色块条位于上方，下方为触感滑块与实时 SVG 感知曲线图的 7/5 分栏。
3. **交互式 NxN WCAG 2.1 对比度矩阵与配对检查器** — 完整的交互式对比度网格，使用真实的 W3C 相对亮度数学公式 `(L1 + 0.05) / (L2 + 0.05)` 测试所有关键级别（White、50、100、200、400、500、600、700、800、900、950、Black）作为前景色与背景色的对比。筛选切换（'Show All' 与 'Passing AA >= 4.5' 与 'Passing AAA >= 7.0'）。点击任意单元格将其固定到侧边的配对检查器（Pair Inspector），显示 Normal 16px、Bold 18px 和 UI Border 3:1 的通过/未通过指示器以及实时文本预览。
   布局：桌面端 8/4 分栏（左侧矩阵带水平滚动安全区 + 右侧实时配对检查器）。
4. **实时 UI 组件样本与 Token 代码导出器** — 双栏实用收尾：左侧展示实时 [SPECIMEN_PRODUCT] UI 组件（Primary/Secondary/Ghost 按钮、状态警告横幅、迷你定价/统计卡片、输入框），使用激活的 50-950 色阶动态样式化，并受激活的 CVD 模拟器实时影响。右侧提供语法整洁的代码标签页（`CSS Variables`、`Tailwind Config`、`Design Tokens JSON`），支持一键复制和 `.css`/`.json` 文件下载 + localStorage 中的已保存调色板列表。
   布局：均衡的 2 列网格，上方干净分隔，下方为极简单行页脚（零日历年）。

## 资产
- 字体：通过 `src/main.tsx` 中的 npm 导入自托管 @fontsource/space-grotesk、@fontsource/inter 和 @fontsource/jetbrains-mono
- 图标：使用 lucide-react 图标，包括 Eye、Copy、Check、Download、Sliders、ShieldCheck、Bookmark 和 RotateCcw

## 不要做的事
- 不要引用真实颜色或设计工具品牌（不要出现 Coolors、Radix Colors、Tailwind UI、Figma、Adobe Color、Pantone）。
- 不要伪造 WCAG 对比度数值或 CVD 模拟——要实现准确的纯 TypeScript OKLCH->sRGB 转换（干净地做色域钳制）、W3C 相对亮度公式，以及用于 CVD 的 Brettel/Viénot RGB 矩阵变换。
- 不要在 UI 或页脚的任何位置显示具体日历年。
- 不要加载外部字体或 CDN 依赖。
- 不要让 NxN 矩阵在 390x844 移动端造成页面级横向溢出——把矩阵滚动限制在它自己的卡片容器内。

---
— Prompt by VibeFather · https://vibefather.ai/t/interactive-color-palette-contrast-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
