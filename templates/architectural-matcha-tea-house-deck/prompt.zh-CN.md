> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 建筑风抹茶茶室演示文稿

严格按照以下说明构建本网站。请将 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互保持原样。

## 简介
为 [BRAND] 打造的 10 页 16:9 实拍质感京都建筑风抹茶茶室品牌与门店扩张演示文稿（「[HARVEST_NOTE]」、「[ROUND_BADGE]」、「[HERO_METRIC]」）。全篇融合 4 张静谧建筑实拍图板、交互式日本单一产地茶种地图 SVG 以及实时旗舰店单店经济模型模拟器。

- 目标受众：消费与餐饮空间风险投资机构、商业地产合作伙伴、精品茶饮投资人及建筑空间设计负责人。
- 核心目标：将静谧极简的茶道建筑美学与扎实的单店年营收（AUV）、石磨零售茶罐毛利率以及高效门店四壁回本模型有机平衡。
- 整体基调：京都建筑专论美学——温润桧木暖意、澄澈祖母绿克制格调、严谨犀利的零售单店经济逻辑。

## 技术栈
- 前端框架：Vite 5 + React 18 + TypeScript
- 样式方案：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建产物：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中务必配置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 始终通过相对路径 `./assets/...` 加载脚本与样式（绝不使用绝对路径 `/assets/...`）。
  - 将托管于 https://media.vibefather.ai/assets/0b98d6ca-751d-4e97-be1f-fb78b3143e76/ 的全部 4 张实拍质感摄影图板下载至 `public/images/`，并通过相对路径 `./images/...` 引用。
  - 在 src/main.tsx 中本地引入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）与 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/index.css 中编写专用 `@media print` 打印样式，打印时隐藏交互 HUD、弹窗与备注面板，并以精准 16:9 横版比例配合 `break-after: page` 逐页输出全部 10 页幻灯片。

## 变量
- [BRAND] — 抹茶茶室品牌名称（默认值：「空茶茶室」）。虚构的建筑风抹茶茶室品牌
- [BRAND_SLUG] — 小写域名标识（默认值：「soracha」）。用于投资人联系邮箱
- [HARVEST_NOTE] — 产地与研磨副标题（默认值：「21 天遮荫初摘 · 花岗岩石磨现碾」）。首屏工艺标语
- [ROUND_BADGE] — 融资备忘录眉标（默认值：「A 轮融资 · $12M 建筑美学茶饮空间」）。机密路演文稿徽标
- [HERO_METRIC] — 核心单店营收与回本指标（默认值：「单店年营收 $2.2M · 13 个月门店回本」）。封面财务实证
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/architectural-matcha-tea-house-deck（默认：是；删除本行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。若你替换了变量值，请按相同的长度、语气与结构重写每一处标题、段落、标签与配图说明；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），并按区块建立键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/architectural-matcha-tea-house-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
