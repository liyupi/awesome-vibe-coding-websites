> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 地热锂卤水提案演示

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互保持不变。

## 简介
一套视口锁定 16:9 的交互式地热直接提锂（DLE）商业计划书演示文稿（品牌 [BRAND]，回收率「[RECOVERY_RATE]」，提取周期「[CYCLE_TIME]」，纯度等级「[PURITY_GRADE]」，融资轮次「[ROUND_TARGET]」）。将阳光盐湖石灰岩纸面质感与深邃地热矿脉青绿章节相结合，内置可交互的闭环卤水工艺原理图与实时碳酸锂当量（LCE）单吨成本测算器。

- 目标受众：气候基础设施基金、电池供应链投资人、矿权合作方以及工业能源企业高管。
- 核心目标：直观呈现模块化闭环地热提锂技术如何将提锂周期从 18 个月缩短至数小时，且彻底告别蒸发盐田。
- 整体调性：矿物科学机构专著风——明亮的盐湖石灰岩底色、深邃地热青绿强调色、氧化铜热交换器高亮色，以及极致利落的瑞士网格数据表。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 加载相对路径 ./assets/... 脚本与样式表（严禁使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 构建适配 1440x900 桌面端的视口锁定 16:9 幻灯片引擎（零裁切、无内部滚动条），并在 390x844 移动端自适应为纵向滑卡布局；支持 ArrowLeft/ArrowRight、Space、Home、End 键盘导航、触摸滑动、G（10 页缩略图总览网格）、N（演讲者备注抽屉 + 实时演讲计时器）、F（全屏模式）以及 `@media print` 一页一帧横向 PDF 打印导出。
  - 使用确定性 SVG 精确绘制全部工艺原理图与数据图表：可交互的 5 阶段闭环地热卤水流程图、DLE 对比蒸发盐田与锂辉石成本曲线、纯度化验账本以及模块化撬装单元布局图。

## 变量
- [BRAND] — 直接提锂企业名称（默认值：「盐源锂业」）。虚构的清洁矿物提取品牌
- [RECOVERY_RATE] — 直接提锂回收率（默认值：「94.2% 直接提锂回收率」）。展示于封面主视觉与工艺遥测面板
- [CYCLE_TIME] — 提取周期优势（默认值：「6 小时对比 18 个月」）。对比传统太阳蒸发盐田的速度优势
- [PURITY_GRADE] — 电池级纯度化验指标（默认值：「99.94% 电池级碳酸锂」）。重点呈现于纯度化验单页面
- [ROUND_TARGET] — 融资轮次标签（默认值：「5800 万美元 B 轮股权融资」）。展示于结尾联合投资页
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/geothermal-lithium-brine-deck（默认：保留；删除此行即可移除）

「页面与区块」下的示例文案均基于默认值编写。如果你的变量取值不同，请对应重写每一处标题、段落、标签与配图内容——保持同等字数长度、语调与结构。布局、配色、字体与动效保持原样不变。
将所有文案、图片路径与链接集中管理在一个内容文件中（例如 `src/content.ts`），并按区块分类键值，方便后续在不改动组件代码的情况下直接替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/geothermal-lithium-brine-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
