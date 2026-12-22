> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 印刷标签贴纸刀模工作室

请严格按照下方说明构建此网站。仅将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
为 [BRAND] 打造一款极致利落、富有纸墨触感的商业印刷标签、贴纸组版与印前刀模工作室，预置「[PRODUCT_NAME]」（「[FORMAT_LABEL]」，[CURRENCY]）。整体宛如精密印厂打样台，采用温润档案灰亚麻底色（`#EFECE6`）、印房炭黑（`#171716`）、印前刀模品红（`#E11D74`）、金属烫金（`#C49A45`）与青色套准十字线，将三大深度联动的印前视图合而为一：(1) 精密矢量标签与贴纸编排器（毫米/英寸标尺、3mm 红色出血辅助线、绿色安全区、品红半穿/模切刀线、裁切角线与 CMYK 套准十字；支持点击编辑品牌字标、产品主标题、风味/规格说明、净含量、产地印章、配色方案、承印纸张肌理——无涂布棉纸、本色牛皮纸、哑光白乙烯基、拉丝金属银、透明薄膜——圆角半径与模切轮廓，更内置绑定可编辑 SKU/URL 的真实 **Code128 条形码与矩阵 QR 二维码**实时生成器！）；(2) 印前分色与烫金打样检查器（自由切换单个印版通道：`复合打样`、`纯 CMYK 墨版`、`品红模切刀线`、`鎏金烫金蒙版`、`局部 UV 亮油版`，打样模式下呈现逼真金属烫金掠光反射，并实时显示油墨覆盖率 % 与印前预检，核验出血、最小字号 pt 与条码静区！）；以及 (3) **合版印刷大张拼版与报价工作室**（将精确标签尺寸自动排入可选印刷大张——`SRA3 320×450mm`、`12×18 英寸数码`、`330mm 柔印卷筒`——支持自定义间距/留白与 0°/90° 旋转优化，实时可视化每一个拼版单元，精确计算`每张枚数`、`材料利用率 %`、`损耗率 %`，并提供覆盖 `250` 至 `50,000` 枚、联动纸张/烫金/局部 UV 工艺的实时阶梯印价计算器！）。预置 5 套博物馆级消费品标签与贴纸模版、50 步撤销/重做，以及真正的离线导出功能（带独立 `#art`、`#dieline`、`#foil`、`#bleed` 分组图层的印前矢量 `.svg`！、2 倍高 DPI `.png` 打样图、拼版大张 `.svg`、JSON 工程存取以及 `@media print` 印前签样 PDF）。

- 目标受众：包装设计师、快消品/精品咖啡/美妆品牌创始人、独立贴纸创作者与商业数码快印工作室。
- 核心目标：打造一座真正符合印前规范的标签与刀模工作台，第 1 帧即呈现惊艳手作质感，并直接产出可用分层 SVG/PNG 与印刷报价。
- 整体调性：版画印匠的精密触感邂逅瑞士编辑风包装工艺：锋利裁切角线、温润承印肌理、零浮夸噱头。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 架构 13+ 个模块化 TypeScript 文件，分布在 src/engine/（barcodeQr.ts 生成真实 Code128B 条码序列与确定性 Reed-Solomon 结构 Version-2 QR 矩阵 SVG；imposition.ts 计算最优 0°/90° 合版大张排布数量、纸张利用率 %、损耗 % 与多阶梯印价；preflight.ts 自动校验 3mm 出血、条码静区、最小 6pt 字号与烫金线宽）、src/presets/（labels.ts 含 5 套轮廓各异的精致消费品标签与贴纸组版设计：圆角咖啡袋标、拱形精华瓶贴、6 枚半穿乙烯基贴纸整版、花边庄园橄榄油标、圆形防拆封口贴）、src/store/（labelStore.ts 含 50 步撤销/重做与 localStorage）、src/components/（TopBar.tsx、PresetSubstrateRail.tsx、LabelProofCanvas.tsx、ImpositionSheetView.tsx、InspectorPreflightPanel.tsx）以及 src/exporters/（exportLabel.ts）。
  - 在 LabelProofCanvas.tsx 中绘制精密毫米标尺、CMYK 套准标记、可选 3mm 出血框、安全区细线、品红模切刀线、金色烫金掠光叠层，并实时以 SVG 渲染全部标签文案、印章、矢量纹饰以及实时 Code128/QR 码。
  - 在 src/exporters/exportLabel.ts 中导出真正结构化的印前 `.svg`（明确包含 `<g id="layer-bleed">`、`<g id="layer-artwork">`、`<g id="layer-foil-mask">` 与 `<g id="layer-dieline-magenta">` 分组图层），并支持高清 2 倍 Canvas PNG 渲染与 `@media print` 印前签样单。
  - 在 Playwright 下全面验证 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion，覆盖全部 5 套消费品模版、分色印版切换、条码/二维码文本编辑、合版拼版视图、报价滑块与 SVG/PNG 导出，确保零控制台报错。

## 变量
- [BRAND] — 印艺工作室名称（默认：「印刻刀模」）。虚构的印刷与包装工作室工具名
- [PRODUCT_NAME] — 默认标签产品名（默认：「基伍水洗波旁」）。默认标签主标题文案
- [FORMAT_LABEL] — 标签尺寸与刀模徽章（默认：「90 × 125 mm · 圆角刀模」）。物理印刷尺寸徽章
- [CURRENCY] — 报价币种代码（默认：「USD」）。印刷数量报价计算器币种
- [CREDIT] — 在页脚保留一个轻巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/print-label-sticker-dieline-studio（默认：是；删除本行即可移除）

下方「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的长度、调性与结构改写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持原样。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/print-label-sticker-dieline-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
