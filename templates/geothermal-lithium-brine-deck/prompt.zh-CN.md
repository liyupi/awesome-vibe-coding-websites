> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 地热锂卤水演示文稿

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个锁定视口的 16:9 交互式地热直接提锂路演演示文稿（[BRAND]，回收率 '[RECOVERY_RATE]'，循环时间 '[CYCLE_TIME]'，纯度 '[PURITY_GRADE]'，融资轮 '[ROUND_TARGET]'）。将阳光照射的盐滩石灰岩纸张质感与深部地热矿物青（mineral-teal）章节相搭配，配有交互式闭环卤水示意图和实时每吨 LCE 成本计算器。

- 受众：气候基础设施基金、电池供应链投资者、矿权合作伙伴和工业能源高管。
- 目标：展示模块化闭环地热提取如何将锂回收从 18 个月缩短至数小时，且零蒸发池。
- 基调：矿物科学机构专著风格——明亮的石灰岩盐滩底色、深部地热青（geothermal teal）点缀、氧化铜换热器高光，以及极清晰的瑞士风格表格。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个视口锁定的 16:9 幻灯片引擎，桌面端为 1440x900（零裁剪或内部滚动条），移动端为 390x844 的响应式垂直幻灯片卡片，支持 ArrowLeft/ArrowRight、Space、Home、End、触摸滑动、G（10 张幻灯片缩略图网格）、N（演讲者备注抽屉 + 实时演示计时器）、F（全屏），以及 @media print 每页一张幻灯片的横向 PDF 导出。
  - 用确定性 SVG 绘制所有流程示意图和图表：交互式 5 阶段闭环地热卤水流程图、DLE vs 蒸发池 vs 锂辉石成本曲线、纯度检测台账，以及模块化撬装布局。

## 变量
- [BRAND] — 直接提锂公司名称（默认："SalaraLith"）。虚构的清洁矿物提取品牌
- [RECOVERY_RATE] — 直接锂回收率（默认："94.2% Direct Li Recovery"）。显示在首屏和示意图遥测上
- [CYCLE_TIME] — 提取周期优势（默认："6 Hours vs 18 Months"）。与太阳能蒸发池的速度对比
- [PURITY_GRADE] — 电池级纯度检测值（默认："99.94% Battery Carbonate"）。在纯度账本幻灯片上突出显示
- [ROUND_TARGET] — 融资轮次标签（默认："$58M Series B Equity"）。显示在收尾银团幻灯片上
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接指向 https://vibefather.ai/t/geothermal-lithium-brine-deck（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/geothermal-lithium-brine-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
