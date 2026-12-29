> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 精选二手中古好物交易小程序

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
打造 [BRAND]——立足 [CURATOR_HUB]、由 [LEAD_CURATOR] 领衔鉴定的移动优先精选二手穿搭、胶片相机与设计师器物交易小程序，提供 [PAYOUT_RATE] 寄售分成与 [AUTH_BADGE] 真伪核验保障。在 <=640px 移动端视口下以 100% 贴边满屏原生小程序呈现、无任何外框；在桌面端（>640px）则以极简建筑感移动视口展示壳层搭配同步编辑总览侧栏呈现。所有收藏拍品、实时议价与卖家还价记录、真伪核验笔记与寄售收益草稿均持久化至 localStorage，零后端请求。

- 目标受众：寻觅经过鉴定的胶片相机、典藏外套与工作室器物的审美型二手买手，以及独立寄售买手店与循环零售创业者。
- 核心目标：让买家在手机上几秒内即可按成色等级筛选典藏上新、通过底部抽屉发起真实议价、核查六项真伪鉴定明细，并即时测算卖家寄售净收益。
- 语气风格：温暖典藏纸质、克制编辑质感、触感印刷图录格调，透明可靠且具收藏氛围。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/playfair-display (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保相对静态资源路径正确解析且不生成 source maps。
  - 在 `src/main.tsx` 中引入 `@fontsource/playfair-display`（500、600、700、400 italic）、`@fontsource/dm-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600），并在 `tailwind.config.ts` 中分别映射为 serif、sans 与 mono。
  - 在 `src/content.ts` 中集中维护全部品牌变量（[BRAND]、[CURATOR_HUB]、[LEAD_CURATOR]、[PAYOUT_RATE]、[AUTH_BADGE]）、横跨服饰/胶片相机/器物的 6 件预填精选中古拍品及定制 SVG 插画标识、成色分级（近全新 A+、轻度使用 A、复古包浆 B+）、每件拍品的 3 个放大镜热区与 6 项真伪鉴定清单，以及卖家寄售收益测算档位。
  - 将收藏拍品 ID、进行中与已成交议价（含即时卖家还价模拟）、展开的鉴定清单状态及提交的卖家寄售单草稿按 [BRAND] 为键持久化至 localStorage。
  - 通过哈希路由（`#/drops`、`#/inspect`、`#/sell`、`#/saved`）同步 4 个核心视图，无哈希打开时默认平滑进入 `#/drops`。

## 变量
- [BRAND] — 精选二手交易小程序品牌名（默认：「循物集市」）。展示于顶栏、真伪鉴定印章与寄售收据上的虚构中古二手交易品牌。
- [CURATOR_HUB] — 编辑工作室街区与上新标签（默认：「赤杨巷 · 精选上新」）。显示于品牌字标下方的简短虚构买手工作室位置标签。
- [LEAD_CURATOR] — 首席鉴定与成色评级师姓名（默认：「林栖木 · 首席评级师」）。签署在真伪鉴定印章上的虚构专家姓名。
- [PAYOUT_RATE] — 卖家寄售核心分成比例（默认：「80% 卖家实得」）。展示于卖家收益测算器与寄售回执单上的主打分成比例。
- [AUTH_BADGE] — 真伪核验保障标签（默认：「6 项真伪核验」）。显示在拍品鉴定页顶栏与议价抽屉中的信任徽章。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/secondhand-resale-thrift-mini-app（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/secondhand-resale-thrift-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
