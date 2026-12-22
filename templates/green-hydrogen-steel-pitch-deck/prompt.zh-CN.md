> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 绿氢钢铁融资路演

请严格按照以下说明构建此网站。用你的内容替换 [VARIABLES]，其余部分保持不变。

## 简介
面向 [BRAND]（“[MILL_SPEC]”、“[RAISE_BADGE]”、“[OFFTAKE_METRIC]”）的 10 页 16:9 铸造专著风格绿氢直接还原铁（H₂-DRI）与电弧炉炼钢融资路演演示文稿。核心亮点包括交互式高炉 vs 绿氢直接还原铁碳排放瀑布图 SVG、正交氢气竖炉剖面图，以及实时碳边境调节关税与钢厂 EBITDA 测算器。

- 受众：基础设施与气候股权基金、欧洲汽车主机厂钢材采购方、主权绿色银行以及风电塔筒制造商。
- 目标：论证将绿氢电解设施与高品位铁矿及水电同址布局，如何把碳排降低 96% 的绿钢转化为具备关税壁垒优势的工业复利资产。
- 调性：庄重宏大的北欧工业铸造清晰感——深色坩埚铸铁权威感、熔融琥珀橙点缀、严谨冶金化学计量逻辑与机构级项目融资规范。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中始终设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（500、600、700）、@fontsource/inter（400、500、600、700）与 @fontsource/jetbrains-mono（400、500、600）。
  - 在桌面端 1440x900 视口下严密锁定无溢出 16:9 演示舞台，支持 Left/Right/Space/Home/End 快捷键、幻灯片总览网格（'G'）、演讲者备注（'N'），并在移动端 390x844 下自适应切换为纵向幻灯片堆叠布局。

## 变量
- [BRAND] — 绿钢钢厂名称（默认值：「北铁绿钢」）。虚构的零煤炼钢企业
- [BRAND_SLUG] — 小写域名标识（默认值：「nordferrum」）。用于项目融资联系邮箱
- [MILL_SPEC] — 年产能与碳强度指标（默认值：「180 万吨/年 H₂-DRI + 电弧炉 · 范围 1–2 减碳 96%」）。封面工程遥测参数
- [RAISE_BADGE] — 融资简报胶囊标签（默认值：「项目融资路演 · C 轮 1.45 亿欧元」）。不含日历年份的封面徽章
- [OFFTAKE_METRIC] — 签约需求证明（默认值：「已锁定 68% 多年期汽车与轨交长协采购」）。核心可融资性信号
- [CREDIT] — 在页脚保留一个轻巧的「Template by VibeFather」链接指向 https://vibefather.ai/t/green-hydrogen-steel-pitch-deck（默认值：yes；删除此行即可移除）

「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相同的篇幅、语气与结构重写每一条标题、段落、标签和配图说明；布局、色彩、字体和动效保持不变。
将所有文案、图片路径和链接统一存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/green-hydrogen-steel-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
