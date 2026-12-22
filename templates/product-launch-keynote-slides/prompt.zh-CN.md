> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 产品发布主题演讲幻灯片

请严格按照以下说明构建此网站。仅将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
一套以静态网站形式运行的 14 页电影感产品发布主题演讲幻灯片。[BRAND] 在浏览器标签页中正式发布全新 [PRODUCT_CATEGORY]「[PRODUCT]」。纯黑舞台、每页只讲一个核心观点、超大号排版、单一聚光灯下的产品主体。最直观的工艺亮点在于共享元素形变过渡（shared-element morphing）：同一张产品图、产品名称、数据卡片与价格在翻页之间平滑滑行、缩放并重新落位，而非生硬切页。叙事节奏依次为：开场悬念、正式亮相、三个功能节拍、核心数据、价格与发货日期，最后以一个词收尾。默认产品为虚构的便携式家用储能电池——一根带有单一发光水平接缝的独立珊瑚红立柱。

- 目标受众：准备发布实体产品的创始人、产品营销人员与小型团队，希望通过链接在浏览器中全屏演示发布会，而不是导出传统幻灯片工具的文件。
- 目标：在十分钟内牢牢抓住全场注意力——铺垫悬念、揭晓产品、让三个核心主张深入人心、稳稳落地价格与发货日期，并以一个词收束。同时，每一页幻灯片都必须能通过深链接独立访问和展示。
- 语气风格：自信、从容、克制。采用简短的陈述句，一次只表达一个想法，用具体数字取代形容词。不使用感叹号，不使用浮夸的营销最高级。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react、react-dom 18 (MIT)、vite 5、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、tailwindcss 3.4、postcss、autoprefixer (MIT)、motion（motion.dev，从 motion/react 导入）(MIT)、lucide-react (ISC)、@fontsource-variable/bricolage-grotesque (OFL-1.1)、@fontsource-variable/inter-tight (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 目录输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 Vite 的 react-ts 模板初始化项目；package.json 脚本为：dev = vite，build = tsc -b && vite build，preview = vite preview。
  - vite.config.ts：base 设为 './'，build.sourcemap 设为 false，build.outDir 设为 'dist'。
  - tailwind.config.ts：content 设为 ['./index.html', './src/**/*.{ts,tsx}']；扩展颜色 black #000000、coral #FF4B2B、ultraviolet #5B2EFF、white #FFFFFF、ash #A6A6B3、graphite #14141C、hairline #2A2A36，以及 fontFamily：display 'Bricolage Grotesque Variable'、sans 'Inter Tight Variable'、mono 'JetBrains Mono Variable'。
  - 在 src/main.tsx 中一次性导入这三个 Fontsource 字体包。
  - src/styles/globals.css：html、body 与 #root 高度均为 100%，背景色 #000000，文字色 #FFFFFF，overflow hidden，overscroll-behavior none，user-select none。在其中定义缩放基准单位：:root { --u: 1cqw; --min: 11px }，以及 @media (max-aspect-ratio: 1/1) { :root { --u: 2.1cqw } }。总览缩略图卡片中将 --min 设为 0px。
  - 幻灯片内的所有字号、间距与偏移均通过辅助函数 u(n) 以 --u 的倍数表示，返回 'calc(var(--u) * n)'。任何小于 1.7u 的文字使用 max(var(--min), u(n))。未注册的 CSS 自定义属性在使用处解析，因此同一套幻灯片组件在主舞台与小型总览缩略图中都能准确缩放。
  - 采用舞台尺寸自适应而非整屏缩放：舞台元素通过 CSS 获取真实尺寸——横屏宽为 min(100vw, 100dvh * 16 / 9) 且 aspect-ratio 为 16 / 9；竖屏（max-aspect-ratio: 1/1）宽为 min(100vw, 100dvh * 9 / 16) 且 aspect-ratio 为 9 / 16；设置 container-type: size、overflow hidden、position relative，并通过 flex 在视口中居中。绝不可使用 CSS transform: scale() 适配舞台，否则会导致共享元素盒模型测量出错。
  - src/content/deck.ts 集中存放所有文案、变量值与图片路径；src/content/poses.ts 存放横竖屏双方向的演员姿态表（actor pose table）。组件仅从这两个文件读取数据。幻灯片总数及每页的逐步构建次数（builds）以包含 14 项 { id, builds } 的数组形式定义在 deck.ts 中。
  - 目录结构：src/slides/Slide01.tsx 至 Slide14.tsx（仅负责文案层）、src/components（Stage、ActorLayer、ProductActor、TextActor、CountUp、Build、Hud、ProgressBar、ClickZones、Overview）、src/lib（useDeck.ts 负责页码、构建步进、hash 与输入控制；usePose.ts 通过 matchMedia 读取屏幕方向）。
  - 每个幻灯片组件与 ActorLayer 均接收 { slide, build, isStatic }：当 isStatic 为 true 时，直接渲染最终状态，显示全部构建内容，不使用 layoutId 且不播放动画。该模式用于总览缩略图以及系统开启减弱动态效果时。
  - 使用 Motion 的 useReducedMotion 读取 prefers-reduced-motion。当为 true 时：演员渲染时不带 layoutId，切页改为 300ms 朴素透明度淡入淡出，CountUp 直接显示最终数值，逐步构建仅以透明度显现，且取消产品图的缓慢漂移。
  - CountUp 使用 Motion 的 animate() 从前一个数值（进场时为 0）补间至目标值，保留源字符串中的前缀、后缀、千位分隔符与小数位（如 '$1,490'、'2.4'），并在 Inter Tight 上启用 font-variant-numeric: tabular-nums 防止数字跳动。
  - 挂载时使用 new Image() 预加载全部六张图片，确保形变切换绝不闪烁空白帧。
  - 添加 public/favicon.svg：纯黑圆角方块，中央一道水平珊瑚红线条。页面标题为「[BRAND] [PRODUCT] 发布会主题演讲」。
  - 在项目根目录创建 ASSETS.md，列出每张图片、字体及图标集的路径或包名、来源 URL、作者与许可证。

## 变量
- [BRAND] — 公司名称（默认值：「诺凡」）
- [PRODUCT] — 产品名称，简短一词，适合超大号排版（默认值：「炽芯」）。请控制在 10 个字符以内。
- [PRODUCT_CATEGORY] — 产品品类描述（默认值：「家用储能电池」）
- [PRICE] — 首发价格（默认值：「$1,490」）。包含货币符号与数字，会在价格页执行数字递增动画。
- [SHIP_DATE] — 发货或开售日期（默认值：「3 月 18 日」）
- [CLOSING_WORD] — 最后一页的收尾词，含句号（默认值：「满电。」）。请控制在 10 个字符以内。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/product-launch-keynote-slides 的小号「Template by VibeFather」署名链接（默认值：yes；删除此行可移除）

以下「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签和图片描述，保持相同的篇幅、语气和结构。布局、配色、字体和动效保持不变。
请将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续直接替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/product-launch-keynote-slides?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
