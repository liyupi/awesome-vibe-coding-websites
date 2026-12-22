> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 滑雪场网站

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为您自己的值；其余部分保持不变。

## 简介
为虚构滑雪场 [BRAND]（位于 [LOCATION]）构建一个面向 [AUDIENCE] 的四页静态网站。首屏使用标语 [TAGLINE]。网站包含清晰标注为示例数据的山地雪况报告、带有难度筛选和可选雪道详情的原创交互式 SVG 雪道图、具备纯浏览器端估算功能的缆车票与雪具租赁定价、课程查找器与预约意向表单，以及带有住宿费用估算的住宿页面。四个页面分别为 index.html、tickets.html、lessons.html 和 lodging.html。所有站内链接必须使用真实文件名。所有雪况、房态、价格与请求均为本地示例数据；不存在任何实时数据、扣款、预订或网络发送行为。

- 目标受众：访客受众为 [AUDIENCE]——在桌面端或移动端对比雪道地形、天气、课程方案、雪具以及山地出行总预算的人群。该模板本身也适用于需要具体行程规划体验而非单纯宣传册的雪场运营方与度假酒店营销团队。
- 核心目标：让访客在十秒内了解雪山概况、找到合适雪道、估算缆车票与雪具费用、选择合适课程并预览住宿花费，全程不出现无效控件或虚构的实时服务宣称。
- 语气风格：清晰、干练且温和从容，宛如一位经验丰富的雪山向导。提供精确的地形数据、时间、包含项与价格。避免奢华套话、夸张的粉雪宣传、虚假紧迫感以及感叹号。全站文案使用自然地道的简体中文。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (motion.dev，从 'motion/react' 导入) (MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/bricolage-grotesque (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目。保留四个根目录 HTML 入口文件：index.html、tickets.html、lessons.html 和 lodging.html。每个文件均加载 `/src/main.tsx`，并将 `body` 的 `data-page` 分别设为 `home`、`tickets`、`lessons` 或 `lodging`；`main.tsx` 根据该属性直接挂载对应页面组件，无需引入前端路由库。
  - `vite.config.ts` 配置：`base: './'`、`plugins: [react()]`、`build.outDir: 'dist'`、`build.sourcemap: false`、`assetsInlineLimit: 0`，并在 `rollupOptions.input` 中配置全部四个根目录 HTML 文件的绝对解析路径。不要将 `src/` 复制到 `dist/` 中。
  - 通过 PostCSS 集成 Tailwind 3.4，`content` 需覆盖全部根目录 HTML 文件及 `src/**/*.{ts,tsx}`。将设计规范中的每种颜色以 kebab-case 形式添加到主题色中，配置 `fontFamily`：`display` 为 `['Bricolage Grotesque Variable','system-ui','sans-serif']`，`sans` 为 `['Inter Variable','system-ui','sans-serif']`，`mono` 为 `['IBM Plex Mono','monospace']`，并设置 1360px 容器宽度。
  - 在 `src/fonts.ts` 中导入 `'@fontsource-variable/bricolage-grotesque'`、`'@fontsource-variable/inter'`、`'@fontsource/ibm-plex-mono/400.css'` 和 `'@fontsource/ibm-plex-mono/500.css'`。在 `main.tsx` 中导入字体文件与 `src/index.css`。
  - 将所有可见文本、价格、时间、雪道记录、缆车记录、雪况、常见问题、图片路径和变量默认值统一存放在带类型定义的 `src/content.ts` 中。将 [BRAND] 转为小写并把连续非字母数字字符替换为连字符以生成 `brandSlug`（若为中文品牌名则提供对应的拉丁拼音/英文 slug）；虚构邮箱由 `hello@` 拼接去掉连字符的 `brandSlug` 再加 `.example` 构成。组件内部不得硬编码默认品牌文案。
  - 页面文件采用 `src/pages/Home.tsx`、`Tickets.tsx`、`Lessons.tsx` 和 `Lodging.tsx`。共享组件包括 `Header`、`Footer`、`Reveal`、`SectionHeading`、`Accordion` 和 `PhotoFrame`。功能组件包括 `ConditionsBar`、`TrailMap`、`TicketEstimator`、`RentalPicker`、`LessonFinder`、`LessonRequest` 和 `StayEstimator`。所有费用计算逻辑放在纯函数中，最终金额按整数美元四舍五入。
  - 构建前，将「素材」章节中列出的六张精确图片 URL 下载到 `public/images/` 并使用指定文件名。在 `content.ts` 中以 `./images/<file>` 路径引用，确保四个根目录页面在 Vite `base: './'` 下均能正确解析。构建过程本身不得发起远程资源抓取。
  - 按「素材」章节要求创建 `public/favicon.svg`。每个 HTML 文件设置 `lang='zh-CN'`、本地 favicon 链接以及简洁标题：首页为 `'[BRAND] — [TAGLINE]'`，其余三页分别为 `'[BRAND] — 缆车票与雪具租赁'`、`'[BRAND] — 单双板滑雪课程'` 和 `'[BRAND] — 山脚住宿'`。
  - 在项目根目录编写 `ASSETS.md`，按「素材」章节要求完整列出每张图片、字体及图标包的来源、作者与许可证。
  - 生产构建产物 `dist/` 必须包含全部四个 HTML 文件、带哈希值的本地 JS/CSS、woff2 字体文件、`favicon.svg` 及六张本地图片，不含 source map，总大小控制在 20 MB 以内。

## 变量
- [BRAND] — 雪场名称（默认：「赤杨峰滑雪场」）。用于文字标识、页面标题、页脚、示例邮箱和 `localStorage` 键名前缀的虚构雪场名称。切勿使用真实雪场名称或 VibeFather。
- [LOCATION] — 雪场位置（默认：「科罗拉多州杜松谷」）。包含虚构小镇或山谷名与真实州/省名的地名，用于首屏、住宿地址、交通指引及页脚。
- [TAGLINE] — 首屏标语（默认：「在山谷之上，滑出你的雪线。」）。用于首页 H1 的简短雪场主题句，替换变量时应同步改写。
- [AUDIENCE] — 主要访客（默认：「双板与单板滑雪者及山地亲子家庭」）。用于引导文案的平实受众描述；课程与雪道推荐应与该受众相契合。
- [TICKET_PRICE] — 成人单日票价（默认：「129」）。仅填数字，单位美元（USD）。驱动所有票种与多日票价格计算：青少年为成人的 0.80 倍、儿童为 0.55 倍、长者为 0.75 倍；两日票与三日票分别为对应单日票价的 1.85 倍与 2.55 倍；每项最终人均票价四舍五入为整数美元。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/ski-resort-website 的小号「Template by VibeFather」链接（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于上述默认值撰写。如果您的变量值不同，请按相同的字数篇幅、语气和结构改写每一处标题、段落、标签与图片；布局、配色、字体排版与动效保持不变。
请将所有文案、图片路径和链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ski-resort-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
