> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端快捷支付生物识别确认浮层

请严格按照下方规范构建该页面。用你自己的业务内容替换所有 [VARIABLES] 变量，其余视觉、布局与动效细节保持不变。

## 简介
这是一个零外围装饰的独立 UI 组件展示舞台，在深邃哑光曜石黑工作室背景（#0A0B0F）正中呈现 [BRAND] 移动端快捷支付生物识别确认浮层。在雕塑感的烟熏深色玻璃结账底部浮层中，依次排布 [MERCHANT_NAME] 商户顶栏、可切换的三卡支付方式选择器、支持配送速度切换的收货地址行（[SHIPPING_LINE]）、总金额为 [ORDER_TOTAL] 的可展开分项小计/运费/税费明细，以及可交互的立即支付触发键——点击后丝滑形变为圆形光学人脸环扫描态，随后定格为带动态描边对勾的璀璨翡翠绿（#10B981）确认圆环，并伴随庆祝性质的程序化 Web Audio 音效反馈。所有演示触发器、强调色板、音效开关、可复制 TSX 代码与可选署名链接均严格收纳于右下角带有 `data-vf-stage-chrome` 属性的紧凑悬浮 Controls & Code 胶囊内。

- 目标受众：打造触感移动端支付确认浮层的金融科技设计工程师、结账转化体验专家与深色模式 UI 开发者。
- 目标：交付一款博物馆级、即开即可交互的曜石黑玻璃快捷支付确认浮层，具备精准等宽数字金额对齐、丝滑切卡交互、可展开订单明细、微光生物识别扫描至翡翠对勾形变物理，以及可复制 React + Tailwind TSX 源码。
- 语气与气质：精密深色金融科技工艺、烟熏曜石光学玻璃、权威清晰的等宽数据层级与令人愉悦的微光确认物理反馈。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 项目配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态构建产物在任意相对路径下稳定运行且不生成 Source Map。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/plus-jakarta-sans` 与 `@fontsource/jetbrains-mono`；在 Tailwind 中配置 `sans` 与 `mono` 字体栈，并对所有金额、卡号尾号与税费行启用 `font-variant-numeric: tabular-nums`。
  - 将 [BRAND]、[MERCHANT_NAME]、[ORDER_TOTAL]、[SHIPPING_LINE]、[ACCENT_HEX]、三张虚构金属质感支付卡、分项商品清单、配送时效选项、强调色预设及动态 TSX 代码片段生成器统一存放在 `src/content.ts` 中。
  - 在 `src/lib/audio.ts` 中实现程序化 Web Audio 音效合成器（仅在首次指针或键盘手势后延迟解锁 `AudioContext`），在切卡与展开抽屉时发出柔和磨砂玻璃轻响，在生物识别扫描阶段合成温和的双脉雷达和声低鸣，在拒付演示态发出低沉双叩提示音，并在支付确认瞬间奏响温暖上扬的翡翠大九和弦。
  - 将文档 `<title>` 设为 `[BRAND] — 移动端快捷支付生物识别确认浮层`，并在 `index.html` 中内置几何曜石菱形对勾内联 SVG 图标。

## 变量
- [BRAND] — 金融科技钱包或应用名称（默认：「曜付」）。用于浮层徽标、页面标题及生成 TSX 代码中的虚构金融钱包或结账品牌名。
- [MERCHANT_NAME] — 商户显示名称（默认：「曜付造物工作室」）。展示于支付浮层顶部的虚构商店或工作室名称。
- [ORDER_TOTAL] — 默认订单总金额（默认：「¥1,284.50」）。未叠加极速专送升级前，与默认商品小计加税费一致的格式化总金额。
- [SHIPPING_LINE] — 收货地址单行文案（默认：「上海市静安区静安嘉里中心南座 1804」）。展示于配送行的精炼单行虚构收货街道与城市。
- [ACCENT_HEX] — 扫描主发光强调色 HEX 值（默认：`#38BDF8`）。驱动选中卡片描边光晕、光学生物识别扫描环与立即支付镜面边缘的主强调色。
- [CREDIT] — 在页脚/控件抽屉底部保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-quick-pay-biometric-confirm-sheet（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。当你替换变量值时，请按相同长度、语气与结构同步重写每一条标题、段落、标签与图示说明，同时保持布局、配色、字体与动效不变。
请将全部文案、素材路径与链接集中存放在单一内容文件（如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-quick-pay-biometric-confirm-sheet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
