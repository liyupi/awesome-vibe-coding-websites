> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 多档位 SaaS 订阅结账抽屉

请严格按照以下规范构建此页面。将其中的 [VARIABLES] 替换为你的自定义内容，其余视觉、布局与交互规范保持不变。

## 简介
一款独立、纯舞台呈现的高转化 SaaS 订阅结账组件，居中展示在清透莹白的金融级纯色画布之上。组件内置平滑的月付/年付切换与立省徽章数值形变、多档位套餐切换、优惠码即时核验、银行卡/快捷支付/数字钱包三标签页切换，以及融合 Web Audio 提示音与彩纸礼花动效的支付成功回执态。

- 目标受众：需要上线高信任感升级抽屉、定价结账弹窗或订阅收费流程的 SaaS 创始人、前端工程师与产品设计师。
- 核心目标：打造一枚手感细腻、可直接投入生产的高级结账 UI 组件，兼顾清透金融美学与愉悦微交互，并在角落抽屉中提供干净可复制的 React / Tailwind TSX 代码。
- 设计基调：清透金融科技质感——干净通透、可信赖、高对比且富有物理触感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态部署路径纯净且不产出 Source Map。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/plus-jakarta-sans` (600, 700, 800)、`@fontsource/inter` (400, 500, 600) 与 `@fontsource/jetbrains-mono` (400, 500)。
  - 在 Tailwind 中定义字体令牌（display: `Plus Jakarta Sans`、sans: `Inter`、mono: `JetBrains Mono`），并在 `src/index.css` 中编写高光扫过、数字滚动与对勾描边 keyframes。
  - 将所有套餐配置、计费档位、可用优惠码、默认虚拟卡信息与可复制 TSX 代码集中管理在 `src/content.ts`。
  - 在 `src/audio.ts` 中通过纯 Web Audio API 合成轻柔胶囊点击声、优惠码校验轻弹音及支付完成和弦铃声（仅在用户交互后启动，并配静音开关）。

## 变量
- [BRAND] — SaaS 产品名称（默认：「赤杨云栈」）。显示在结账卡片头部与支付成功回执中的虚构 SaaS 产品名称。
- [PLAN_NAME] — 主推套餐档位（默认：「成长工作室版」）。首屏加载即默认选中的订阅档位名称。
- [PROMO_CODE] — 默认生效优惠码（默认：「FOUNDER25」）。默认已核验生效的 75 折优惠码；用户也可测试 `LAUNCH15` 或手动移除。
- [CURRENCY_SYMBOL] — 货币符号（默认：「¥」）。统一前置在全部套餐价格与应付总额前的单个货币符号。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/multi-tier-saas-checkout-drawer（默认：保留；删除此行即可移除）。

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、正文、标签与示例数据；布局、配色、字体与动效保持完全一致。
请将全部文案、路径与链接集中维护在单个内容文件中（例如 `src/content.ts`），按区块组织键值，方便后续直接替换内容而无需修改组件逻辑。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/multi-tier-saas-checkout-drawer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
