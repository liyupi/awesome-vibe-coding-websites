> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 量子纠错路演幻灯片

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
一份 10 页、16:9 的严谨科学专著风格容错量子处理器推介演示文稿，面向 [BRAND]（'[HARDWARE_SPEC]'、'[ROUND_BADGE]'、'[TARGET_METRIC]'）。包含一个交互式 HTML5 Canvas 表面码逻辑量子比特纠错阈值模拟器、一张正交投影 15mK 稀释制冷机示意图 SVG、一个实时分子催化剂计算 ROI 建模器，以及完整的键盘/网格演示控制。

- 受众：深科技风险投资基金、主权研究实验室、制药/材料化学研发负责人，以及低温硬件合作伙伴。
- 目标：以无可置疑的科学清晰度和零科幻陈词滥调，解释为何低于阈值的量子纠错能够释放真正的商业化学优势。
- 基调：CERN / ETH Zurich 物理学专著风格——清晰精准的示意图、黑曜石/羊皮纸幻灯片上克制的金铜色制冷机暖调，以及真实的阈值数学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/inter（OFL-1.1）、@fontsource/fraunces（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）、@fontsource/fraunces（500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 将桌面端 1440x900 视口干净地锁定为严格零溢出的 16:9 舞台，支持 Left/Right/Space/Home/End 键、幻灯片总览网格（'G'）、演讲者备注（'N'），并在 390x844 移动端上实现干净的垂直幻灯片堆叠。
  - 在幻灯片 04 上实现真实的表面码逻辑错误缩放（`p_L ≈ 0.1 * (p / p_th)^((d + 1) / 2)`，其中 `p_th = 0.01`），并配以实时交互式 2D Canvas 稳定子晶格，用户可点击“Inject Physical Error”或运行实时综合征解码循环。

## 变量
- [BRAND] — 量子处理器公司名称（默认："KryoLattice"）。虚构的容错量子硬件公司
- [BRAND_SLUG] — 小写域名标识（默认："kryolattice"）。用于投资者联系邮箱
- [HARDWARE_SPEC] — 关键低温恒温器与保真度遥测数据（默认："15 mK Gold-Copper Stage · 99.82% 2Q Gate Fidelity"）。封面遥测副标题
- [ROUND_BADGE] — 投资轮次页眉胶囊标签（默认："Series B Institutional Brief · $58M"）。演示封面徽章
- [TARGET_METRIC] — 核心逻辑量子比特里程碑（默认："64 Logical Qubits · 10⁻⁷ Suppressed Error"）。主视觉目标读数
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/quantum-error-correction-pitch-deck（默认：是；删除此行即可移除）

页面与区块下的文案均按默认值撰写。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/quantum-error-correction-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
