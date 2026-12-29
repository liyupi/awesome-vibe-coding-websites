> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# Webhook 负载实时测试组件

严格按照以下规范构建此网站。将 [VARIABLES] 替换为你自己的值；其余设计、布局与交互规范保持不变。

## 简介
一个呈现于零装饰纯色工作室画布上的独立博物馆级交互式 Webhook 负载实时测试 UI 组件。开发者可切换事件类型、查看并轮换浏览器实时计算的 HMAC-SHA256 签名请求头、触发附带动态延迟脉冲折线图的模拟实时投递，并检视按颜色区分的 200 OK、429 限流与 503 重试响应。

- 受众：后端工程师、API 产品设计师、开发者体验团队，以及希望在技术文档或控制台中嵌入交互式 Webhook 沙盒的 SaaS 创始人。
- 目标：交付一个开箱即具备高辨识度、可直接复用的极简网格（Stark Grid）React 组件——首屏即呈现实时加密签名校验与触感化投递遥测，同时将可选画布控制与可复制 TSX 源码收纳入角落迷你悬浮胶囊。
- 语气：建筑感、外科手术般精准的高对比开发者仪表风格——利落单色细线网格搭配鲜明翡翠绿 200 遥测与高亮琥珀黄 429 限流信号。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态部署在任意子路径下均可正常加载且不输出 Source Map。
  - 在 `src/main.tsx` 中自托管引入 `@fontsource/space-grotesk/500.css`、`600.css`、`700.css`，`@fontsource/inter/400.css`、`500.css`、`600.css`，以及 `@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`——严禁任何外部 CDN 链接。
  - 将全部默认变量、虚构 Webhook 事件预设、响应模板与可复制 TSX 源码片段集中存放在 `src/content.ts` 中，确保修改变量即可联动更新整个组件。
  - 通过 `window.crypto.subtle.importKey` 与 `sign` 在浏览器内实现确定性 HMAC-SHA256 签名计算（若非安全上下文不可用 subtle crypto，则提供纯 JS 回退实现），确保无需任何网络请求即可瞬时渲染真实摘要。
  - 仅在用户首次交互后通过 Web Audio API 纯代码合成克制的机械微动点击音、派发滴答音、翡翠绿 200 确认和弦及低沉琥珀 429 提示音，并受角落悬浮胶囊内的静音开关控制。
  - 在根画布容器上通过 CSS 自定义属性定义默认深色工作室模式与可选浅色工作室模式，同时编写 `prefers-reduced-motion` 覆盖规则，将动效降级为利落的即时状态切换。

## 变量
- [BRAND] — 平台名称（默认："织网中继"）。展示于组件徽标与请求头前缀的虚构开发者平台或事件网关品牌名。
- [BRAND_SLUG] — 请求头与 CLI 标识（默认："relaygrid"）。用于 `X-[BRAND_SLUG]-Signature` 请求头、cURL 示例及导出 TSX 符号名的全小写标识符。
- [ENDPOINT_HOST] — 目标回调域名（默认："hooks.northstar-api.example"）。预填于 POST Webhook 目标 URL 栏的虚构回调主机名。
- [SIGNING_PREFIX] — 签名密钥前缀（默认："rg_whsec_"）。用于可轮换 Webhook 签名密钥令牌的展示前缀。
- [PRIMARY_EVENT] — 默认事件类型（默认："invoice.settled"）。首次加载时默认选中的核心 Webhook 事件；更换领域时请同步改写其余 3 个事件预设。
- [CREDIT] — 在抽屉页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/webhook-payload-live-tester-widget（默认：yes；删除本行即可移除）

以下「页面与区块」中的文案按默认值撰写。若你的变量值不同，请按相同字数、语气与结构重写全部标题、段落、标签与示例数据；布局、配色、字体与动效保持不变。
将所有文案、路径与链接集中保存在单个内容文件（如 `src/content.ts`）中并按区块索引，方便后续直接替换内容而无需修改组件逻辑。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/webhook-payload-live-tester-widget?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
