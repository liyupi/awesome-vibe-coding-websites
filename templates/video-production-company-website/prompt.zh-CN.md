> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 视频制作公司网站

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余所有规范均保持不变。

## 简介
为位于 [LOCATION]、专攻 [SPECIALTY] 的虚构视频制作公司 [BRAND] 构建一个原创五页静态网站。核心亮点是由多张生成电影剧照交叉淡入淡出构成的全视口作品集锦（Showreel），并配套可筛选的六件作品案例库、按查询参数驱动的项目详情页、工作室介绍页与纯客户端项目需求简报页。默认品牌设定为「星格影业」（Aster & Frame），一家导演主导的商业片与品牌纪录片制作工作室；当变量调整时，须完整改写每个项目、客户、服务、参考价与细节。

- 受众：本网站面向 [AUDIENCE]。核心访客希望评估影像质感、了解匹配的服务范围与大致预算、细读完整项目脉络，并在无需注册账号的情况下整理出一份清晰的合作需求。
- 目标：一进入首页即呈现电影级质感，以六件风格迥异的作品印证创作跨度，用具体务实的语言讲清制作范围与流程，并顺畅引导意向访客浏览作品库或填写项目简报。所有交互均须在无服务器的静态文件环境中完整运行。
- 语气：笃定、有质感、精炼、导演视角主导。使用具体的制片语言与务实细节，避免广告公司套话、奖项堆砌、浮夸数据或宏大空话。所有品牌、客户、人物、项目、地址、价格与评价均为虚构。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource-variable/manrope (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置说明：
  - 配置 Vite 的 `base` 为 `'./'`，在 `build.rollupOptions.input` 中注册 `index.html`、`work.html`、`project.html`、`studio.html` 与 `brief.html` 五个入口；将 `sourcemap` 设为 `false`，并确保所有源码文件位于 `public/` 之外。
  - 为每个 HTML 的 `<body>` 添加 `data-page` 属性，由 `src/main.tsx` 按属性值挂载对应的 React 页面组件。共享页头、页脚、作品集锦弹窗、按钮与入场动效组件，不引入前端路由库。
  - 将所有可编辑文案与示例数据集中存放在 `src/content.ts`：变量、导航、客户文字标识、项目条目、筛选标签、服务项、参考报价、主创名单、地址、流程步骤、常见问题与表单选项。变量变更时须重写整套内容模型，切勿在活动影像案例中残留商业广告片示例。
  - 每条项目记录包含 `id`、`title`、`client`、`category`、`image`、`alt`、`summary`、`challenge`、`approach`、`deliverables`、`credits`、`duration`、`shootDetails` 与 `accentPosition`。仅在 `project.html` 中使用 `URLSearchParams`，若缺失 `id` 或无法匹配则回退至第一条项目。
  - 在 `src/index.css` 中从上述 Fontsource 包导入 Instrument Serif、Manrope Variable 与 IBM Plex Mono。配置 Tailwind 4 主题令牌以定义指定色彩、字体、间距与关键帧；禁止从远程主机加载任何字体样式表。
  - 使用 `MotionConfig` 包裹应用并设置 `reducedMotion='user'`。仅用本地 React 状态管理首屏作品集锦、集锦弹窗、作品筛选、移动端导航、FAQ 折叠与需求简报表单；无需持久化或网络请求。
  - 将六张生成图片下载至 `public/images` 并以相对路径 `'./images/<file>'` 引用。在项目根目录创建 `ASSETS.md`，记录每张图片的来源 URL、目标路径、生成署名、字体包与图标许可证。
  - 仅对常见交互控件使用 Lucide 图标，如 `Play`、`Pause`、`ArrowUpRight`、`X`、`Menu`、`Check`、`Copy` 与 `ChevronDown`。工作室与客户标识均采用纯文字排版，不使用 Logo 图片资源。
  - 确保生产构建仅向 `dist/` 输出可直接部署的静态文件，使用相对资源路径、体积小于 20 MB，且在 1440×900 与 390×844 下零控制台报错。

## 变量
- [BRAND] — 工作室名称（默认：「星格影业」）。虚构视频制作公司名，以纯文字排版形式呈现。
- [TAGLINE] — 首屏标语（默认：「让故事动起来。」）。简短原创语句，适合拆分为两行大号展示标题。
- [LOCATION] — 工作室所在地（默认：「俄勒冈州波特兰」）。展示于首屏、工作室详情与页脚的城市及地区。
- [SPECIALTY] — 核心制作专长（默认：「商业广告与品牌纪录片」）。工作室的主营方向；据此调整项目案例与服务内容。
- [AUDIENCE] — 核心客户群体（默认：「市场负责人、品牌创始人与创意团队」）。文案与项目案例所面向的目标访客。
- [CONTACT_EMAIL] — 联系邮箱（默认：`hello@asterandframe.example`）。仅用于页面可见联系文本与显式 `mailto` 链接；表单本身不会发起网络发送。
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/video-production-company-website（默认：保留；删除此行即可移除）

「页面与区块」中的文案按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相近长度、语气与结构；布局、色彩、字体与动效保持如下规范不变。
请将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/video-production-company-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
