> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 匠人清酒酿造品鉴馆

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为位于 [BREWERY_REGION] 的虚构高山清酒酿造藏与桧木品鉴馆 [BRAND] 打造的静谧编辑风品牌旗舰网站。开篇以低调沉静的暗光全出血首屏引入：湿润黑玄武岩之上静置粗陶德利酒壶与一对白瓷猪口酒杯（./images/hero-sake-basalt.webp），左侧预留炭烧杉木色调的从容留白，承载 Fraunces 展示排版、高山泉水矿物质读数，并直达「精米步合与饮温配对探索器」及「桧木吧台品鉴套组预约」。整体沿循极具仪式感的叙事动线展开：标志性的「互动精米步合（Seimaibuai）与饮温配对探索器」（支持在 5 档精米等级间切换——70% 木桶纯米、60% 高山特别纯米、50% 雪融吟酿、35% 传承大吟酿、23% 秘藏雫酒——并可在冰饮 8°C / 酒窖常温 15°C / 温燗 42°C 三档饮温间自由切换，实时观看 SVG 五维风味香气曲线在「吟酿花果香、米曲旨味、清冽矿感酸度、丝滑辛口、悠长余韵」之间平滑形变，同步联动 SVG 米粒研磨剖面图与下酒菜搭配建议）；「应季酒窖藏品」（4 款小批量季酿，详列日本酒度 SMV 辛口度、酸度、酒精度，并支持「加入品鉴套组」同步至持久化于 localStorage 的侧滑式品鉴预约抽屉）；三章节「酒藏匠艺专文」（杉木木桶发酵槽、蒸制古法酒米、高山雪融引水口）；以及「私享桧木品鉴室到访预约」区块。

- 目标受众：精酿清酒酒藏、手工酒饮品鉴室、传统日式料理工坊及高端款待业品牌旗舰。
- 建设目标：唤起冬日深山的静谧气韵、严谨酿造法度与质朴陶器触感，将有品位的访客转化为桧木吧台品鉴预约。
- 风格基调：沉静、冬日凛冽、内省冥想、匠人手作——建筑专著美学邂逅落雪无声的古老酒藏。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入 @fontsource/fraunces (400, 500, 600)、@fontsource/dm-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将所有品牌变量、5 档精米步合数据集、3 档饮温风味修正参数、4 款应季装瓶酒款及 3 个酒藏工艺章节统一存放在 src/content.ts 中。
  - 将全部 6 张生成摄影图片下载至 public/images/，并通过 ./images/<file> 相对路径引用。

## 变量
- [BRAND] — 清酒酿造藏名称（默认：「雪见酒藏」）。虚构高山清酒酿造藏与品鉴馆名称
- [BREWERY_REGION] — 高山酿造产区（默认：「信州高山雪谷」）。虚构山地酿酒产区
- [HERO_HEADLINE] — 首屏主标题（默认：「冬日雪融泉水，于百年杉桶中缓缓发酵。」）。6–10 词（中文约 12–20 字）诗意匠艺展示标题
- [FLIGHT_PRICE] — 品鉴套组价格（默认：「¥4,800」）。桧木吧台每位宾客品鉴套组价格
- [KURA_EMAIL] — 品鉴室预约邮箱（默认：「tasting@kurayukimi.example」）。虚构酒藏预约联系邮箱
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/artisan-sake-brewery-tasting-house（默认：是；删除本行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步重写每一处标题、段落、标签与配图描述——保持相同的篇幅、语气与结构；布局、配色、字体与动效则严格按规范保留。
请将所有文案、图片路径与链接集中在单一内容文件中（例如 `src/content.ts`），按区块分键管理，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/artisan-sake-brewery-tasting-house?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
