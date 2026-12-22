> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 地热基载电站路演 Deck

请严格按照下方说明构建此网站。将所有 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
面向 [BRAND]（“[ROUND_BADGE]”、“[TECH_THESIS]”、“[HERO_METRIC]”）的 10 页 16:9 增强型地热基载电站融资路演 Deck。将深层地球地质工程原理图与交互式井深热储浏览器及实时 AI 数据中心 PPA LCOE 财务模拟器有机结合。

- 受众：气候基础设施基金、超大规模数据中心购电方、项目融资银行及深科技 B 轮投资人。
- 目标：证明新一代定向钻井与双工质闭环地热能够在电网受限的 AI 数据中心走廊正下方，以极具竞争力的 LCOE 稳定供应 24/7 零碳基载电力。
- 调性：工业地球能源专著风格——沉稳权威的深玄武岩工程精度、炽热岩浆热能视觉焦点，以及可融资级项目财务严谨度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 使用清晰确定性的内联 SVG 构建所有地质剖面图、地下井筒示意图、鸭子曲线图表及财务柱状图（零外部图片或 CDN 依赖）。
  - 在 src/index.css 中包含专用 @media print 样式表，隐藏交互式 HUD、弹窗与演讲者备注，并以 16:9 横向比例与 break-after: page 清晰打印全部 10 页幻灯片。

## 变量
- [BRAND] — 地热能源公司名称（默认：“炽核地热能源”）。虚构的深科技地热品牌
- [BRAND_SLUG] — 小写域名标识（默认：“calderacore”）。用于投资人关系邮箱地址
- [ROUND_BADGE] — 融资轮次眉标（默认：“B 轮 · 1.25 亿美元基载扩张”）。保密路演 Deck 标签
- [TECH_THESIS] — 核心钻井与闭环路线（默认：“5.2 km 超高温干热岩闭环 · 97% 容量因子”）。封面技术副标题
- [HERO_METRIC] — 核心 LCOE 与签约装机容量（默认：“$44/MWh 平准化度电成本 · 380 MW 数据中心 PPA”）。封面商业佐证
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/geothermal-baseload-power-plant-deck 的小型 “Template by VibeFather” 链接（默认：yes；删除此行可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与配图，保持相同篇幅、语气与结构。布局、配色、字体与动效保持如下规范。
请将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/geothermal-baseload-power-plant-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
