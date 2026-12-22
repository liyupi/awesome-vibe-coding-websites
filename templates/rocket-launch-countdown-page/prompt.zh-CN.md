> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 火箭发射倒计时页面

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [BRAND] 构建一个单页夜间火箭发射倒计时页面。首屏呈现纯代码搭建的火箭、发射塔与照亮的发射台，配备指向 [LAUNCH_AT] 的实时倒计时和拖拽环绕视角。同一条共享飞行时钟可在该 3D 模型上回放点火起飞、爬升、级间分离、整流罩展开与入轨全过程，并同步驱动遥测数据条与任务时间轴。观礼预约表单在页面内即时确认，并将邮箱保存在 `localStorage` 中。

- 目标受众：关注 [BRAND] 在 [RANGE] 发射 [VEHICLE] 执行 [MISSION] 任务的观众，以及希望通过修改变量复用该页面举办其他首飞活动的团队。
- 核心目标：让访客观看倒计时、环绕检视箭体、回放上升段飞行，并在本页本地保存观礼提醒邮箱。全程不向任何服务器发送数据。
- 语气风格：沉着、具体，宛如一座小型靶场控制台。使用短句、真实感人物姓名与确切参数；拒绝口号、浮夸宣传和直播间套话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react@18.3.1 + react-dom@18.3.1 (MIT), three@0.169.0 (MIT), @react-three/fiber@8.17.14 (v8 版本，适配 React 18) (MIT), @react-three/drei@9.121.3 (仅使用 OrbitControls) (MIT), lucide-react (ISC), tailwindcss@3.4 + postcss + autoprefixer (MIT), vite@5 + @vitejs/plugin-react (MIT), typescript (Apache-2.0), @fontsource/big-shoulders-display (OFL-1.1), @fontsource/outfit (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目。仅保留单个页面：项目根目录的 `index.html`，入口为 `src/main.tsx`。文档标题为 `[MISSION] — [BRAND]`（默认：「灯芯线四号 — 羽港航天」）。使用相对路径 `./favicon.svg` 引入网站图标。仅保留 `charset` 和 `viewport` meta 标签，不添加 `description`、Open Graph、Twitter 或 JSON-LD 标签。
  - 精确安装 `react@18.3.1`、`react-dom@18.3.1`、`three@0.169.0`、`@react-three/fiber@8.17.14` 和 `@react-three/drei@9.121.3`。保持脚手架中的 Vite 5、TypeScript 与 Tailwind CSS 3.4。不要将 React 升级至 19、Tailwind 升级至 4、fiber 升级至 9 或 drei 升级至 10。不要安装 GSAP、Motion、Lenis、zustand、postprocessing 或任何 UI 组件库。
  - `vite.config.ts`：`base: './'`、`plugins: [react()]`、`build: { outDir: 'dist', sourcemap: false, chunkSizeWarningLimit: 1600 }`。不要将 `src/` 复制到 `dist/`。`package.json` 脚本：`dev` 为 `vite`，`build` 为 `tsc -b && vite build`，`preview` 为 `vite preview`；若脚手架的 `tsconfig` 未配置项目引用，则改为 `tsc --noEmit && vite build`，但用户执行的命令仍为 `npm run build`。
  - 通过 PostCSS 配置 Tailwind 3.4，`content` 设为 `['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中扩展颜色：`sky #07080C`、`ink #E7E4DC`、`muted #9A9488`、`panel #12141A`、`line #2A2E36`、`sodium #E7A04A`、`cyan #7EE0E6`、`copper #C4895A`；扩展字体族：`display: ['Big Shoulders Display', 'Arial Narrow', 'sans-serif']`、`sans: ['Outfit', 'system-ui', 'sans-serif']`、`mono: ['IBM Plex Mono', 'ui-monospace', 'monospace']`。
  - `src/index.css`：声明 Tailwind 图层、`color-scheme: dark`、`body` 边距 0、背景 `#07080C`、文字 `#E7E4DC`、字体 Outfit、`-webkit-font-smoothing: antialiased`。`html` 设为 `scroll-behavior: smooth`。在 `prefers-reduced-motion` 媒体查询中将 `scroll-behavior` 设为 `auto`，并禁用状态圆点脉冲与拖拽提示淡出。输入框自动填充使用 `1000px` 内阴影 `#12141A`，防止输入框闪白。`focus-visible` 外框为 `2px solid #7EE0E6`，偏移 `2px`。文字选中态背景 `#7EE0E6`、前景 `#07080C`。
  - `src/fonts.ts` 导入 `@fontsource/big-shoulders-display/500.css`、`700.css`、`800.css`；`@fontsource/outfit/400.css`、`500.css`、`600.css`；`@fontsource/ibm-plex-mono/400.css`、`500.css`。在 `src/main.tsx` 首行导入 `fonts.ts`。切勿添加 `fonts.googleapis.com` 或 `fonts.gstatic.com` 链接。
  - 目录结构：`src/content.ts`（存放全部文案、阶段、参数、团队成员与问答）、`src/flight.ts`（以时间 `t` 为自变量的纯函数，计算姿态、机位与遥测）、`src/hooks/useReducedMotion.ts`、`src/hooks/useCountdown.ts`、`src/scene/LaunchCanvas.tsx`、`src/scene/Vehicle.tsx`、`src/scene/Pad.tsx`、`src/scene/Stars.tsx`、`src/components/Header.tsx`、`Countdown.tsx`、`Telemetry.tsx`、`FlightControls.tsx`、`Timeline.tsx`、`Facts.tsx`、`Team.tsx`、`WatchParty.tsx`、`Questions.tsx`、`Footer.tsx` 以及 `src/App.tsx`。飞行时钟 `t` 与 `playing` 状态统一存放在 `App.tsx` 的 React state 中并向下传递，切勿在 3D 画布内部另建第二套时钟。
  - `public/favicon.svg` 为 32×32 `viewBox`：一个 `rx=6`、填充 `#07080C` 的圆角矩形，居中放置一枚 `cx=16 cy=16 r=4`、填充 `#7EE0E6` 的圆点。不画字母、火箭剪影或徽章。
  - 在项目根目录编写 `ASSETS.md`，列出三个 Fontsource 字体包（OFL-1.1，附包元数据中的作者署名）与 `lucide-react` (ISC)，并声明火箭、发射台、塔架、尾焰、星空与 favicon 均为原创代码绘制，本站不附带任何第三方图片或 3D 模型文件。

## 变量
- [BRAND] — 发射公司名称（默认值：「羽港航天」）。虚构商业航天公司，用于页眉文字标识、页脚、观礼预约存储键与页面标题。切勿使用真实火箭公司或航天机构名称。
- [VEHICLE] — 运载火箭名称（默认值：「磁石号」）。虚构火箭名称，用于副标题、参数与状态播报。3D 几何模型不随此名称变化。
- [MISSION] — 发射任务名称（默认值：「灯芯线四号」）。虚构飞行任务名称，作为页面 H1 与文档标题。保持简短（两三个词加编号）。
- [RANGE] — 发射靶场名称（默认值：「鲣鸟沙嘴」）。虚构沿海发射场名称，用于眉标、地址与副标题。切勿使用真实发射场名称。
- [PAYLOAD] — 载荷名称（默认值：「港镜」）。虚构科学仪器专有名词，用于副标题、参数与两条状态播报；更换时按语义自然调整句子。
- [LAUNCH_AT] — 发射窗口开启时刻（默认值：「2027-08-21T04:12:00Z」）。ISO-8601 UTC 时间戳，保持原样格式。若访客在窗口开启之后访问，页面直接以回放模式引导，切勿篡改日期。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/rocket-launch-countdown-page 的小号「Template by VibeFather」署名链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请据此重写每一条标题、段落、标签与图片说明——保持同等篇幅、语气与结构。布局、色彩、字体与动效保持不变。
请将所有文案、图片路径和链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/rocket-launch-countdown-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
