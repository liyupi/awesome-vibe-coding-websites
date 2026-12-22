> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 机械制表工坊

严格按照以下说明构建本网站。请将 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互保持原样。

## 简介
为坐落于 [VALLEY_CITY] 的虚构瑞士独立机械制表工坊 [BRAND] 打造博物馆级旗舰官网，重点呈现旗舰腕表 [REFERENCE_NAME]。页面开篇以令人难忘的戏剧化微距主视觉拉开帷幕，在深邃板岩背景上展示一枚无品牌标识、纯手工润饰的镂空机械腕表，搭配考究的衬线排版、机芯参数栏（`Cal. V-04 手动上链 · 96 小时双发条盒 · 年产 28 枚`），以及直达「机芯探索器」与「藏家配额申请」弹窗的快捷入口。随后流畅串联四大核心篇章：标志性的交互式 SVG 机芯与复杂功能探索器（定制矢量机芯结构图，内含 4 个可点击机械热点——无卡度游丝摆轮、串联双发条盒、手工倒角德银夹板、硅质擒纵轮，并配有可播放/暂停的 21,600 vph 擒纵律动视效与毫米级打磨参数）、交互式表盘与表带定制器（支持在 3 款表盘工艺——曜石分区盘、霜纹三文鱼金盘、银质大明火珐琅盘，以及 3 款马鞍缝线皮质表带之间自由切换，实时更新规格卡片、预估配额批次，并将所选配置自动预填至基于 localStorage 持久化的私人配额预约弹窗）、传统手工润饰微距画廊（6 张风格统一的工作室实拍质感摄影），以及独立制表专论。

- 目标受众：独立制表师、高级制表工坊、奢华机械腕表新品发布团队，以及精密微机械工程工作室。
- 核心目标：摒弃浮夸奢华套路，以克制深沉的叙事传递百年传承的机械热忱、手工内角倒角（Anglage）工艺与稀缺藏家格调。
- 整体基调：庄重虔诚、微米级机械精度、沉静笃定的日内瓦独立工坊权威感。

## 技术栈
- 前端框架：Vite 5 + React 18 + TypeScript
- 样式方案：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建产物：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入 @fontsource/cormorant-garamond（400、500、600）、@fontsource/dm-sans（400、500、600）与 @fontsource/jetbrains-mono（400、500）。
  - 将所有工坊变量、4 个机芯机械热点、3 款表盘与 3 款表带定制选项、4 项手工润饰工艺、3 篇制表专论以及配额申请选项统一维护在 src/content.ts 中。
  - 将全部 6 张生成摄影图片下载至 public/images/，并通过 ./images/<file> 路径引用。

## 变量
- [BRAND] — 制表工坊名称（默认值：「沃谢父子表坊」）。虚构的独立制表工坊名称
- [REFERENCE_NAME] — 旗舰腕表型号（默认值：「Ref. 04 天文台精密时计」）。虚构的腕表型号命名
- [HERO_HEADLINE] — 首屏主标题（默认值：「二百八十枚手工倒角零件，调校至静谧无声。」）。6–10 字左右的诗意制表主标题
- [VALLEY_CITY] — 工坊所在山谷 / 城市（默认值：「瓦尔德特拉韦尔 · 瑞士」）。虚构的瑞士制表小镇
- [ATELIER_EMAIL] — 藏家专线邮箱（默认值：「atelier@vaucherfils.example」）。虚构的藏家配额咨询邮箱
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/mechanical-watchmaker-atelier（默认：是；删除本行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。若你替换了变量值，请按相同的长度、语气与结构重写每一处标题、段落、标签与配图说明；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），并按区块建立键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/mechanical-watchmaker-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
