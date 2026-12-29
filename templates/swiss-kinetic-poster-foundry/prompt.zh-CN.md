> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 瑞士动态海报排印工坊

严格按照以下规范构建该网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
为坐落于 [HALL_ADDRESS] 的虚构苏黎世当代文化展厅与动态字体海报平台 [BRAND] 打造的瑞士动态海报展演站。全站基于冷冽画廊纯白（`#FAFAFA`）、炭黑墨色（`#0A0A0A`）、克莱因钴蓝（`#1D4ED8`）与电光朱红橙（`#FF4F00`），首屏呈现巨幅动态模数海报网格，其粗犷字体条带随指针速度与滚动节律流畅错位与拉伸；主体承接核心交互式实时海报网格编排台（可自由编辑展览海报文案、4 套瑞士高饱和配色、4 种模数网格比例、3 种海报画幅、实时速度响应度 / 条带拉伸幅度 / 谐波节拍滑杆、`localStorage` 持久化以及离线高清 PNG 海报导出），并配以可筛选的瑞士表格化展厅排期表（一键载入编排台）、三段式瑞士动态海报设计语法与一键复制高饱和色票条，以及顶栏可选的清脆画廊机械节拍器 Web Audio 音效开关。

- 目标受众：当代文化展厅、平面设计艺术节、独立字体工坊、编排艺术总监，以及在网页端打造张力十足瑞士动态排印的前端工程师。
- 目标：交付博物馆级瑞士动态海报设计风格标本，让严谨冷峻的数学网格纪律与随指针和滚动呼吸的动态字体能量融为一体——100% 原创纯代码实现。
- 语气：先锋、锐利、建筑感十足且具当代文化格调——立足苏黎世国际主义平面设计清晰秩序、动态空间韵律与克制画廊精准度，严禁出现任何公历年份。

## 技术栈
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 配置 `vite.config.ts`：`base: './'`、`build: { sourcemap: false }`，并同时启用 `@tailwindcss/vite` 与 `@vitejs/plugin-react`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/space-grotesk`（500, 600, 700）、`@fontsource/inter`（400, 500, 600, 700, 800, 900）与 `@fontsource/ibm-plex-mono`（400, 500, 600），确保全部字体本地打包至 `dist/`，零外部字体 CDN 请求。
  - 在 `src/index.css` 中严格贯彻 0px 瑞士国际主义网格几何：锐利 1px `#0A0A0A` 与 `#D4D4D8` 结构网格边线、粗犷动态字体条带变换工具类（交替设置左/中/右 `transform-origin` 实现清晰无模糊的 `scaleX` 光学拉伸）、展厅排期与速度遥测统一启用 `tabular-nums`，以及定制黑白/钴蓝/朱红硬朗滑杆控件。
  - 在 `src/components/HeroKineticPoster.tsx` 中打造首屏巨幅 6 条带模数瑞士动态海报墙。追踪实时指针速度（经 `requestAnimationFrame` 指数阻尼平滑的 `dx/dt`）与窗口滚动节律，在严格 `overflow-hidden` 的瑞士模数格轨内驱动相邻字体条带双向水平错移并动态拉伸字块 `scaleX` 与字距。实时显示 IBM Plex Mono 动态遥测（`VEL px/s · SCROLL PHASE · GRID 12×6`）与 3 枚瞬时配色切换键（`钴蓝 / 朱红`、`克莱因单色`、`炭黑反相`），在 `prefers-reduced-motion` 下优雅定格为经典静态瑞士海报版式。
  - 在 `src/components/PosterGridComposer.tsx` 中将交互式实时模数动态海报预览与离线高 DPI HTML5 Canvas 2D 导出器（「导出海报 PNG」）融为一体。访客可实时编辑 3 行海报主标条带与展厅副标签，切换 4 套瑞士配色（`克莱因钴蓝 #1D4ED8`、`电光朱红 #FF4F00`、`钴蓝 + 朱红双色`、`炭黑纯墨 #0A0A0A`）、4 种模数网格切分（`60/40 非对称`、`12 列瑞士均分`、`对角阶梯`、`压缩巨构`）、3 种海报画幅（`A1 竖版 5:7`、`画廊方幅 1:1`、`展览宽幅 16:10`），调节速度响应度、条带拉伸幅度与谐波节拍（配动态脉冲播放/暂停开关），并一键离线导出带瑞士四角裁切十字线与网格标号的 2x 高清 PNG 海报，状态持久化至 `localStorage`。
  - 在 `src/lib/metronomeAudio.ts` 中使用 Web Audio API 合成干脆极短的瑞士机械排字/画廊节拍轻响（高 Q 值木鱼/金属瞬态），在切换配色、载入展览与导出海报时触发——严格仅在用户手势后初始化并由顶栏显眼的「动态音效：关 / 开」开关控制。
  - 将展厅排期项目（6 档循环展览，含展厅编号、学科标签、策展短评与定制海报预设，严禁出现任何公历年份或日期）、瑞士动态设计语法随笔与色板 token 集中存放在 `src/content.ts`。

## 变量
- [BRAND] — 虚构苏黎世文化展厅或动态海报工坊名称（默认值：「栅格工坊展演厅」）。虚构的文化展厅、平面设计美术馆或动态海报工坊名称。
- [TAGLINE] — 首屏策展宣言（默认值：「模数动态排印、指针速度响应展览海报与当代空间平面系统，策展于苏黎世。」）。精炼的单句瑞士策展陈述。
- [HALL_ADDRESS] — 虚构展厅街道与城市地址（默认值：「利马特河畔 88 号 · 西展馆 · 苏黎世」）。虚构的苏黎世或欧洲文化场馆地址。
- [PRIMARY_CTA] — 顶栏与首屏主按钮文案（默认值：「打开海报编排台」）。平滑滚动至交互式实时海报网格编排台。
- [CONTACT_EMAIL] — 虚构展厅策展部邮箱（默认值：「curatorial@rasterwerk-hall.example」）。使用虚构的 `.example` 域名。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/swiss-kinetic-poster-foundry（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。如果你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将所有文案、资源路径与链接集中在单个内容文件（如 `src/content.ts`）中并按区块组织，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/swiss-kinetic-poster-foundry?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
