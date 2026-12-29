> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 阿尔卑斯私汤温泉酒店官网

请严格按照下方规范构建本网站。用你自己的内容替换方括号中的 [VARIABLES] 变量，其余视觉系统、布局、字体与动效规范保持不变。

## 简介
采用雪花石雕塑感美学的建筑级阿尔卑斯私汤温泉秘境与精品酒店旗舰官网。整站融合定制日光石材蒸汽摄影、交互式私汤套房参数对比矩阵、含疗愈加购项的实时季节入住估算器、六幕全天候温泉疗愈日程，以及本地入住问询单生成体验。

- 目标受众：注重建筑质感与私密疗愈的高端旅行者、建筑审美爱好者、寻求私人温泉套房的伴侣以及静修策划者。
- 核心目标：传递建筑静谧感与天然矿泉真实质感，同时让宾客轻松对比私汤套房并即时估算不同季节的入住预算。
- 品牌语气：沉静、建筑化、清冽而富疗愈力——唤起温润洞石、袅袅温泉蒸汽与静谧山谷空气的感官体验。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，实现可移植静态部署。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (400, 500, 600)、@fontsource/dm-sans (400, 500, 600, 700) 与 @fontsource/ibm-plex-mono (400, 500)，并在 Tailwind 配置中完成字体族映射。
  - 将全部酒店文案、套房规格、季节房价系数、泉水矿物质分析、温泉疗愈日程章节、FAQ 及本地图片路径统一存放在 src/content.ts 中。
  - 将入住估算器选项及生成的本地入住问询单持久化保存至基于 [BRAND] 派生的 localStorage 键中。

## 变量
- [BRAND] — 温泉酒店品牌名（默认值：「阿尔维隆温泉秘境」）。虚构的阿尔卑斯私汤温泉酒店名称
- [REGION] — 所在山谷与海拔（默认值：「恩加丁山谷 · 海拔 1,840m」）。地点与海拔标注
- [TAGLINE] — 首屏秘境宣言（默认值：「十六间整石雕刻石灰岩套房，每席皆引山泉私汤入户，独享无遮挡冰川山谷天际线。」）。简洁克制的建筑导语
- [SPRING_TEMP] — 泉眼实时水温标识（默认值：「40.6°C 天然矿泉裂隙」）。展示于首屏徽标与矿泉数据条
- [PRIMARY_CTA] — 首屏主行动按钮（默认值：「定制入住预算」）。点击平滑滚动至实时季节入住估算器
- [CREDIT] — 在页脚保留一处小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/alpine-private-hot-spring-hotel-website（默认保留；如不需要可删除此行）

下方「页面与区块」中的示例文案均按默认变量编写。若你替换了变量值，请同步改写每一处标题、段落、标签与配图说明，保持相近字数、语气与结构；布局、配色、字体与动效严格沿用本规范。
请将全部文案、图片路径与链接按区块键名集中存放在单个内容文件（如 `src/content.ts`）中，以便后续无需改动组件代码即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/alpine-private-hot-spring-hotel-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
