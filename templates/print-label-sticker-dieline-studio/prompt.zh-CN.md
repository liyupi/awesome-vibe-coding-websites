> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 印刷标签贴纸刀模工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 构建一个极致清晰、富有触感的商业印刷标签、贴纸页与印前刀模工作室，预载 '[PRODUCT_NAME]'（'[FORMAT_LABEL]'，[CURRENCY]）。风格如同精密印厂的打样工作台，采用温暖的档案灰亚麻色（`#EFECE6`）、印刷车间炭黑色（`#171716`）、印前刀模洋红色（`#E11D74`）、金属烫金色（`#C49A45`）以及青色套准标记，它融合了三个深度互联的印前视图：(1) 精密矢量标签与贴纸排版器（毫米/英寸标尺、3mm 红色出血参考线、绿色安全区、洋红色半切/模切轮廓、裁切标记与 CMYK 套准十字线；点击即可编辑品牌字标、产品标题、品鉴/规格说明、净重、产地印章、调色板、承印物纹理——非涂布棉纸、牛皮纸、哑光乙烯基、拉丝金属、透明薄膜——圆角半径与模切轮廓，外加一个真正的 **Code128 条形码与矩阵二维码** 实时生成器，绑定可编辑的 SKU/URL 字符串！）；(2) 印前分色与烫金打样检查器（可切换单独印版：`Composite Proof`、`CMYK Ink Only`、`Magenta Die-Cut Path`、`Gold Hot-Foil Mask`、`Spot-UV Gloss Plate`，在打样模式下呈现逼真的金属烫金闪烁反光，并实时显示油墨覆盖率 % + 印前预检，验证出血、最小字号 pt 和条形码静区！）；以及 (3) **拼版印刷与报价工作室**（自动将你的精确标签尺寸嵌套到可选印刷纸张上——`SRA3 320×450mm`、`12×18 in Digital`、`Roll 330mm Flexo`——允许间隙/间距与旋转优化，同时实时可视化每个嵌套副本，并精确显示 `Labels/Sheet`、`Material Yield %`、`Waste %`，以及一个实时批量印刷报价计算器，从 `250` 到 `50,000` 个标签，涵盖承印物、烫金和局部 UV 选项！）。预载 5 个博物馆级 CPG 标签/贴纸模板、50 步撤销/重做，以及真正的离线导出（印前就绪的多组 `.svg`，带有独立的 `#art`、`#dieline`、`#foil`、`#bleed` SVG 图层！、2x 高 DPI `.png` 打样、拼版纸张 `.svg`、JSON 项目保存/加载，以及 `@media print` 印刷打样 PDF）。

- 受众：包装设计师、CPG/咖啡/化妆品创始人、独立贴纸制作者和商业数字印刷工作室。
- 目标：在第一帧交付一个真正印前精确的标签与刀模工作台，具备华丽的触感工艺，以及立即可用的分层 SVG/PNG/报价输出。
- 基调：触感印刷师的精准遇上瑞士编辑式包装工艺：锐利的裁切标记、温暖的承印物、零噱头。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（500、600、700）、@fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）以及 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/ 下架构 13+ 个模块化 TypeScript 文件（barcodeQr.ts 生成真实的 Code128B 条码序列与确定性的 Reed-Solomon 结构 Version-2 QR 矩阵 SVG，imposition.ts 计算最优 0°/90° 拼版印刷纸张装版数量、纸张利用率 %、浪费率 % 以及多层级印刷定价，preflight.ts 检查 3mm 出血、条码静区、最小 6pt 字号与烫金线条宽度）、src/presets/（labels.ts 包含 5 个精心编写的 CPG 标签与贴纸版式设计，具有独特轮廓：Rounded Coffee Bag、Arch Cosmetic Bottle、6-Sticker Kiss-Cut Vinyl Sheet、Scalloped Estate Olive Oil、Circular Tamper Seal）、src/store/（labelStore.ts 包含 50 步撤销/重做与 localStorage）、src/components/（TopBar.tsx、PresetSubstrateRail.tsx、LabelProofCanvas.tsx、ImpositionSheetView.tsx、InspectorPreflightPanel.tsx）以及 src/exporters/（exportLabel.ts）。
  - 在 LabelProofCanvas.tsx 中，渲染清晰的毫米标尺、CMYK 套准标记、可选的 3mm 出血边框、安全区细线、品红色模切轮廓、金色金属箔光泽叠加层，以及所有标签文案、封签、自定义矢量装饰和实时 Code128/QR 码的实时交互式 SVG 渲染。
  - 在 src/exporters/exportLabel.ts 中，导出一个真正结构化的印刷就绪 `.svg`，包含显式的 `<g id="layer-bleed">`、`<g id="layer-artwork">`、`<g id="layer-foil-mask">` 和 `<g id="layer-dieline-magenta">` 图层，外加干净的 2x Canvas PNG 渲染和 `@media print` 印刷审批表。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端以及 prefers-reduced-motion 下，对所有 5 个 CPG 模板、Separation Plate 切换、Barcode/QR 文本编辑、Gang-Run Imposition 视图、Quote 滑块以及 SVG/PNG 导出进行彻底验证，确保零控制台错误。

## 变量
- [BRAND] — 印刷工作室名称（默认："PressCut"）。虚构的印刷与包装工作室工具名称
- [PRODUCT_NAME] — 默认标签产品名称（默认："Kivu Washed Bourbon"）。印在默认标签上的主标题
- [FORMAT_LABEL] — 标签尺寸与模切徽章（默认："90 × 125 mm · Rounded Die"）。物理印刷尺寸徽章
- [CURRENCY] — 报价货币代码（默认："USD"）。用于印刷批量定价计算器的货币
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/print-label-sticker-dieline-studio（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/print-label-sticker-dieline-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
