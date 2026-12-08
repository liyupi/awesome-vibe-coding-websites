> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 光子AI互连芯片演示文稿

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简报
一份 10 页、16:9 的光学半导体 B 轮融资路演 PPT，面向 [BRAND]，围绕 [CHIP_CODE]（'[ROUND_BADGE]'、'[HERO_SPEC]'）展开。将密集的硅光子物理学、GPU 集群功耗节省以及共封装裸片布局转化为可交互的投资者视觉内容。

- 受众：半导体风险投资机构、超大规模云基础设施架构师、代工合作伙伴以及主权深科技基金。
- 目标：证明在 100K+ GPU 的 AI 集群中，其在物理层面的功耗与传输距离优势相较传统铜缆 SerDes 互连具有无可辩驳的优越性。
- 基调：洁净室光学工程专著——精准的晶圆几何、锐利的遥测数据、零炒作。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对的 ./assets/... 脚本和样式表（绝不使用绝对的 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏交互式 HUD/模态框/注释，并以精确的 16:9 横向宽高比和 break-after: page 输出全部 10 张幻灯片。

## 变量
- [BRAND] — 光子芯片公司名称（默认：“LumenDie”）。虚构的硅光子品牌
- [BRAND_SLUG] — 小写域名标识（默认：“lumendie”）。用于投资者联系邮箱
- [CHIP_CODE] — 旗舰光芯片粒型号（默认：“LD-64T Silicon Photonics Chiplet”）。虚构的硅裸片代号
- [ROUND_BADGE] — 融资轮次眉标（默认：“Series B · $88M Optical Silicon”）。机密演示文稿徽标
- [HERO_SPEC] — 主视觉能耗与带宽指标（默认：“2.1 pJ/bit · 10x Reach vs Copper”）。主视觉工程实证
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/photonic-ai-interconnect-chip-deck（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/photonic-ai-interconnect-chip-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
