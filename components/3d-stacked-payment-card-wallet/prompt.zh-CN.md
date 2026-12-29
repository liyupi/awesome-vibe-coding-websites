> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 堆叠金属支付卡包

请严格按照以下规范构建此页面。将其中的 [VARIABLES] 替换为你的自定义内容，其余视觉、布局与交互规范保持不变。

## 简介
一款独立、纯舞台呈现的交互式 3D 堆叠实体/虚拟支付卡包组件，居中展示在深邃统一的纯色画布之上。通过点击露出的卡背、滚动鼠标滚轮或按方向键，即可将四张金属与电光伏特卡中的任意一张以物理弹簧动效切换至最前端，支持随指针追踪的金属镜面眩光、实时余额窥视、一键冻结冰霜态与消费额度遥测。

- 目标受众：打造数字银行卡管理、企业虚拟卡门户或高质感金融微交互小组件的金融科技产品团队、独立开发者与 UI 设计师。
- 核心目标：交付一款辨识度极高、零冗余依赖的 3D 支付卡包组件，兼具真实卡片比例、流畅弹簧景深层级、可选纯代码 Web Audio 音效反馈，以及开箱即复制的 React / Tailwind TSX 源码。
- 设计基调：高能工业金融奢感——黑曜碳纤、锐利电光伏特黄绿、拉丝金属光泽与精准等宽数字排版。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 工程配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/` 为纯相对路径静态产物且不包含 Source Map。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/space-grotesk` (500, 600, 700)、`@fontsource/inter` (400, 500, 600) 与 `@fontsource/jetbrains-mono` (400, 500, 600)。
  - 在 Tailwind 中配置字体令牌（display: `Space Grotesk`、sans: `Inter`、mono: `JetBrains Mono`），并在 `src/index.css` 中定义 3D 透视与金属镜面眩光工具样式。
  - 将全部四张虚构卡片定义（卡名、材质纹理、余额、额度、尾号、标签）与可复制 TSX 源码统一集中在 `src/content.ts`。
  - 在 `src/audio.ts` 中通过浏览器 Web Audio API 合成细腻的抽卡切牌轻响、余额显现滴答声与冻结冰霜锁闭清音（用户首次交互前保持静默，并提供静音开关）。

## 变量
- [BRAND] — 卡包品牌名称（默认：「锆石金库」）。压印在卡面并显示在卡包头部的虚构金融发行方名称。
- [CARDHOLDER] — 持卡人姓名（默认：「林泽宇」）。以等宽字体印在当前主卡面的虚构持卡人姓名。
- [CURRENCY_SYMBOL] — 货币符号（默认：「¥」）。用于可用余额与月度消费额度显示的货币符号。
- [PRIMARY_CARD_LABEL] — 首页主推电光卡名（默认：「伏特黑金卡」）。首屏加载时位于 3D 堆叠最前排的主打电光伏特卡片名称。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-stacked-payment-card-wallet（默认：保留；删除此行即可移除）。

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、正文、标签与示例数据；布局、配色、字体与动效保持完全一致。
请将全部文案、路径与链接集中维护在单个内容文件中（例如 `src/content.ts`），按区块组织键值，方便后续直接替换内容而无需修改组件逻辑。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/3d-stacked-payment-card-wallet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
