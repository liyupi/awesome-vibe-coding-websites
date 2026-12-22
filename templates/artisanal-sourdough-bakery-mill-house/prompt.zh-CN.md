> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 手工酸种面包石磨坊

请严格按照下方说明构建该网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
为 [BRAND]（[CITY_NEIGHBORHOOD]）打造一座沐浴在晨光中的编辑感美食网站——这是一家由主理烘焙师 [HEAD_BAKER] 掌勺的小批次石磨手工酸种面包坊，招牌力作为 [SIGNATURE_LOAF]（营业时间：[OPEN_HOURS]）。全站以 4 幅日光纪实美食摄影为核心锚点，融合交互式分时段出炉时刻表、4 种古法谷物面粉含水率探索器，以及晨间自提 / 咖啡馆批发礼盒订单计算器。

- 受众：社区手工面包爱好者、精品咖啡馆批发采购负责人与美食文化旅行者。
- 目标：在首屏即刻传递令人难以抗拒的焦脆外壳与蜂窝气孔工艺质感，同时让顾客轻松查看当日分批出炉时间并组合晨间预订清单。
- 语调：温暖日光的饮食志编辑美学——肌理纸张、窑烤陶土色表皮、诚恳手作匠心，杜绝千篇一律的餐饮模板陈词。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 始终输出相对路径 ./assets/...
  - 将全部 4 幅托管实拍摄影底片从 https://media.vibefather.ai/assets/9428890a-2882-4bd6-949b-aec57454b965/ 下载至 public/images/，并通过相对路径 ./images/... 引用
  - 在 src/main.tsx 中本地引入 @fontsource/fraunces（400、500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）与 @fontsource/jetbrains-mono（400、500）
  - 将面包坊故事、分时段出炉排班、4 种石磨谷物档案、面包菜单与自提时段全部集中存放在 src/content.ts 中，并与 [BRAND]、[CITY_NEIGHBORHOOD]、[HEAD_BAKER]、[OPEN_HOURS]、[SIGNATURE_LOAF] 联动；顾客的预订提篮状态持久化至 localStorage

## 变量
- [BRAND] — 面包坊名称（默认：「石磨与炉火」）。虚构的酸种烘焙坊名称
- [CITY_NEIGHBORHOOD] — 街区副标题（默认：「河畔市集 · 石磨坊与烘焙屋」）。展示在顶部报头中
- [HEAD_BAKER] — 主理烘焙师姓名（默认：「林微 & 陈默」）。虚构的烘焙坊创始人
- [OPEN_HOURS] — 每周营业时间（默认：「周三至周日 · 07:00 至售罄」）。展示在顶栏与探店区块中
- [SIGNATURE_LOAF] — 招牌窑烤面包（默认：「36 小时红法夫乡村酸种面包」）。首屏主推手工面包
- [CREDIT] — 在页脚保留一行小巧的「Template by VibeFather」链接并指向 https://vibefather.ai/t/artisanal-sourdough-bakery-mill-house（默认：保留；删除本行即可移除）

「页面与区块」中的文案均按默认值编写。若你的变量值不同，请按相同长度、语调与结构改写每一处标题、段落、标签与图示说明；布局、色彩、排版与动效保持原样。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），并按区块作为键名组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/artisanal-sourdough-bakery-mill-house?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
