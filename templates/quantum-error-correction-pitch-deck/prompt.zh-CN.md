> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 量子纠错路演幻灯片

请严格按照以下描述构建此网站。请将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
一套面向 [BRAND]（`[HARDWARE_SPEC]`、`[ROUND_BADGE]`、`[TARGET_METRIC]`）的 10 页 16:9 肃穆科研专论风格容错量子处理器路演幻灯片。内置交互式 HTML5 Canvas 表面码逻辑量子比特纠错阈值模拟器、正交投影 15mK 稀释制冷机剖面 SVG 图、实时分子催化剂算力投资回报（ROI）推演器，以及完备的键盘/网格总览演示控制。

- 受众：硬科技风险投资基金、国家级科研实验室、医药/材料化学研发负责人以及极低温硬件合作伙伴。
- 目标：以清晰无误的科学严谨度阐明为何低于阈值的量子纠错能够释放真实商业化学计算优势，彻底摒弃科幻套话。
- 调性：CERN / ETH Zurich 物理专论气质——利落精密的工程原理图、黑曜石与羊皮纸页面间克制的镀金铜制冷机暖调，以及真实的阈值数学模型。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/fraunces (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，使 dist/index.html 加载相对路径 ./assets/... 脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/inter (400, 500, 600, 700)、@fontsource/fraunces (500, 600, 700) 和 @fontsource/jetbrains-mono (400, 500, 600)。
  - 在 1440x900 桌面视口下严格锁定零溢出 16:9 演示舞台，支持 Left/Right/Space/Home/End 翻页、幻灯片总览网格（「G」）、演讲者备注（「N」），并在 390x844 移动端切换为清爽的纵向幻灯片序列。
  - 在第 04 页实现真实的表面码逻辑错误率缩放公式（`p_L ≈ 0.1 * (p / p_th)^((d + 1) / 2)`，其中 `p_th = 0.01`），并搭配实时交互式 2D Canvas 稳定子晶格，用户可点击「注入物理错误」或运行实时错误症状解码周期。

## 变量
- [BRAND] — 量子处理器公司名称（默认：「冷晶量子」）。虚构的容错量子硬件公司
- [BRAND_SLUG] — 小写域名标识（默认：「kryolattice」）。用于投资者联系邮箱
- [HARDWARE_SPEC] — 核心制冷与保真度遥测指标（默认：「15 mK 镀金铜制冷级 · 99.82% 双比特门保真度」）。封面遥测副标题
- [ROUND_BADGE] — 融资轮次顶栏徽章（默认：「B 轮机构路演简报 · $58M」）。幻灯片封面徽章
- [TARGET_METRIC] — 核心逻辑量子比特里程碑（默认：「64 逻辑量子比特 · 10⁻⁷ 纠错抑制率」）。首屏核心目标读数
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/quantum-error-correction-pitch-deck 的小号「Template by VibeFather」链接（默认：保留；删除此行可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与图片说明。布局、色彩、排版与动效保持原描述不变。
请将所有文案、图片路径和链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/quantum-error-correction-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
