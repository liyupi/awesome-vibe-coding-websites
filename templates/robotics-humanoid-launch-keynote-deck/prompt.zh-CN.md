> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 人形机器人发布会交互演讲文稿

请严格按照下方规范构建本网站。将 [VARIABLES] 替换为你自己的内容，其余视觉、布局、交互与工程规范保持不变。

## 简介
为 [BRAND] 打造的 12 页 16:9 旗舰级交互演讲演示文稿，用于发布面向工业多班次作业的虚构通用具身智能人形机器人 [PRODUCT_CODE]。融合深邃航天工业暗色视觉工艺、完整演讲者控制体系（键盘导航、幻灯片总览网格、带实时计时器的演讲者备注抽屉、全屏模式与 16:9 打印导出 PDF），以及四套由程序化 Three.js / Canvas 图形与响应式 SVG 图表驱动的真交互工程与财务沙盒页面。

- 目标受众：参加发布会或审阅在线交互文稿的 B/C 轮硬科技投资人、工业自动化高管、工厂运营副总裁以及机器人硬件合作伙伴。
- 核心目标：在不离开 16:9 演示画布的前提下，以高信息密度与极具说服力的高管级叙事，完整呈现硬件成熟度、灵巧手触觉能力、神经控制架构、量产 BOM 降本曲线与清晰的工厂投资回报率。
- 语气风格：权威、克制、航天级工程严谨度；精炼的发布会标题配合高度可信的虚构遥测数据与沉稳的高管演讲节奏。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保静态构建产物在任意子路径下均可稳定解析且不输出任何 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600），并在 `tailwind.config.js` 中分别映射为 `font-display`、`font-sans` 与 `font-mono`。
  - 将全部品牌变量、12 页幻灯片文案、演讲者备注、关节遥测参数、执行器基准数据集、灵巧手抓取预设、机群单元遥测数据、BOM 量产阶梯与 ROI 计算器默认值统一集中在单一强类型文件 `src/content.ts` 中。
  - 用于第 01 页与第 03 页的程序化关节人形渲染器须采用 Three.js `WebGLRenderer`（开启 `antialias: true` 与 `preserveDrawingBuffer: true`），同时内置使用同一套运动学骨骼矩阵的高 DPI HTML5 2D Canvas 三维投影降级方案，确保在无法创建 WebGL 上下文的浏览器环境中依然清晰渲染线框机体。
  - 实现专用 `@media print` 样式表，采用 `@page { size: 16in 9in; margin: 0; }` 与 `print-color-adjust: exact`，隐藏所有交互式 HUD 控件，并渲染离屏打印堆叠容器中的全部 12 页幻灯片（每页精确一页 16:9 画布并设置 `break-after: page`）。
  - 完整响应 `prefers-reduced-motion: reduce`：关闭待机 3D 自动旋转、页面位移动画与遥测脉冲循环，同时保持全部交互控件与静态线框图形清晰可见。

## 变量
- [BRAND] — 机器人公司名称（默认：「擎动纪元」）。用于顶部标识徽章、品牌字标及演讲者备注中的虚构机器人公司名称。
- [PRODUCT_CODE] — 旗舰机器人型号（默认：「擎动 A4」）。贯穿幻灯片、性能基准与 ROI 测算表的虚构硬件型号代号。
- [TAGLINE_SUB] — 发布会副标题（默认：「面向工业现场的通用具身自主系统」）。展示于第 01 页与第 12 页的精炼定位语。
- [HQ_CITY] — 研发中心城市（默认：「苏黎世 · 奥斯汀」）。展示于收尾试点页的虚构总部或实验室所在城市。
- [CONTACT_EMAIL] — 试点预约联系邮箱（默认：`pilots@kineton-dynamics.example`）。展示于收尾合作页的虚构商务联系邮箱。
- [CREDIT] — 在页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/humanoid-robotics-launch-keynote-deck（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一条标题、正文、标签与图示内容；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中保存在单一内容文件（例如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/robotics-humanoid-launch-keynote-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
