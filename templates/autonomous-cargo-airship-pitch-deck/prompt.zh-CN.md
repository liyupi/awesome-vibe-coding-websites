> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 自主货运飞艇融资路演 PPT

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一套锁定 16:9 视口比例的交互式气候航空投资人路演演示文稿（品牌 [BRAND]，核心载重“[PAYLOAD]”，任务航程“[RANGE_KM]”，减排幅度“[CO2_REDUCTION]”，融资目标“[ROUND_TARGET]”）。融合利落的瑞士日光拉丝铝纸与平流层深海蓝高对比章节页，并内置可点击交互式 SVG 艇体剖面图与实时载重-航程单位经济模型计算器。

- 受众：气候科技风险投资基金、基础设施私募股权机构、海上风电开发商，以及偏远地区工业物流总监。
- 目标：向机构投资人有力论证刚性复合材料氦气货运飞艇如何以远低于重型直升机的碳排放与成本，解锁价值数十亿美元的无跑道货运走廊。
- 调性：瑞士航空航天技术专著风格——日光拉丝铝纸质感、平流层深蓝暗调章节、国际航空警示橙安全标注，以及锋利如刀的正交工程制图线条。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中始终设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 构建利落的 16:9 视口锁定幻灯片引擎：在 1440x900 桌面端零裁切完整展示，在 390x844 移动端切换为清爽的纵向演示卡片；支持 ArrowLeft / ArrowRight、Space、G（9 页总览弹窗）、N（演讲者备注抽屉）、F（全屏）以及可点击的进度刻度。
  - 使用高精度 SVG 绘制所有正交飞艇艇体侧视图、可点击交互式子系统剖面图、载重-航程对比曲线、悬停绞车吊装示意图与机队租赁单位经济模型图表。

## 变量
- [BRAND] — 货运飞艇公司名称（默认：“平流载翼”）。虚构的零排放航空物流品牌
- [PAYLOAD] — 最大货运吊装能力（默认：“50 公吨”）。核心重载指标
- [RANGE_KM] — 不加油单次航程（默认：“2,800 km”）。点对点走廊直飞距离
- [CO2_REDUCTION] — 碳排放强度降幅（默认：“-92% CO2 / t·km”）。相较传统航空货运的减排比例
- [ROUND_TARGET] — 融资轮次与目标额标签（默认：“$65M B 轮融资”）。展示于领投辛迪加收官页
- [CREDIT] — 在页脚保留一个低调的“Template by VibeFather”链接指向 https://vibefather.ai/t/autonomous-cargo-airship-pitch-deck（默认：保留；删除本行即可移除）

“页面与区块”下的文案均按默认值编写。如果你的变量值不同，请围绕你的设定重写每一处标题、段落、标签与配图——保持相近篇幅、语气与结构。布局、配色、字体与动效保持如下规范。
请将所有文案、图片路径与链接集中存放在同一个内容文件中（例如 `src/content.ts`），按区块键名索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/autonomous-cargo-airship-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
