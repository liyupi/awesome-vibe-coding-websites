> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# AI 智能客服收件箱代理 SaaS

严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的值；其余设计、布局与交互保持不变。

## 简介
为总部位于 [CITY] 的自主式智能客服收件箱与知识库即时解答代理 [BRAND] 打造的温润人文风格高转化 SaaS 落地页。首屏内置交互式多工单收件箱模拟器，访客可点击 3 个真实感客户问题，直观观看 AI 代理查询订单数据、引用可核验的帮助中心条款、生成富有同理心的回复草稿并在触发退款护栏时自动交接人工，随后配套实时月度客服降本计算器与护栏分流路由沙盒。

- 目标受众：希望在不牺牲品牌温度与退款安全的前提下实现秒级高同理心 AI 工单解决的客户体验负责人、客服运营主管及成长型电商/SaaS 创始人。
- 核心目标：在数秒内用真实交互证明知识库溯源精度、温润人工语感与明确财务回报，促使访客亲自点击测试工单、测算自家团队月度节省成本并预约试用沙盒。
- 视觉与文案语气：温润、清晰、务实且令人安心——如同一个以同理心与可核验软件精度为核心的沉静编辑型工作台。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出纯静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态子路径部署时路径无误且不生成 source maps。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/fraunces` (500, 600, 700)、`@fontsource/plus-jakarta-sans` (400, 500, 600, 700) 与 `@fontsource/ibm-plex-mono` (400, 500, 600)。
  - 将全部品牌文案、模拟客户工单、工具查询载荷、政策条款、语气版本、路由规则、定价方案、客户证言与 FAQ 集中存放在 `src/content.ts`，方便单文件定制。
  - 纯 React 与内联 SVG 渲染实时工单执行轨迹、ROI 成本对比柱状图与交互式路由分流流水线图，零外部 API 或图片。

## 变量
- [BRAND] — 智能客服产品名（默认：「暖驿智服」）。虚构的自主式 AI 客服收件箱与工单解决代理品牌。
- [HERO_HEADLINE] — 首屏人文展示主标题（默认：「数秒内精准化解客诉，依然保有真人温度」）。呈现于实时收件箱模拟器上方或侧边的温润展示标题。
- [CITY] — 公司总部城市（默认：「苏州 · 园区」）。显示在温润编辑风页脚中的城市地点。
- [PRIMARY_CTA] — 主行动按钮文案（默认：「免费试用智能收件箱」）。顶部导航、首屏与定价卡片中的核心转化按钮。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/ai-customer-support-inbox-agent-saas（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。当你的变量值不同时，请同步改写所有标题、段落、标签与配图描述——保持同等篇幅、语气与结构。布局、配色、字体与动效严格维持规范。
将全部文案、素材路径与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续只改内容而不必触碰组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ai-customer-support-inbox-agent-saas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
