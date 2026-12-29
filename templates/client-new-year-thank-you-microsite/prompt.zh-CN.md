> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 工作室客户新年致谢微站

请严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的内容值，其余布局、配色、字体与交互细节保持不变。

## 简介
为位于 [STUDIO_CITY] 的 [BRAND] 构建一座温润棉纸编辑风格的 B2B 客户新年致谢微站，默认致敬合作伙伴 [DEFAULT_CLIENT]，同时支持通过 URL 哈希参数（`#client=Partner+Name`）与页内客户切换定制栏即时完成个性化换名。微站配备分栏活版印刷首屏与深松绿烫铜纪念卡、以原创编辑风 SVG 架构与性能遥测图版及真实交付指标呈现的可筛选 Q1–Q4 共建里程碑画廊、附带原创手写体 SVG 签名与细线印章的工作室团队真挚寄语卡片，以及专属的 [SPRINT_OFFER] 礼券——内置交互式领取弹窗、纯离线可扫二维码、Canvas 本地 2x 视网膜高清 PNG 导出、`@media print` A4 致谢信打印排版、带静音开关的轻柔 Web Audio 触感音效、`localStorage` 本地持久化，以及便于设计/开发代理机构五分钟完成全站换标的单文件 `src/content.ts` 架构。全站任何位置严禁硬编码公历年份或具体日期。

- 目标受众：B2B 客户高管、产品负责人，以及向重要合作伙伴发送个性化新年答谢微站与优先冲刺礼券的设计与工程工作室创始人。
- 核心目标：以富有人情味与纸本触感的编辑级数字纪念品深化长期客户信任，共同回顾 Q1–Q4 合作成果，并将新年善意自然转化为 Q1–Q2 优先策略冲刺预约。
- 语气风格：温润活版印刷编辑格调、克制沉稳的工作室手作质感、真挚自然的人文谢意与摒弃套话的精准表达。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、qrcode (MIT)、@types/qrcode (MIT)、@fontsource/newsreader (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保在任意子路径静态托管下正常运行且不产出 Source Map。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/newsreader`（400、500、600、400-italic）、`@fontsource/inter`（400、500、600）与 `@fontsource/ibm-plex-mono`（400、500）。
  - 将全部可编辑的工作室档案、预设客户档案（3 家虚构 B2B 客户及其专属指标与寄语）、Q1–Q4 里程碑、团队寄语、优先冲刺礼券赛道及页脚信息集中在注释清晰的单文件 `src/content.ts` 模块中，便于代理机构五分钟换标上线。
  - 在 `src/lib/clientHash.ts` 中实现 URL 哈希个性化（`#client=Encoded+Name`），页面加载时自动读取，切换客户或输入自定义名称时同步更新哈希，并提供一键「复制专属客户链接」功能。
  - 在 `src/lib/sound.ts` 中纯代码通过 Web Audio API 合成细腻触感音效（切换客户时的轻柔棉纸轻触声、领取礼券时的微弱笔尖/温润马林巴泛音），零外部音频文件；仅在用户交互后解锁并绑定顶栏常驻静音/开启切换开关。
  - 使用 `qrcode` npm 包纯离线生成真可扫二维码，并在 `src/lib/voucherExport.ts` 中通过离屏 HTML5 Canvas 实现 1600x1000 视网膜级 2x 活版印刷 PNG 礼券导出（绘制前等待 `document.fonts.ready`）；同时在 `src/index.css` 中编写专属 `@media print` A4 珍藏致谢信与礼券打印样式表。

## 变量
- [BRAND] — 设计或工程工作室名称（默认值：「北星造物工作室」）。展示于罗盘字标、信笺报头、礼券签发印章与页脚。
- [DEFAULT_CLIENT] — 默认致谢客户公司名称（默认值：「子午线实验室」）。当未携带 `#client=` 哈希参数访问时默认问候的合作伙伴。
- [STUDIO_CITY] — 工作室所在城市（默认值：「波特兰」）。展示于无公历年份的信笺城市题记与页脚。
- [SPRINT_OFFER] — 客户专属新年礼券标题（默认值：「尊享 2 天优先策略与造物冲刺礼遇」）。印制于活版印刷优先礼券与领取弹窗主标题。
- [STUDIO_EMAIL] — 工作室客户联络邮箱（默认值：`hello@northstarcraft.example`）。虚构 `.example` 联系邮箱，展示于礼券核销说明与页脚。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/client-new-year-thank-you-microsite（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。若你的变量取值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与配图描述；布局、配色、字体与动效保持不变。
请将全部文案、资源路径与链接集中在单个内容文件（如 `src/content.ts`）中并按区块组织，以便日后在不改动组件代码的前提下快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/client-new-year-thank-you-microsite?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
