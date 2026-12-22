> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 手工锻造厨刀工坊

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
专为位于 [FORGE_CITY] 的虚构日系北欧联合锻刀工作室 [BRAND] 打造的感官直营锻造旗舰店，专注于小批量大马士革折叠钢手工厨刀。开篇以极具张力的全出血低调暗光首屏引入，湿润黑石板上的大马士革主厨刀微距摄影（./images/hero-damascus-knife.webp）奠定沉稳气场，左侧留出静谧的黑曜石空间承载 Fraunces 展示排版、钢材合金与洛氏硬度读数，并直达「刀身几何与开刃剖面检视器」与「手工锻造系列」。随后层层递进：标志性的「互动刀身几何与开刃剖面检视器」（在 5 种刀型轮廓间自由切换——210mm 牛刀 Gyuto、175mm 剑型文化刀 K-Tip Bunka、165mm 菜切 Nakiri、240mm 筋引切片刀 Sujihiki、130mm 佩蒂水果刀 Petty——实时观看利落的 SVG 刀身横截面开刃图与刀背至刀刃渐薄曲线动态形变，并同步展示洛氏 HRC 硬度表、开刃角度、重心平衡点 mm、刀身重量 g 与适配食材场景）；精选「五刀手工锻造系列」（每张卡片均支持访客挑选八角木柄材质——炭烧桧木、熏制核桃木、远古沼泽橡木——实时更新价格并直接加入持久化至 localStorage 的侧滑式「工坊购物袋抽屉」，同步维护数量与小计）；三章节「锻造与冶金工艺图志」（炭火锻打熔接、67 层酸蚀钢纹肌理、陶瓷砥石研磨仪式）；以及「批次锻造台账与终身邮寄复磨服务规程」。

- 目标受众：独立厨刀锻造匠人、大马士革手工刀工坊、日式精品厨具买手店及奢华料理器物电商。
- 建设目标：借助美术馆级暗石板摄影与交互式冶金开刃探索器，让专业主厨与刀器藏家切身感受重心平衡、钢材造诣与炉火锻造的严谨纪律。
- 风格基调：克制自律、炉火淬炼、利落如刃、极致触感——京都砥石之静气交融北欧钢铁工艺。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入 @fontsource/fraunces (400, 500, 600, 700)、@fontsource/dm-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部品牌变量、5 套刀身几何数据集（开刃角度、HRC、刀背渐薄 mm、重心平衡点 mm、重量 g）、5 款锻造系列 SKU 及其 3 种木柄选项、3 大锻造工艺阶段与砥石目数养护步骤统一存放在 src/content.ts 中。
  - 将全部 6 张生成摄影图片下载至 public/images/，并通过 ./images/<file> 相对路径引用。

## 变量
- [BRAND] — 锻刀工坊名称（默认：「黑川与北」）。虚构手工锻造厨刀工作室名称
- [FORGE_CITY] — 锻造城市（默认：「武生与马尔默」）。虚构工坊所在地
- [HERO_HEADLINE] — 首屏主标题（默认：「六十七层折叠淬火，锻就一生锋芒。」）。6–10 词（中文约 12–20 字）利落锻刀主标题
- [FLAGSHIP_PRICE] — 210mm 牛刀零售价（默认：「$420」）。旗舰主厨刀零售定价
- [FORGE_EMAIL] — 工坊联系邮箱（默认：「forge@kurokawanord.example」）。虚构锻造工坊客服邮箱
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/hand-forged-culinary-knife-atelier（默认：是；删除本行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步重写每一处标题、段落、标签与配图描述——保持相同的篇幅、语气与结构；布局、配色、字体与动效则严格按规范保留。
请将所有文案、图片路径与链接集中在单一内容文件中（例如 `src/content.ts`），按区块分键管理，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/hand-forged-culinary-knife-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
