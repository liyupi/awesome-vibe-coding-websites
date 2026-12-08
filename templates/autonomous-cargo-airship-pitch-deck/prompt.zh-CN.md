> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 自主货运飞艇路演幻灯片

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简报
一个锁定视口的 16:9 交互式气候航空投资者路演演示文稿（[BRAND]，主标题载荷 '[PAYLOAD]'，任务航程 '[RANGE_KM]'，减排量 '[CO2_REDUCTION]'，融资目标 '[ROUND_TARGET]'）。将清晰的瑞士日光铝纸质感与平流层海军蓝对比幻灯片相结合，配有交互式 SVG 船体剖面图和实时载荷-航程单位经济性计算器。

- 受众：气候科技风险投资基金、基础设施私募股权、海上风电开发商以及偏远工业物流负责人。
- 目标：说服机构投资者相信，刚性复合材料氦气货运飞艇能以直升机排放和成本的一小部分，开辟数十亿美元级的无需跑道货运走廊。
- 基调：瑞士航空航天技术专著——拉丝日光铝纸、平流层海军蓝深色章节、国际航空橙色安全标注，以及锐利的正交工程线条。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在桌面端（1440x900 零裁剪）构建一个清晰的、视口锁定的 16:9 幻灯片引擎，在移动端（390x844）构建干净的堆叠式演示卡片，支持 ArrowLeft/ArrowRight、Space、G（9 张幻灯片概览模态框）、N（演讲者备注抽屉）、F（全屏）以及可点击的进度刻度。
  - 用精确的 SVG 绘制所有正交飞艇船体立面图、可交互点击的子系统剖面图、有效载荷与航程对比曲线、悬停绞车起重机示意图，以及机队租赁单位经济性图表。

## 变量
- [BRAND] — 货运飞艇公司名称（默认：“StratoLifter”）。虚构的零排放航空航天物流品牌
- [PAYLOAD] — 最大货物提升能力（默认：“50 Metric Tons”）。标题中的重载指标
- [RANGE_KM] — 不加油飞行航程（默认：“2,800 km”）。点对点走廊距离
- [CO2_REDUCTION] — 碳强度降低幅度（默认：“-92% CO2 / t·km”）。与传统航空货运相比
- [ROUND_TARGET] — 融资轮次标签（默认：“$65M Series B”）。显示在银团交割幻灯片上
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/autonomous-cargo-airship-pitch-deck（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/autonomous-cargo-airship-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
