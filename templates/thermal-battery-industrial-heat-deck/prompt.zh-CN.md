> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 热电池工业热力演示文稿

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一套锁定 16:9 视口比例的交互式工业储热融资路演演示文稿（品牌 [BRAND]，核心温度“[PEAK_TEMP]”，热往返效率“[ROUND_TRIP]”，单模块容量“[UNIT_MWH]”，目标轮次“[ROUND_TARGET]”）。在炽热耐火窑炭黑与建筑石灰岩日光浅底页面之间交替展开，内置可点击交互式 SVG 窑炉热芯剖面图与实时平准化供热成本（LCOH，$/MMBtu）工厂计算器。

- 受众：气候基础设施基金、工业脱碳私募股权机构、重工业能源总监以及电网调度规划师。
- 目标：用翔实数据证明固态耐火热砖电池在成本上优于天然气锅炉，并能全天候 24/7 稳定供应零碳蒸汽与高温工业工艺热。
- 调性：建筑窑炉技术专著风格——哑光耐火炭黑、温润石灰岩纸面、炽热熔炉琥珀色热力流线与利落的等宽工程数字。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中始终设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 构建视口锁定 16:9 宽屏幻灯片引擎：在 1440x900 桌面端零裁切且无内部滚动条，在 390x844 移动端切换为响应式的纵向演示卡片；支持 ArrowLeft / ArrowRight、Space、G（9 页总览弹窗）、N（演讲者备注抽屉）、F（全屏）以及可点击的进度刻度。
  - 全部可视化图表采用确定性 SVG 绘制：可点击耐火热砖窑炉剖面图、24 小时绿电充热与连续蒸汽放热曲线、交互式 $/MMBtu LCOH 与减碳测算器，以及工厂资本开支瀑布图。

## 变量
- [BRAND] — 热电池公司名称（默认：“窑储热能”）。虚构的工业热能存储品牌
- [PEAK_TEMP] — 耐火砖峰值工作温度（默认：“1,500 °C 热芯”）。核心高温供热指标
- [ROUND_TRIP] — 热能往返效率（默认：“97% 热效率”）。储热保热性能规格
- [UNIT_MWH] — 模块化储热单元容量（默认：“100 MWh-th / 模块”）。单模块工程规模
- [ROUND_TARGET] — 轮次融资目标（默认：“$55M B 轮融资”）。展示于收官分配页
- [CREDIT] — 在页脚保留一个低调的“Template by VibeFather”链接指向 https://vibefather.ai/t/thermal-battery-industrial-heat-deck（默认：保留；删除本行即可移除）

“页面与区块”下的文案均按默认值编写。如果你的变量值不同，请围绕你的设定重写每一处标题、段落、标签与配图——保持相近篇幅、语气与结构。布局、配色、字体与动效保持如下规范。
请将所有文案、图片路径与链接集中存放在同一个内容文件中（例如 `src/content.ts`），按区块键名索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/thermal-battery-industrial-heat-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
