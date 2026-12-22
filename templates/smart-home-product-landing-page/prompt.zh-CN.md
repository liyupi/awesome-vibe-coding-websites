> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 智能家居产品落地页

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余设计、结构与交互细节全部保持不变。

## 简介
为 [BRAND]（[PRODUCT]）打造的单页暖白色调产品落地页。英雄区以一栋大型可交互剖面 SVG 住宅为视觉锚点：点击任意房间（客厅、厨房、卧室、车库）即可用全站唯一的青绿色强调色高亮该区域，并在下方信息卡中呈现该房间内的设备与一条核心自动化规则。向下依次为：四项产品事实数据条、搭配简化住宅迷你地图的六款设备阵容（悬停或聚焦卡片时地图对应位置脉动高亮）、两台纯 CSS 手机样机（应用仪表盘，以及逐台设备依次运行的「[SIGNATURE_SCENE]」自动化场景）、附带示例定价与温和入门建议的三款套装、常见问题手风琴，以及预订套装的邮箱登记色带。全站每一处视觉元素均由代码绘制——剖面房屋、设备图标、手机样机、品牌标识与网站图标，全程不使用任何照片。

- 目标受众：正在选购人生第一套智能家居的[AUDIENCE]，以及发布智能硬件或传感器新品、需要用“直接演示”替代空洞文案的硬件创始人与独立创客。
- 核心目标：让访客在两次点击之内切身感受整套系统的运作方式——在剖面住宅中点选房间、在手机样机里观看「[SIGNATURE_SCENE]」场景依次执行——随后自然过渡到套装选择与预订邮箱登记区。
- 语气风格：温暖、从容且言之有物。短句为主，动词平实，给出具体数字（流明、电池续航月数、示例售价）。略带轻快感但绝不刻意卖萌；拒绝浮夸热词，不堆叠感叹号。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `motion/react` 导入）(MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/nunito (OFL-1.1)、@fontsource-variable/figtree (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目。单页结构：根目录放 `index.html`，入口为 `src/main.tsx`。`package.json` 脚本：`dev` 为 `'vite'`，`build` 为 `'tsc -b && vite build'`，`preview` 为 `'vite preview'`。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。本模板不打包任何位图文件，因此 `dist/` 仅含 JS、CSS、woff2 字体与 favicon，总大小控制在 3 MB 以内。
  - 通过 PostCSS 使用 Tailwind 3.4（`tailwindcss` + `postcss` + `autoprefixer`），`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中以 kebab-case 键扩展颜色（`cream`、`shell`、`panel`、`sand`、`line`、`line-strong`、`ink`、`muted`、`faint`、`teal`、`teal-deep`、`teal-tint`），扩展字体族：`display: ['Nunito Variable', 'system-ui', 'sans-serif']`、`sans: ['Figtree Variable', 'system-ui', 'sans-serif']`、`mono: ['IBM Plex Mono', 'ui-monospace', 'monospace']`，圆角：`{ card: '24px', inner: '16px', chip: '10px', house: '28px' }`，最大宽度：`{ container: '1160px' }`，阴影：`{ soft: '0 24px 60px -30px rgba(44,38,32,0.28)', lift: '0 16px 36px -20px rgba(44,38,32,0.22)' }`。
  - `src/fonts.ts` 导入 `@fontsource-variable/nunito`（字重 600, 700, 800）、`@fontsource-variable/figtree`（字重 400, 500, 600, 700）和 `@fontsource/ibm-plex-mono`（字重 400, 500, 600，对应 `400.css` / `500.css` / `600.css`）；`src/main.tsx` 导入 `src/fonts.ts` 与 `src/index.css`。`src/index.css` 包含 Tailwind 指令、body 背景 `#FAF6EF` 与文字色 `#2C2620`，以及将 CSS 动画与过渡缩短为 `0.01ms` 的 `@media (prefers-reduced-motion: reduce)` 块。
  - 目录结构：`src/content.ts`（全部文案、房间数据、设备数据、套装、FAQ，强类型定义，组件内不写死文案）、`src/lib/brand.ts`（`brandSlug`、`emailDomain`、`companyName`）、`src/components/houseGeometry.ts`（剖面房屋与迷你地图的 SVG 坐标）、`src/components/`（`Header.tsx`、`MobileMenu.tsx`、`Hero.tsx`、`CutawayHouse.tsx`、`RoomInfo.tsx`、`FactsStrip.tsx`、`DeviceLineup.tsx`、`MiniMap.tsx`、`AppPreview.tsx`、`PhoneDashboard.tsx`、`PhoneScene.tsx`、`Bundles.tsx`、`Faq.tsx`、`CtaBand.tsx`、`Footer.tsx`、`Button.tsx`、`Reveal.tsx`），由 `src/App.tsx` 按页面顺序组合。
  - `src/components/CutawayHouse.tsx` 依据英雄区定义的几何坐标与 `content.ts` 中的 `ROOMS` 数组渲染房屋，绝不硬编码任何文案。选中房间状态由 `Hero` 管理（默认 `'living'`）；选中房间（支持点击、`Enter` 或 `Space`）同步更新房间高亮、设备标点与 `RoomInfo`。
  - `Reveal.tsx` 使用 Motion `whileInView` 淡入上浮（`opacity 0 -> 1`、`y 20 -> 0`、时长 `0.6`、`ease: [0.22, 1, 0.36, 1]`、`viewport: { once: true, amount: 0.2 }`），开启减弱动态效果时直接静态渲染子元素。整个应用外层包裹 `<MotionConfig reducedMotion="user">`。
  - `index.html`：设置 `<meta name="theme-color" content="#FAF6EF">`、`<link rel="icon" href="./favicon.svg" type="image/svg+xml">`、`<title>[BRAND] — 温柔打理日常的家</title>`。`public/favicon.svg` 为品牌标识（青绿圆角方块内嵌白色剖面房屋图标）。
  - 在项目根目录编写 `ASSETS.md`：声明全站所有视觉元素（剖面房屋、迷你地图、设备图标、手机样机、品牌标识、favicon）均为本项目纯代码绘制，并列出各 Fontsource 包（OFL-1.1，https://fontsource.org）与 `lucide-react`（Lucide contributors，ISC，https://lucide.dev）。不含任何图片文件。

## 变量
- [BRAND] — 品牌名称（默认值：「暖径智居」）。虚构产品品牌名，用于文字标识、页面标题、英雄区副标题、App 界面、FAQ、CTA 与邮箱域名。切勿使用任何真实智能家居品牌、生态平台或语音助手名。
- [PRODUCT] — 产品定位（默认值：「一套由六款小巧安静的设备组成的入门级智能家居系统」）。补全「[BRAND] 是……」，贯穿英雄区副标题、设备阵容导语、App 说明与 FAQ。任何小型硬件套件均可适配：传感器、无摄像头安防、智能照明等。
- [AUDIENCE] — 目标受众（默认值：「首次置业者与年轻家庭」）。群体名词短语，用于英雄区副标题、套装说明与页脚，FAQ 回答也据此适配。
- [SIGNATURE_SCENE] — 核心自动化场景名称（默认值：「离家模式」）。显示于第二台手机样机、英雄区幽灵按钮与 App 介绍文案中的简短场景名（如「安心守夜」「外出节能」），贴合新品牌即可。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/smart-home-product-landing-page（默认值：yes；删除此行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写每一处标题、段落、标签与配图说明；布局、配色、字体与动效保持原样。
请将全部文案、图片路径与链接集中存放在单个内容文件（如 `src/content.ts`）中并按区块索引，方便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/smart-home-product-landing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
