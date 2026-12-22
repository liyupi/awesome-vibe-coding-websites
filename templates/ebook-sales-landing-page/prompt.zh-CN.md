> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 电子书销售落地页

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容；保留其余所有设计、布局与交互细节。

## 简介
一个用于销售单本电子书的单页网站：由 [AUTHOR] 撰写的《[TITLE]》，一本关于[TOPIC]的实用实操指南，定价 [PRICE]。首屏展示一个 3D 倾斜的书籍封面样机；下方依次为免费试读章节领取条、完整章节目录、内页试读摘录、附带肖像照的作者简介、读者评价墙、三档定价方案以及简短的常见问题解答。全站仅含一个页面 `index.html`；所有交互均在浏览器本地运行，不向任何外部服务器提交数据。

- 目标受众：在看推荐语之前先扫一眼目录的读者——希望在三分钟内判断这本书能否解决自己实际问题的专业人士与创作者。
- 核心目标：销售电子书并收集试读章节邮箱。访客在十秒内即可看清封面、核心承诺与价格；两分钟内读完三行章节简介并点击购买按钮。
- 语气风格：温暖、质朴而笃定，就像一本精装书的版权页。拒绝浮夸词藻，不用「释放潜能」之类的营销套话，每一屏最多留一句冷幽默。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT), react-dom (MIT), motion (motion.dev，从 `'motion/react'` 导入) (MIT), lucide-react (ISC), tailwindcss (MIT), postcss (MIT), autoprefixer (MIT), vite (MIT), @vitejs/plugin-react (MIT), typescript (Apache-2.0), @fontsource-variable/fraunces (OFL-1.1), @fontsource-variable/public-sans (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化，保留唯一真实的 HTML 页面：`index.html`（入口为 `src/main.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。切勿将 `src/` 复制到 `dist/` 中。
  - 通过 PostCSS 接入 Tailwind 3.4，`content` 设为 `['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中将「设计规范」下的全部颜色以 kebab-case 键名添加到 `theme.extend.colors`（`paper`, `cream`, `card`, `ink`, `softink`, `amber`, `amber-deep`, `amber-mist`, `rule`, `moss`, `covernavy`），并配置 `fontFamily`：`display: ['Fraunces Variable', 'Georgia', 'serif']`，`sans: ['Public Sans Variable', 'system-ui', 'sans-serif']`。将 `borderRadius.DEFAULT` 设为 `8px`，并添加 `maxWidth: { container: '1160px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource-variable/fraunces'` 与 `'@fontsource-variable/public-sans'`；在入口文件中引入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（带完整类型定义的全部文案、章节、评价、定价档位、FAQ 与图片路径），`src/lib/brand.ts`（`authorSlug` 为 [AUTHOR] 转小写并将连续非字母数字字符替换为 `'-'`，中文名可使用拼音或英文标识；`emailDomain` 为去除连字符后的 `authorSlug + '.com'`），`src/lib/storage.ts`（带 `try/catch` 保护的安全 `localStorage` 读写，键名为 `authorSlug + ':sample'`）。
  - 状态管理：`src/store/sample.ts` 是一个极简外部状态库（基于 `useSyncExternalStore`），保存试读表单的 `{ email, sent }` 状态并持久化到 `localStorage`。
  - `src/components/` 中的组件：`Header.tsx`、`Reveal.tsx`（Motion `whileInView` 封装）、`Eyebrow.tsx`、`Footer.tsx`、`StarRow.tsx`（手绘 SVG 星标）；`Hero.tsx`（含 `CoverMock.tsx`）、`SampleStrip.tsx`、`Chapters.tsx`（含 `ChapterRow.tsx`）、`InsidePeek.tsx`、`AuthorBio.tsx`、`Reviews.tsx`（含 `ReviewCard.tsx`）、`Pricing.tsx`（含 `TierCard.tsx`）、`Faq.tsx`（含 `FaqRow.tsx`）。由 `src/pages/Home.tsx` 组合呈现。
  - `CoverMock`：一个设置透视（`perspective: 1200px`）的 `div`，内部包含一个 `preserve-3d` 卡片（宽高比 3:4，桌面端宽约 340px / 移动端宽约 260px）：正面为 `cover-art.webp` 叠加柔和的琥珀色至透明渐变遮罩，并通过 CSS 排版文字（顶部眉标标签「实操指南」、Fraunces 600 书名、底部作者名）；左侧边缘为 14px 厚的书页切口（在纯白底上用 `repeating-linear-gradient` 绘制书页纹理）；右侧边缘为 10px 厚的深海蓝书脊（Cover Navy）。底部投影：随倾斜角度移动的模糊椭圆阴影。鼠标在首屏移动时，封面卡片在 Y 轴 `-9deg` 至 `9deg`、X 轴 `-5deg` 至 `5deg` 之间线性插值旋转（120ms 缓出）。默认静置姿态：`rotateY(-16deg) rotateX(4deg)`，让书页切口清晰可见。在 `prefers-reduced-motion` 下：仅保持静置姿态，关闭指针跟随。
  - 首次构建前，使用 `curl -L -o` 按「素材」中所列准确文件名将所有图片下载至 `public/images/`。构建过程本身绝不发起网络请求。
  - 按「素材」说明创建 `public/favicon.svg`。`index.html` 中设置 `<meta name='theme-color' content='#FBF7EF'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`、`<title>[TITLE] —— [AUTHOR] 著电子书</title>`。
  - 按「素材」说明在项目根目录编写 `ASSETS.md`。
  - `dist/` 包含 `index.html`、带哈希的 JS/CSS、woff2 字体文件、`favicon.svg` 以及四张图片。总体积控制在 8 MB 以内。

## 变量
- [TITLE] — 书名（默认：「静水流深的手艺」）。电子书书名，显示在 H1、封面样机排版、网页标题及所有提及书名的区块中。必须为虚构书名，不得使用真实出版书籍。
- [AUTHOR] — 作者名（默认：「林砚秋」）。虚构作者姓名，用于品牌字标、封面底部署名、作者简介、页脚版权以及邮箱 `hello@` + 去除连字符后的 `authorSlug` + `'.com'`。不得使用真实作者姓名。
- [TOPIC] — 主题短语（默认：「打造经得起时间检验的作品」）。一句具体说明本书教授内容的短语，用于改写眉标、H1 副标题、章节承诺与作者简介引言。保持具体扎实。
- [PRICE] — 电子书价格（默认：「¥68」）。带货币符号的单本定价。进阶版与团队版价格据此推算（进阶版加价约一半、团队版五份享八折），修改价格时请同步调整对应档位文案。
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/ebook-sales-landing-page（默认：yes；删除本行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一条标题、段落、标签与图片说明。布局、色彩、排版与动效保持不变。
请将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

## 设计规范
### 色彩
- 宣纸白 Paper `#FBF7EF` — 全站页面主背景色。
- 米霜色 Cream `#F3EDE0` — 交替区块背景（试读条、读者评价）、标签底色、悬停底色。
- 纯白卡片 Card `#FFFFFF` — 卡片、定价卡片、FAQ 行、表单输入框底色。
- 深墨黑 Ink `#201B14` — 标题与正文墨色、图标颜色。
- 柔墨灰 Soft Ink `#5C544A` — 辅助正文、眉标、图注、章节承诺文案。
- 琥珀橙 Amber `#B7521E` — 主强调色：章节编号、链接、主按钮、高亮定价框边框、星标、焦点轮廓环。
- 深琥珀 Amber Deep `#93411A` — 主按钮悬停与按压态。
- 浅琥珀雾 Amber Mist `#F6E4D7` — 选中标签底色、「最受欢迎」徽章背景。
- 细线灰 Rule `#E7DFCF` — 1px 细分割线、卡片边框、输入框边框。
- 苔藓绿 Moss `#6B7F4F` — 定价权益勾选图标与信任清单勾选图标。
- 封面海蓝 Cover Navy `#223042` — 封面书脊、封面正面眉标标签、米霜背景上的深色引文文字。

### 字体排版
- 展示字体：H1、H2、定价档位名、章节标题、封面书名、斜体引文 —— Fraunces，笔触柔和的暖调墨色衬线体：Fraunces (OFL)，字重 400/600
- 正文与界面字体：正文、按钮、表单、图注、章节元数据；页数与价格使用等宽数字（tabular-nums）：Public Sans (OFL)，字重 400/500/600

### 布局与动效
- 间距：以 8px 为基准单位。容器最大宽度 1160px，居中对齐，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 列栅格，列间距 24px。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号层级：H1 `clamp(40px, 5.6vw, 68px)` Fraunces 600、行高 1.08；H2 `clamp(26px, 3.4vw, 40px)` Fraunces 600；章节标题 Fraunces 600 21px；导语 Public Sans 400 17.5px / 行高 1.65，90% 透明度 Ink，最大宽度 54ch；正文 15.5px / 行高 1.7；眉标 Public Sans 600 12px 全大写、字距 0.16em、Soft Ink；图注 13px Soft Ink。按钮：高 48px，Public Sans 600 14px；主按钮为 Amber 底配 Paper 字，次按钮为 Card 底配 1px Ink 边框。输入框：高 48px，1px Rule 边框，Card 底色，聚焦时显示 Amber 边框 + 2px 偏移外环。全局焦点样式：2px Amber 外轮廓，3px 偏移。
- 圆角：卡片、按钮、输入框、标签与照片均为 8px。封面样机与定价卡片为 10px。
- 动效：缓动曲线：`--ease-out` 为 `cubic-bezier(0.22, 0.61, 0.36, 1)` 用于显隐入场；`--ease-io` 为 `cubic-bezier(0.65, 0, 0.35, 1)` 用于封面倾斜。整体保持书店般的沉静节奏。
- 动效：入场显隐：被 `<Reveal>` 包裹的区块初始状态为 `opacity: 0`、`translateY(14px)`，进入视口 15% 时以 700ms `--ease-out` 柔和落位（Motion `whileInView`，仅触发一次）。同级元素错峰 70ms。
- 动效：首屏：封面样机从 `rotateY(-40deg)`、`opacity: 0` 在 900ms 内旋转落位至静置姿态；H1 文本行上浮 12px；信任清单最后淡入。
- 动效：封面倾斜：鼠标悬停首屏时按「项目配置」描述进行插值旋转；移出后 300ms 平滑回弹至静置姿态。
- 动效：章节目录：各行按序显隐；悬停时琥珀色章节编号上浮 2px，标题下方滑出一条 24px 宽的琥珀色下划线。
- 动效：试读表单：提交后表单以 260ms 交叉淡入淡出切换为确认勾选提示行；底部说明小字保持常驻可见。
- 动效：读者评价：卡片以 60ms 错峰显隐；首次进入视口时五颗星标按 40ms 间隔逐一填满琥珀色。
- 动效：定价方案：高亮推荐档位悬停时上浮 6px；权益勾选图标在首次入视口时以 SVG 描边方式绘出。
- 动效：常见问题：折叠行以 240ms 高度缓动展开；加号图标顺时针旋转 45deg 变为叉号。
- 动效：链接：`.link-draw` 在悬停与 `focus-visible` 时用 260ms 展开一条 1px `currentColor` 下划线。
- 动效：`prefers-reduced-motion: reduce` —— 关闭倾斜、入场旋转、星标与勾选描边动画；内容直接处于静止就绪状态；保留色彩与边框悬停反馈。在 `index.css` 中结合 CSS `@media` 与 Motion 的 `useReducedMotion` 实现。
- 视觉与图像：四张专为本模板创作的同系列暖调编辑风格摄影图：米霜与琥珀色系、柔和自然光、纸张质感。封面底图为抽象层叠纸艺几何图形，不含任何可读文字——书名与作者名通过 CSS 排印在样机上以响应变量。作者肖像为 AI 生成的虚构人物（一位四十多岁在书桌前伏案写作的女性，自然工作状态，不与任何真实人物相似）。所有照片中不得出现 Logo、可读文字或品牌标识；其余照片中不含人物。每张照片均采用 `object-fit: cover` 与 8px 圆角；置于 Paper 背景上的照片加 1px Rule 描边。图标仅使用 `lucide-react`，描边宽度 1.75。网站图标（favicon）与星标行采用手绘 SVG。

## 页面与区块
### 电子书销售页（`index.html`）
1. **内容文件与文案规范** — 以下文案均按默认值编写（[TITLE] = 静水流深的手艺，[AUTHOR] = 林砚秋，[TOPIC] = 打造经得起时间检验的作品，[PRICE] = ¥68）。将每一条文案、章节、评价、定价档位、FAQ 行与图片路径统一放入 `src/content.ts` 并从中渲染。若任意变量发生变更，请同步改写 H1 副标题、全部八章介绍、作者简介、读者评价与档位名称，使其紧扣新书主题且真实可信，同时保持相同的结构与数量（8 章、6 条评价、3 档定价、4 条 FAQ）。章节清单（编号 · 标题 · 一句话承诺 · 页数）：01「慢即是顺」「为什么仓促才是最昂贵的捷径」18；02「两张清单」「分清真正重要的事，和仅仅看起来很忙的事」24；03「微小实证」「持续交付虽小却无可辩驳的成果」26；04「维护小时」「别让你亲手建成的东西反过来吞噬你」22；05「未寄出的信」「把写作当作理清思绪的工具」20；06「温和说不」「不带戏剧冲突地拒绝多余请求」19；07「会思考的房间」「让每一场会议都对得起大家的时间」24；08「漫长中场」「如何连续十年保持高水准」31。读者评价（引语 · 姓名 · 身份）：「每次产品上线周之前，我都会重读第三章。」周明远 · 产品负责人；「光是『维护小时』那一章就已经值回书价。」陈屿 · 独立开发者；「克制、具体，而且难得地毫不拖沓。」苏婉清 · 设计总监；「读起来像一位早走几步的同行写来的长信。」顾承安 · 创业公司创始人；「整个团队都买了套装，配套练习册才是隐藏主角。」许知微 · 研发经理；「零注水，我逐章验过。」陆景深 · 专栏作者。定价档位：「电子书单本」[PRICE] ——「PDF + EPUB 双格式」、「本版次免费修订更新」、「一个下午即可读完」；「电子书 + 练习册」[PRICE] 加进阶套装差价（如 ¥98）—— 包含单本全部内容，另赠「58 页配套实操练习册」、「十二周行动核对清单」，顶部贴「最受欢迎」徽章（Amber 边框，视觉抬高）；「团队套装」五份打包享八折（标注「五份授权，单张发票」）—— 包含单本全部内容，另含「五份电子书授权」、「精简共读导引 PDF」、「统一开具单张发票」。FAQ：「这本书提供哪些格式？」「提供 PDF 与 EPUB 两种格式，均无 DRM 加密，下载后永久归你所有。」；「后续修订能免费获取吗？」「可以——本版次的每一次校订与补充都会免费发送到你的邮箱。」；「如果读了觉得不适合自己怎么办？」「购买后 30 天内直接回信即可全额退款，无需填写任何表单。」；「可以为团队统一采购吗？」「团队套装已包含五份授权与单张发票；如需更多份数，欢迎来信联系。」
   布局：无
   动效：无
2. **顶部导航栏** — 左侧：字标「[AUTHOR]」（Fraunces 600 20px），下方小字「作者 —— 《[TITLE]》」（10px 大写 Soft Ink）。右侧导航（Public Sans 500 14px）：「章节目录」→ `#chapters`、「关于作者」→ `#author`、「读者评价」→ `#reviews`，外加一个紧凑主按钮「获取电子书」→ `#pricing`。720px 以下：仅保留字标与主按钮。
   布局：顶部吸顶（sticky），高 68px，95% 透明度 Paper 背景配背景模糊，底部 1px Rule 细边框。
3. **首屏区** — 左右两栏。左栏（6 列）：眉标「[TOPIC] · 实操指南」；H1「《[TITLE]》。」末字或核心词以 Amber 高亮；导语「一本关于[TOPIC]的务实之作 —— 全书 184 页、八个章节、零空话注水。由 [AUTHOR] 撰写，一个安静的下午即可读完。」；CTA 按钮行：主按钮「获取电子书 —— [PRICE]」→ `#pricing`，次按钮「免费试读第一章」→ `#sample`；信任清单行（Moss 勾选图标）：「PDF + EPUB」、「本版免费更新」、「30 天无理由退款」。右栏（5 列，偏移 1 列）：`CoverMock` 3D 封面样机，下方附注「纸质版已售罄两次；电子版随时可得。」
   布局：Paper 背景，顶部内边距 112px。封面在右栏水平居中，最大高度 520px。
4. **免费试读条** — 区块 `id='sample'`，Cream 背景。左栏（5 列）：眉标「免费试读」；H2「第一章，请你先读。」；正文「《慢即是顺》完整章节直达邮箱。只发这一封，除非你主动索取，绝不打扰。」右栏（6 列，偏移 1 列）：行内表单 —— 邮箱输入框（占位符 `you@work.com`）+ 主按钮「发送第一章」+ 说明小字「演示模式：本演示仅将邮箱保存在你的浏览器本地，不会向任何外部发送数据。」提交后切换为确认行：「已记录 —— 第一章试读状态已保存在浏览器本地（本演示不会向其他任何地方存储信息）。」
   布局：位于 Card 白色卡片内，1px Rule 边框，8px 圆角，40px 内边距，左右两栏；900px 以下转为上下堆叠。
5. **章节目录** — 区块 `id='chapters'`。眉标「完整目录」；H2「八个章节，毫无注水。」八行 `ChapterRow`：大号琥珀色编号（Fraunces 600 28px）、章节标题（Fraunces 600 21px）与下方承诺短句（Public Sans 15px Soft Ink）、右对齐页数（Public Sans 500 14px 等宽数字 Soft Ink）。行间以细分割线隔开。
   布局：Paper 背景；行高基于 48px 基线网格；编号列固定宽 72px；1100px 以上采用 2 列排布（4+4），1100px 以下为单列。
6. **内页试读摘录** — 三张仿摊开书页风格的引文卡片：Card 白底，顶部 3px Amber 色条，Fraunces 斜体 400 22px 引文 ——「仓促是一笔隐形税，你早晚要付，而且通常会付两次。」、「真正要紧的清单，一张索引卡就写得下；另一张不过是穿了西装的愿望单。」、「被妥善维护的事物只会轻声细语，被放任不管的事物终将大声尖叫。」每张卡片附带章节标签（「第 01 章」、「第 02 章」、「第 05 章」）。中间卡片背后衬一张微微倾斜的 `desk-flatlay.webp` 小图（倾斜 10deg，1px Rule 边框）。
   布局：Cream 背景；3 列布局、列间距 24px（800px 以下单列）；中间卡片向上抬升 12px。
7. **作者简介** — 区块 `id='author'`。左栏（4 列）：`author-portrait.webp`（3:4 比例），1px Rule 边框，图注「林砚秋，修订手稿间隙（配图系虚构，咖啡也是）」。右栏（7 列，偏移 1 列）：眉标「关于作者」；H2「由活生生的人写就，经多位同行审校。」；两段正文：「[AUTHOR] 花了十四年时间钻研[TOPIC] —— 起初笨拙，后来渐渐顺手，近几年终于沉淀出一套可复用的方法。她每周撰写专栏《微小实证》，拥有 40,000 名创作者订阅（示例数据）。」与「这本书就像那份专栏更有耐心的兄长：节奏更从容、展开更深入，而且绝不会催你转发给朋友。」；资历清单（Moss 勾选图标）：「十四年一线打磨」、「每周专栏 · 4 万订阅（示例）」、「此前出版两本电子书，均支持退款」。链接标签「阅读专栏」（`href='#'`，`title='演示链接'`）。
   布局：Paper 背景；桌面端左侧肖像栏吸顶跟随（sticky）；900px 以下上下堆叠。
8. **读者评价** — 区块 `id='reviews'`，Cream 背景。眉标「首批读者」；H2「来自真实感十足的读者短评。」六张 `ReviewCard`：`StarRow`（5 颗琥珀色 SVG 星标）、评语（Public Sans 400 16px / 行高 1.6）、姓名（Public Sans 600 14px）与下方身份（13px Soft Ink）。
   布局：3 列布局、间距 24px（1024px 以下 2 列，640px 以下 1 列）；卡片采用 Card 白底、1px Rule 边框及顶部 4px Amber 装饰线。
9. **定价方案** — 区块 `id='pricing'`。眉标「获取电子书」；H2「一本书，三档坦诚定价。」三张 `TierCard` 按清单排布：中间档位带有 1.5px Amber 边框、Amber Mist 底色的「最受欢迎」徽章，且位置抬高 8px。权益列表使用 Moss 勾选图标。每档主按钮分别为「获取电子书」、「获取电子书 + 练习册」、「获取团队套装」—— 均锚点链接至 `#sample`，卡片网格下方附坦诚小字：「演示商店 —— 本页面不会产生任何扣款，点击按钮将引导你前往免费试读区。」
   布局：Paper 背景；3 列布局、间距 24px（860px 以下单列）；中间卡片在视觉上占据主导地位。
10. **常见问题与页脚** — FAQ：四条 `FaqRow`（加号图标旋转为叉号），采用 Card 白色行样式。页脚采用 Cover Navy 深海蓝背景（米白文字 `#F4EFE6`）：左侧为「[AUTHOR]」字标 + `'hello@' + emailDomain`；右侧两行文字「© [AUTHOR]。保留所有权利。」与「由 VibeFather 模板构建」链接至 https://vibefather.ai。
    布局：FAQ 位于 Paper 背景；页脚高 72px，左右两栏布局，顶部配深色细分割线。

## 素材
- image：专为本设计制作的模板照片（可随本模板免费分发）。请用 `curl -L -o` 逐一下载至 `public/images/`：https://media.vibefather.ai/assets/a7138294-e27d-4429-9c87-9dd6b36b58a5/cover-art.webp → `public/images/cover-art.webp`（`CoverMock` 封面底图；alt：「海蓝与琥珀色抽象层叠纸艺封面视觉」）；https://media.vibefather.ai/assets/a7138294-e27d-4429-9c87-9dd6b36b58a5/author-portrait.webp → `public/images/author-portrait.webp`（作者简介肖像；alt：「作者在书桌前写作的肖像照」）；https://media.vibefather.ai/assets/a7138294-e27d-4429-9c87-9dd6b36b58a5/desk-flatlay.webp → `public/images/desk-flatlay.webp`（内页试读衬图；alt：「亚麻布上的手稿书页、铅笔与咖啡」）；https://media.vibefather.ai/assets/a7138294-e27d-4429-9c87-9dd6b36b58a5/reader-scene.webp → `public/images/reader-scene.webp`（桌面端试读区配图；alt：「静置在扶手椅旁小几上的电子书阅读器」）。共计四个文件。
- image：在项目根目录编写 `ASSETS.md`，包含表格列：路径、来源 URL、作者、许可证 —— 每张照片占一行（来源写 `'media.vibefather.ai, made for this template'`，作者 `'VibeFather'`，许可证 `'Distributed with the template'`），外加 `@fontsource-variable/fraunces` 与 `@fontsource-variable/public-sans`（OFL-1.1）以及 `lucide-react`（ISC）的条目。同时注明作者肖像为 AI 生成的虚构人物，不与任何真实人物相似。
- icon：仅使用 `lucide-react`：`ArrowRight`, `Check`, `BookOpen`, `FileDown`, `Mail`, `Plus`, `Users`。描边宽度 1.75，尺寸 16–24px，颜色继承父级。`public/favicon.svg`：`viewBox="0 0 32 32"`，32x32 圆角矩形填充 `#B7521E`，内绘纯白（Card `#FFFFFF`）翻开书本图形（两页矩形配居中书脊）。不设其他 Logo：作者姓名始终以文字排版呈现。
- font：安装 `@fontsource-variable/fraunces` 与 `@fontsource-variable/public-sans`，并按「项目配置」要求在 `src/fonts.ts` 中导入。Vite 会自动将 woff2 字体打包进 `dist/`。
- image：代码绘制元素：封面样机的书脊与书页切口（CSS 渐变）、`StarRow`（五颗内联 SVG 星标）、favicon。除上述四张照片外，不再引入其他位图。

## 禁忌事项
- 严禁后端、表单真实提交、API 请求或支付接入：试读表单仅保存在浏览器本地（`localStorage`）并在小字中明确告知；购买按钮链接至 `#sample` 并附坦诚的演示说明。
- 所有站内链接均指向文件名或锚点（`./index.html`、`#chapters`），绝不指向裸目录路径；全站严格保持单页结构。
- 严禁使用真实书籍、作者、出版社、畅销榜或书商标识（不得出现 NYT/Amazon/Kindle/Apple Books 徽章或 Logo）；书名、作者、评价、订阅数与履历均为虚构示例内容。
- 封面底图本身不得包含可读文字；封面上的书名与作者名通过 CSS 排印，以便随变量动态同步。
- 作者肖像为 AI 生成的虚构人物，不与任何真实人物相似；其余照片中不得出现人物；所有照片中均不得包含可读文字或 Logo。
- 全量自托管：字体通过 Fontsource 引入，图标使用 npm 包或内联 SVG，图片下载至 `public/images/`。严禁使用 CDN `<script>` 或 `<link>` 标签、Google Fonts 或第三方统计脚本。
- 生产构建要求：代码压缩、无 source maps、不得将 `src/` 复制到 `dist/`、仅需单条命令 `npm run build`、输出目录 `dist/` 小于 8 MB。
- 页面任何位置不得出现日期或年份；网站绝不显示当前日期。
- 除页脚署名链接外，站点内部绝不提及 VibeFather；全部文案为原创自然简体中文。
- 严格尊重 `prefers-reduced-motion`：关闭倾斜、入场旋转与描边绘制动画；保留色彩与边框悬停状态。
- 网站须在 1440x900 桌面端与 390x844 移动端零控制台报错正常运行；表单、FAQ 与按钮均支持纯键盘操作并具备清晰的焦点环。
- 保持无浮夸营销的克制语气：杜绝「释放潜能」「颠覆性」等套话；所有文案集中维护在 `src/content.ts`。

---
— Prompt by VibeFather · https://vibefather.ai/t/ebook-sales-landing-page · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
