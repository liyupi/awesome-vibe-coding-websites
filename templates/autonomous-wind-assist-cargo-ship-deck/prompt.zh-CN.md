> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 自主风力辅助货船路演演示

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容全部保留。

## 简介
为 [BRAND] 打造的 10 页 16:9 航运气候科技 B 轮投资者路演演示文稿（“[ROUND_BADGE]”、“[VESSEL_SPEC]”、“[HERO_METRIC]”）。将锐利精密的船舶工程水文海图与交互式跨洋风力航线节油模拟器、实时租船 EU ETS 项目 IRR 计算器深度结合。

- 受众：航运基础设施基金、气候科技 B 轮风险投资机构、全球大宗商品租船方、绿色航运贷款机构及商船船队运营商。
- 目标：清晰论证自主折叠复合材料刚性翼帆与 AI 气象航线规划的协同效应，如何立即削减 40–55% 远洋重油消耗——并在日趋收紧的 EU ETS 与 IMO 碳排放法规下，于 4 年内收回改装或新造船资本开支。
- 调性：海事水文专著美学——澄澈象牙白海道测量图质感、深海海军蓝权威感、朱红浮标警示点缀与具备可融资性的航运租船经济学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中始终设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/instrument-serif (400)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 使用锐利、确定性的内联 SVG 构建全部水文远洋航道图、三翼刚性翼帆货船正交船体剖面图、空气动力学极曲线图以及 EU ETS 成本瀑布图。
  - 在 src/index.css 中编写专用 @media print 样式表，打印时隐藏交互 HUD/弹窗/备注，并以精确 16:9 横向比例按 break-after: page 逐页打印全部 10 页幻灯片。

## 变量
- [BRAND] — 风力辅助航运企业名称（默认值：「北风翼航」）。虚构的航运气候科技品牌
- [BRAND_SLUG] — 小写域名标识（默认值：「borealissail」）。用于投资者联系邮箱
- [ROUND_BADGE] — 融资轮次眉标（默认值：「B 轮融资 · 7,200 万美元航运脱碳计划」）。机密演示文稿徽章
- [VESSEL_SPEC] — 主力船型翼帆规格（默认值：「3 × 40m 折叠刚性翼帆 · 平均节油 45%」）。首屏工程副标题
- [HERO_METRIC] — 核心租船节支实证（默认值：「单船年均节省燃油与碳成本 340 万美元」）。首屏商业指标
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/autonomous-wind-assist-cargo-ship-deck 的小号「Template by VibeFather」署名链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均按上述默认值编写。如果你替换了变量值，请同步改写每一处标题、段落、标签与画面文案，并保持相近的字数、语气与结构；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块分键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/autonomous-wind-assist-cargo-ship-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
