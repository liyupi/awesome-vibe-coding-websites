> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 绿氢钢铁推介演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简报
一份 10 页、16:9 的铸造厂专题绿色氢基 DRI 与电弧炉炼钢路演幻灯片，面向 [BRAND]（'[MILL_SPEC]'、'[RAISE_BADGE]'、'[OFFTAKE_METRIC]'）。包含一个交互式高炉 vs H₂-DRI CO₂ 瀑布图 SVG、一个正交氢基竖炉剖视图，以及一个实时碳边境关税与钢厂 EBITDA 建模器。

- 受众：基础设施与气候权益基金、欧洲汽车 OEM 钢材买家、主权绿色银行，以及风力发电机塔筒制造商。
- 目标：展示将绿色氢电解与高品位铁矿石和水电共址布局，如何把碳排低 96% 的钢材转化为具关税优势的工业复利型企业。
- 基调：宏伟的北欧工业铸造厂清晰感——深色坩埚铁般的权威感、熔融琥珀色点缀、精准的冶金化学计量，以及机构级金融严谨性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 将桌面端 1440x900 视口干净地锁定到零溢出的 16:9 舞台中，支持 Left/Right/Space/Home/End 键、幻灯片概览网格（'G'）、演讲者备注（'N'），以及在 390x844 移动端上的响应式垂直幻灯片堆叠。

## 变量
- [BRAND] — 绿色钢铁厂名称（默认："NordFerrum"）。虚构的零煤钢铁制造商
- [BRAND_SLUG] — 小写域名标识（默认："nordferrum"）。用于项目融资邮件
- [MILL_SPEC] — 年产能与碳强度（默认："1.8 Mt/yr H₂-DRI + EAF · -96% Scope 1–2 CO₂"）。封面工程遥测信息
- [RAISE_BADGE] — 融资简报胶囊标签（默认："Project Finance Brief · €145M Series C"）。封面徽章，不含年份
- [OFFTAKE_METRIC] — 已签约需求证明（默认："68% Multi-Year Auto & Rail Offtake Locked"）。关键可融资性信号
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/green-hydrogen-steel-pitch-deck（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/green-hydrogen-steel-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
