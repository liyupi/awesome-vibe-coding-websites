> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 交互式调色板对比度实验室

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容；其余一切保持不变。

## 简介
一款富有触感的瑞士精密设计系统色彩与 WCAG 无障碍工作站，内置真实数学推导的 OKLCH 11 阶色阶生成、实时 NxN WCAG 2.1 对比度矩阵、实时色觉障碍（CVD）模拟、实时 UI 组件预览、localStorage 调色板保存，以及一键导出 CSS / Tailwind / JSON 设计令牌。

- 受众：正在构建无障碍设计系统与经过校验的 UI 色彩令牌的设计工程师、产品设计师与前端团队。
- 目标：提供一款响应迅捷、严格基于色彩数学模型的调色与对比度工作台，首屏打开即可投入实用。
- 基调：瑞士编辑风技术精密感——纯净克制的单色界面框架，让用户的实时色阶占据 100% 视觉焦点。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist`。无后端、无服务端代码、无外部 API。
- 配置：
  - npm install

## 变量
- [BRAND] — 色彩实验室名称（默认值：「色矩实验室」）。虚构的设计系统色彩工具名称
- [DEFAULT_PALETTE_NAME] — 初始色阶名称（默认值：「工作室靛青」）。初始生成的 50-950 色阶标签
- [DEFAULT_HUE] — 初始 OKLCH 色相（0-360）（默认值：「264」）。11 阶色阶的默认色相角度
- [SPECIMEN_PRODUCT] — 预览组件品牌名（默认值：「田野笔记 UI」）。展示在实时 UI 预览卡片中的虚构产品名称
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/interactive-color-palette-contrast-lab 的小号「Template by VibeFather」链接（默认：保留；删除此行即可移除）

「页面与区块」下的文案均按默认值编写。如果你的变量值不同，请按相同长度、基调与结构重写每一条标题、段落、标签与画面说明。布局、色彩、字体与动效保持原样。
请将所有文案、图片路径与链接集中存放在一个内容文件中（例如 `src/content.ts`），按区块键值索引，以便日后无需修改组件即可替换内容。

## 设计规范
### 色彩
- 瑞士纸白 `#FAFAFA` — 避免偏色干扰的中性画廊画布
- 面板纯白 `#FFFFFF` — 带细线边框的利落工作室卡片
- 铅墨纯黑 `#0A0A0C` — 主标题、等宽对比度数值与强调边框
- 中性细线 `#E4E4E7` — 1px 网格线与矩阵分隔线
- 通过翠绿 `#059669` — WCAG AAA / AA 达标状态胶囊
- 未达标玫红 `#E11D48` — 低于阈值的 WCAG 未通过警告徽章

### 字体排版
- 工作室标题与区块主标题：Space Grotesk (OFL)，字重 500/600/700
- 控件标签与 UI 标本正文：Inter (OFL)，字重 400/500/600
- Hex 色值、OKLCH 坐标、WCAG 对比度与导出代码：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：利落的瑞士 8px 网格与紧凑顶栏，确保 11 阶色卡条、OKLCH 滑块与 WCAG 矩阵在 1440x900 桌面端首屏立即可见，并在 390x844 移动端清爽堆叠。
- 圆角：矩阵单元格与代码块采用 4px 圆角，控件与工作室卡片采用 8px 圆角。
- 动效：拖动色相、色度与曲线滑块时，以 60fps 实时刷新色卡与对比度矩阵
- 动效：每个色块与导出代码片段在点击复制到剪贴板时均给出利落的对勾确认反馈
- 图像视觉：纯代码驱动的色彩科学可视化：交互式 11 阶 OKLCH 亮度/色度 SVG 曲线图、NxN WCAG 对比度矩阵，以及经 CVD 矩阵实时模拟的 UI 组件标本展示。零外部图片。

## 页面与区块
### 色矩实验室 — 交互式 OKLCH 调色板与 WCAG 对比度实验室（`index.html`）
1. **紧凑瑞士风工作室顶栏与 CVD 模拟栏** — `[BRAND]` 字标、5 套精选一键预设（`[DEFAULT_PALETTE_NAME]`、森林鼠尾草、朱砂墨红、琥珀陶土、石板钴蓝）、实时色觉障碍分段切换器（正常视觉 / 红色盲 / 绿色盲 / 蓝色盲 / 全色盲）、保存调色板按钮（localStorage），以及主「导出令牌」跳转/弹窗按钮。
   布局：利落的 60px 顶栏，带 1px 底部细线，移动端自动优雅换行。
2. **实时 11 阶 OKLCH 色阶条与曲线滑块** — 全宽交互式 11 阶色卡条（50、100、200、300、400、500、600、700、800、900、950），实时显示 HEX、OKLCH `L C H` 读数、白/黑字 WCAG 对比度胶囊，支持点击一键复制 HEX。正下方配备富有触感的滑块控件：基准色相（0-360°，初始值为 `[DEFAULT_HUE]`）、峰值色度（0.00-0.30）、明度对比跨度与冷暖色相偏移，右侧搭配实时 SVG 感知亮度-色度分布曲线图。
   布局：全宽色卡条置于上方，下方为 7/5 分栏的滑块区与实时 SVG 感知曲线图。
3. **交互式 NxN WCAG 2.1 对比度矩阵与配色对检查器** — 完整的交互式对比度网格，使用真实的 W3C 相对亮度公式 `(L1 + 0.05) / (L2 + 0.05)` 测试全部关键色阶（纯白、50、100、200、400、500、600、700、800、900、950、纯黑）作为前景色与背景色的两两组合。支持筛选切换（`全部显示`、`仅 AA >= 4.5`、`仅 AAA >= 7.0`）。点击任意单元格即可将其固定至右侧「配色对检查器」，查看 16px 正文、18px 粗体与 3:1 UI 边框的通过/未通过指标及实时文字预览。
   布局：桌面端 8/4 分栏（左侧为带横向安全滚动的矩阵，右侧为实时配色对检查器）。
4. **实时 UI 组件标本与令牌代码导出器** — 实用的双栏收尾区：左侧展示实时 `[SPECIMEN_PRODUCT]` UI 组件（主/次/幽灵按钮、状态提示横幅、迷你定价/统计卡片、文本输入框），均随当前 50-950 色阶动态着色，并实时受当前 CVD 模拟器影响；右侧提供语法整洁的代码标签页（`CSS Variables`、`Tailwind Config`、`Design Tokens JSON`），支持一键复制、下载 `.css`/`.json` 文件，以及管理保存在 localStorage 中的调色板列表。
   布局：均衡双栏网格，与底部极简单行页脚清爽分隔（绝不出现具体年份）。

## 素材
- font：在 `src/main.tsx` 中通过 npm 引入自托管 `@fontsource/space-grotesk`、`@fontsource/inter` 与 `@fontsource/jetbrains-mono`
- icon：使用 `lucide-react` 图标，包含 Eye、Copy、Check、Download、Sliders、ShieldCheck、Bookmark 与 RotateCcw

## 禁忌事项
- 绝不提及真实色彩或设计工具品牌（如 Coolors、Radix Colors、Tailwind UI、Figma、Adobe Color、Pantone）。
- 绝不伪造 WCAG 对比度数值或 CVD 模拟效果——请使用纯 TypeScript 准确实现 OKLCH→sRGB 转换（妥善进行色域裁剪）、W3C 相对亮度公式以及用于 CVD 的 Brettel/Viénot RGB 矩阵变换。
- 绝不在界面或页脚任何位置展示具体年份。
- 绝不加载外部字体或 CDN 依赖。
- 绝不允许 NxN 矩阵在 390x844 移动端引发整页水平溢出——务必将矩阵的横向滚动限定在其自身卡片容器内。

---
— Prompt by VibeFather · https://vibefather.ai/t/interactive-color-palette-contrast-lab · CC BY-NC 4.0（非商业用途；商业用途需 VibeFather Pro 许可）· 请求下架：https://vibefather.ai/takedown
