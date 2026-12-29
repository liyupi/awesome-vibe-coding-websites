> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端多链 DeFi 兑换钱包应用

请严格按照下方规范构建本应用。将 `[VARIABLES]` 替换为你自己的内容，其余布局、配色、字体与交互保持不变。

## 简介
构建 `[BRAND]`，一款面向移动端的交互式非托管多链资产组合与即时闪兑钱包应用，全部采用虚构代币（`[PRIMARY_TOKEN]`、SOLA、AURA、KOVA、HXD、ORBA）与虚构公链网络（`[NETWORK_SUITE]`）。在移动端视口（<= 640px，按 390x844 验证）下，应用全屏无边框铺满视口，呈现原生质感的移动端外壳，保证零横向溢出，配有底部固定 4 标签导航栏与上滑式底部抽屉面板。在桌面端视口（> 640px，按 1440x900 验证）下，呈现精密的暗黑工作室展示舞台：居中偏右为简洁无品牌特征的哑光岩灰交互式移动视口容器（402x812px，严禁出现任何商业手机硬件外观轮廓），左侧搭配交互式场景与行情切换控制台，方便桌面浏览者一键直达资产总览、实时闪兑、收款二维码、生物识别确认转账或隐私金额遮罩等状态。

- 目标用户：金融科技创始人、Web3 产品团队、移动端前端工程师，以及评估自托管闪兑钱包交互体验的用户。
- 核心目标：打造富有触感、高度可信的移动端钱包体验，让资产估值、曲线滑动查价、代币闪兑、收款二维码与长按生物识别确认转账都能即时响应，并在零后端条件下完成本地持久化。
- 视觉与文案气质：锐利克制、高度可信的曜石金融精密感——等宽对齐的清晰数字、精炼微文案，拒绝夸张营销套话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保所有打包资源在任意静态子路径下正常加载且不输出 source map。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）；严禁引用外部字体 CDN。
  - 在 `tailwind.config.js` 中配置 `fontFamily` 变量：`display`（'Space Grotesk', sans-serif）、`sans`（'Inter', sans-serif）与 `mono`（'JetBrains Mono', monospace），并为所有金额与代币数值启用 `tabular-nums` 等宽数字样式。
  - 将全部虚构品牌文案、代币配置、公链列表、模拟行情折线数据、流动性路由节点、联系人地址与初始交易记录集中存放在 `src/content.ts`，以便替换变量后整站内容一键切换。
  - 将模拟兑换报价、按品牌 slug 隔离的 `localStorage` 持久化逻辑、确定性 SVG 二维码矩阵生成与 Web Audio 微音效合成模块封装在 `src/lib/walletEngine.ts` 与 `src/lib/sound.ts` 中。

## 变量
- [BRAND] — 钱包品牌名称（默认值：「曜旋金库」）。显示于桌面演示控制台、顶部标题栏与金库身份卡片的虚构非托管钱包名。
- [PRIMARY_TOKEN] — 核心旗舰代币代码（默认值：「HLX」）。3–4 位大写字母构成的虚构主代币代码，置顶展示于资产列表及默认兑换交易对。
- [VAULT_HANDLE] — 钱包可读域名标识（默认值：「vault.helix」）。显示在账户切换胶囊与收款二维码抽屉中的简短虚构域名。
- [NETWORK_SUITE] — 支持的虚构链网络（默认值：「曜旋主网 · 索拉二层 · 灵光网格 · 科瓦轨道」）。以中点分隔的四条虚构链名，用于多链筛选栏与兑换路由预览。
- [HERO_NOTE] — 桌面端展示副标题（默认值：「非托管多链路由，支持实时闪兑报价预览与触感安全确认。」）。显示于桌面控制台场景按钮上方的一行精炼说明。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/mobile-crypto-defi-swap-wallet-app（默认：开启；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值编写。若你修改了变量，请按同等篇幅、语气与结构重写各处标题、说明、标签与视觉内容；布局、配色、字体与动效规范保持不变。
请将全部文案、素材路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块组织，方便后续更换内容而不改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/mobile-crypto-defi-swap-wallet-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
