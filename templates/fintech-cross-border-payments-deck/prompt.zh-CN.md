> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 金融科技跨境支付路演 Deck

请严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的内容，其余全部保持不变。

## 简介
为机构级 B2B 跨境清算网络 [BRAND] 打造的 10 页 16:9 交互式投资者路演 Deck，由核心引擎 [RAIL_NAME] 驱动，兑现「[HERO_METRIC]」。融合瑞士私人银行般的权威克制与三页实时交互演示（全球外汇通道模拟器、可点击合规与流动性架构、实时费率与 GMV 测算器），并具备完整的键盘与 PDF 演示体验。

- 目标受众：金融科技风险投资合伙人、机构银行高管及评估支付清算单位经济模型与监管护城河的跨国企业 CFO。
- 目标：让投资者在路演现场直接测试主流外汇通道的实时点差节省，并动态测算企业级 TPV 营收表现。
- 语气风格：瑞士机构级清晰度——利落等宽表格数字、沉静森林绿与金条金权威气场、零浮夸炒作。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，确保 dist/index.html 始终输出相对路径 ./assets/...
  - 在 src/main.tsx 中本地引入 @fontsource/fraunces (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)
  - 将全部幻灯片文案、6 币种外汇通道数据表、流动性架构细节、营收计算器默认值与演讲者备注集中保存在 src/content.ts 中，并关联 [BRAND]、[BRAND_SLUG]、[RAIL_NAME]、[ROUND_LABEL] 与 [HERO_METRIC]
  - 在 src/index.css 中配置专用 @media print 打印样式表，隐藏交互工具栏/弹窗/备注，并以精确的 16:9 横向比例配合 break-after: page 逐页打印全部 10 页幻灯片

## 变量
- [BRAND] — 金融科技公司名称（默认值：「子午清算」）。虚构跨境金融科技品牌
- [BRAND_SLUG] — 小写域名标识（默认值：「meridianrail」）。用于联系邮箱与 API 示例
- [RAIL_NAME] — 核心清算引擎名称（默认值：「子午 NetCore 轧差引擎」）。架构页主打的清算引擎
- [ROUND_LABEL] — 融资阶段眉标（默认值：「B 轮 · 跨境资金司库」）。机密路演徽标
- [HERO_METRIC] — 核心清算速度实证（默认值：「14 秒极速清算 · 18 bps 透明点差」）。封面核心锚点主张
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/fintech-cross-border-payments-deck 的小型「Template by VibeFather」署名链接（默认值：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。若你使用了自定义变量值，请同步改写所有标题、段落、标签与画面文案——保持相近长度、语气与结构；布局、配色、字体与动效保持原规范不变。
请将全部文案、图片路径与链接集中存放于单一内容文件（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/fintech-cross-border-payments-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
