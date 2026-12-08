> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 精密发酵生物铸造厂

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
一份 10 页、16:9 的暖色调实验室专著风格精密发酵生物铸造厂路演幻灯片，面向 [BRAND]（'[TITER_SPEC]'、'[RAISE_BADGE]'、'[TANK_METRIC]'）。包含一个交互式生物反应器滴度与罐体规模成本平价曲线 SVG、一个正交无菌发酵罐剖视图，以及一个实时商业承购与铸造厂 EBITDA 建模器。

- 受众：气候生物技术基金、全球乳制品/糖果配料买家、工业生物工艺融资方，以及生物工程合作伙伴。
- 目标：以数学方式证明高滴度分泌型酵母表达与改造 100kL 工业罐体如何跨越商业 $/kg 平价，与传统农业持平。
- 基调：温暖的科学专著式清晰感——未漂白的琼脂象牙色、不锈钢生物工艺墨色、琥珀色酵母暖意，以及扎实的化学工程经济学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 将桌面端 1440x900 视口干净地锁定到严格零溢出的 16:9 舞台中，支持 Left/Right/Space/Home/End 键、幻灯片概览网格（'G'）、演讲者备注（'N'），以及在 390x844 移动端上的响应式垂直幻灯片堆叠。

## 变量
- [BRAND] — 精密发酵公司名称（默认：“ZymCraft Bio”）。虚构的生物制造初创公司
- [BRAND_SLUG] — 小写域名标识（默认：“zymcraftbio”）。用于合作伙伴联系邮箱
- [TITER_SPEC] — 核心菌株滴度与 LCA 徽章（默认：“48 g/L Secreted Protein · -91% Water Footprint”）。封面遥测行
- [RAISE_BADGE] — 融资胶囊标签（默认：“Series B Bioprocess Brief · $38M”）。不含年份的页眉徽章
- [TANK_METRIC] — 商业罐体对标指标（默认：“100 kL Retrofit Vessels · $7.90/kg COGS”）。核心规模基准
- [CREDIT] — 在页脚保留一个小的“Template by VibeFather”链接，指向 https://vibefather.ai/t/precision-fermentation-bio-foundry（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/precision-fermentation-bio-foundry?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
