> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 城市降温超级街区路演幻灯片

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互保持不变。

## 简介
一套 10 页 16:9 日光北欧建筑城市主义路演幻灯片，专为 [BRAND] 打造（「[DISTRICT_SPEC]」、「[CLIMATE_GOAL]」、「[PLAN_EDITION]」）。内置实时交互式街道剖面树冠遮荫与热岛降温模拟器 SVG、3x3 超级街区交通稳静化总平图 SVG，以及交互式市政 CAPEX 投入与沿街商业客流回报测算模型。

- 目标受众：城市市长、城市设计委员会、绿色市政债券承销商、建筑规划事务所以及城市综合体开发商。
- 核心目标：以直观可视化方式论证如何通过将街区内部机动车道改造为绿荫透水步行广场，使城市街区峰值降温 4–5°C，同时显著提升底商客流与营业额并大幅减少内涝损失。
- 整体调性：阳光北欧建筑明澈风——温润的石灰岩纸感、沉稳质朴的林松树冠绿、暖意陶土铺装与清晰坦诚的市政指标。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 加载相对路径 ./assets/... 脚本与样式表（严禁使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 将 1440x900 桌面端视口干净锁定为严格零溢出的 16:9 舞台，支持 Left/Right/Space/Home/End 快捷键、幻灯片总览网格（'G'）、演讲者备注（'N'），并在 390x844 移动端转为整洁的纵向幻灯片序列。

## 变量
- [BRAND] — 城市建筑规划事务所名称（默认值：「北欧筑城」）。虚构的北欧城市规划设计机构
- [BRAND_SLUG] — 小写域名标识（默认值：「nordplan」）。用于市政合作咨询邮箱
- [DISTRICT_SPEC] — 街区范围摘要（默认值：「3×3 市政超级街区 · 38 公顷 · 14,200 名居民」）。封面场地遥测信息
- [CLIMATE_GOAL] — 微气候降温核心目标（默认值：「峰值街道降温 -4.8°C · 82% 雨水就地蓄滞」）。首屏核心成效标语
- [PLAN_EDITION] — 总体规划页眉标签（默认值：「城市降温总体规划 · 第二版」）。不含公历年份的版本徽章
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/urban-cooling-superblock-pitch-deck（默认：保留；删除此行即可移除）

「页面与区块」下的示例文案均基于默认值编写。如果你的变量取值不同，请对应重写每一处标题、段落、标签与配图内容——保持同等字数长度、语调与结构。布局、配色、字体与动效保持原样不变。
将所有文案、图片路径与链接集中管理在一个内容文件中（例如 `src/content.ts`），并按区块分类键值，方便后续在不改动组件代码的情况下直接替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/urban-cooling-superblock-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
