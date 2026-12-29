> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 新中式当代茶室沙龙与器物画廊官网

请严格按照下方规范构建本网站。用你自己的内容替换方括号中的 [VARIABLES] 变量，其余视觉系统、布局、字体与动效规范保持不变。

## 简介
融合新中式美学与柴烧陶艺画廊气质的当代茶室沙龙旗舰官网。以宣纸象牙白为基底，搭配松烟墨蓝排版、朱砂印红与龙泉青瓷绿点缀，集成定制茶器摄影、支持实时倒计时的交互式工夫泡茶指南、可筛选的柴烧器物画廊抽屉以及私享庭院茶席预约。

- 目标受众：精品原叶茶藏家、柴烧器物与手工艺爱好者、注重空间审美的城市访客，以及预订静谧私享茶席的宾客。
- 核心目标：传递东方文化厚度与克制的视觉权威感，同时引导访客沉浸探索工夫泡茶工艺、鉴赏柴烧器物并完成私享庭院预约。
- 品牌语气：清雅、克制、富有书卷气与温润待客之道——以现代设计的精准清晰致敬古典纸墨气韵。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/noto-serif (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保静态构建产物在相对路径下无误解析。
  - 在 src/main.tsx 中引入 @fontsource/noto-serif (400, 500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600) 与 @fontsource/ibm-plex-mono (400, 500)，并在 tailwind.config.ts 中完成字体映射。
  - 将全部茶品名录、工夫泡茶参数表、柴烧器物馆藏、庭院包厢信息、FAQ 与本地图片路径集中维护于 src/content.ts。
  - 将最新一次庭院茶席预约请柬与收藏的器物鉴赏意向持久化存储在基于 [BRAND] 派生的 localStorage 键下。

## 变量
- [BRAND] — 茶室沙龙名称（默认值：「青岚茶馆」）。虚构的新中式当代茶室与器物沙龙名称
- [DISTRICT] — 所在城市与街区（默认值：「杭州西湖麓」）。显示于顶栏与庭院地址中
- [TAGLINE] — 首屏诗意导语（默认值：「甄选高山春茶与柴烧粗陶，安放于一方宣纸光影与竹影流转的静谧庭院之中。」）。精炼的东方意境阐述
- [TEA_MASTER] — 驻馆主理茶师（默认值：「沈文渊」）。泡茶参数笔记中署名的虚构茶师姓名
- [PRIMARY_CTA] — 首屏主行动按钮（默认值：「预约庭院私席」）。平滑滚动至私享庭院预约工作台
- [CREDIT] — 在页脚保留一处小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/neo-chinese-contemporary-tea-house-salon（默认保留；如不需要可删除此行）

下方「页面与区块」中的示例文案均按默认变量编写。若你替换了变量值，请同步改写每一处标题、段落、标签与配图说明，保持相近字数、语气与结构；布局、配色、字体与动效严格沿用本规范。
请将全部文案、图片路径与链接按区块键名集中存放在单个内容文件（如 `src/content.ts`）中，以便后续无需改动组件代码即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/neo-chinese-contemporary-tea-house-salon?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
