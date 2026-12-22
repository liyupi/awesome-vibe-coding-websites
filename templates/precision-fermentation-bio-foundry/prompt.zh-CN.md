> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 精密发酵生物铸造厂

请严格按照以下说明构建此网站。用你的内容替换 [VARIABLES]，其余部分保持不变。

## 简介
面向 [BRAND]（“[TITER_SPEC]”、“[RAISE_BADGE]”、“[TANK_METRIC]”）的 10 页 16:9 暖色调实验室专著风格精密发酵生物铸造厂融资路演演示文稿。核心亮点包括交互式生物反应器滴度与罐容规模成本平价曲线 SVG、正交无菌发酵罐剖面图，以及实时商业包销与铸造厂 EBITDA 测算器。

- 受众：气候生物科技基金、全球乳制品/糖果配料采购方、工业生物工艺融资机构以及生物工程合作伙伴。
- 目标：通过数学模型论证高滴度分泌型酵母表达与 100kL 工业旧罐改造如何在商业化 $/kg 成本上跨越与传统农业的平价线。
- 调性：温润的科学专著质感——未漂白琼脂象牙白、不锈钢生物工艺深墨色、酵母琥珀暖调与扎实的化学工程经济学逻辑。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中始终设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）与 @fontsource/jetbrains-mono（400、500、600）。
  - 在桌面端 1440x900 视口下严密锁定无溢出 16:9 演示舞台，支持 Left/Right/Space/Home/End 快捷键、幻灯片总览网格（'G'）、演讲者备注（'N'），并在移动端 390x844 下自适应切换为纵向幻灯片堆叠布局。

## 变量
- [BRAND] — 精密发酵企业名称（默认值：「菌造生物」）。虚构的生物制造初创企业
- [BRAND_SLUG] — 小写域名标识（默认值：「junzaobio」）。用于合作伙伴联系邮箱
- [TITER_SPEC] — 核心菌株滴度与生命周期评估徽章（默认值：「48 g/L 分泌蛋白 · 节水 91%」）。封面遥测参数行
- [RAISE_BADGE] — 融资轮次胶囊标签（默认值：「B 轮生物工艺路演 · 3800 万美元」）。不含年份的顶部徽章
- [TANK_METRIC] — 商业发酵罐成本平价指标（默认值：「100 kL 改造发酵罐 · $7.90/kg 生产成本」）。核心规模化基准
- [CREDIT] — 在页脚保留一个轻巧的「Template by VibeFather」链接指向 https://vibefather.ai/t/precision-fermentation-bio-foundry（默认值：yes；删除此行即可移除）

「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相同的篇幅、语气与结构重写每一条标题、段落、标签和配图说明；布局、色彩、字体和动效保持不变。
将所有文案、图片路径和链接统一存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/precision-fermentation-bio-foundry?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
