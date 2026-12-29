> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 现场演唱会选座与电子票小程序

严格按照以下规范构建本网站。请将方括号内的 [VARIABLES] 替换为你自己的内容，其余设计、布局、动效与工程要求保持不变。

## 简介
面向 [BRAND] 打造的移动端优先现场演唱会与剧院选座、舞台视线模拟、限时锁座结账及动态全息电子票夹小程序，主打由 [ARTIST_NAME] 在 [VENUE_NAME] 呈现的 [SHOW_TITLE] 演出。在手机端以满屏贴边原生应用形态运行，在桌面端则置于克制精致的暗色展台框架内，并配有一键场景控制台。

- 目标受众：在手机端挑选场馆座位的现场音乐观众，以及设计或开发高质感票务小程序的产品设计师与前端开发者。
- 核心目标：让访客在纯本地浏览器环境下（零外部请求）完成分区票档浏览、缩放选座、查看对应看台的舞台视线预览、在实时倒计时内锁座结账、展示动态旋转全息二维码入场票，并随时转赠电子票给好友。
- 视觉与文案语气：精密演出科技感、沉浸夜场氛围、锐利高对比；标签短促易扫读，数字采用等宽对齐（tabular-nums），杜绝堆砌与空话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态文件可在任意子路径下正常运行。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 将全部文案、场馆信息、票档价格、座位图配置、预置电子票与虚构转赠联系人集中维护在 `src/content.ts` 中，替换变量即可让所有界面一致更新。
  - 在 `src/lib/storage.ts` 中封装基于 `localStorage` 的本地持久化适配层，保存已选座位、当前锁座倒计时、已签发电子票、转赠状态及声效静音开关。
  - 在 `src/lib/sound.ts` 中基于 Web Audio API 纯代码合成细腻的机械按键声、锁座轻弹声与出票提示音；仅在用户首次交互后启用，默认静音并提供无障碍静音/开启切换。
  - 在 `src/index.css` 中定义自定义 CSS 动画与 `@media (prefers-reduced-motion: reduce)` 降级规则，确保全息流光、聚光灯扫描与抽屉动画在减弱动态效果模式下平滑回退为干脆的静态状态。

## 变量
- [BRAND] — 票务小程序品牌名（默认：「回声馆 Live」）。虚构现场场馆或票务小程序名称
- [SHOW_TITLE] — 主打演出名称（默认：「夏至脉冲：霓虹交响夜」）。现场演出或巡演站次标题
- [ARTIST_NAME] — 领衔艺人或乐团（默认：「林溯与玻璃管弦乐团」）。虚构演出艺人或乐团名称
- [VENUE_NAME] — 场馆与街区（默认：「子午穹顶体育馆 · 港湾区」）。虚构场馆与所在街区
- [CURRENCY] — 票价币种代码（默认：「CNY」）。三位币种代码，如 USD、EUR、GBP 或 CNY
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/live-concert-seat-ticket-mini-app（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认变量值撰写。如果你替换了变量值，请同步改写所有标题、段落、标签与配图说明，保持相近的长度、语气与结构；布局、色彩、字体与动效规范保持不变。
将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续只改内容不改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/live-concert-seat-ticket-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
