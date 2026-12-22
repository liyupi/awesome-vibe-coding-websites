> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 学术研究者网站

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余一切保持不变。

## 简介
一位虚构教授及其实验室的个人学术主页：个人简介、研究兴趣、支持筛选与复制 BibTeX 及 PDF 摘要面板的论文列表、研究项目、附带课程详情页的教学栏目、带幻灯片浏览器的学术报告、内置打印样式表的个人履历页、实验室成员、开放岗位与动态新闻。采用纸白 `#FAFAF7`、学院藏青 `#1C2B4A` 与酒红强调色 `#8C1C3E`，搭配典雅的学术衬线体。

- 受众：寻找导师或课程的学生、检索论文或 BibTeX 引用条目的同行学者，以及查阅个人履历的访客。
- 目标：让访客在两次点击内直达目标论文、课程或开放岗位，并顺畅地复制引用或打印履历。
- 语调：克制而准确，如同一篇出色的学术摘要：平实陈述研究问题、方法与发现，绝无浮夸辞藻。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/newsreader (OFL-1.1)、@fontsource-variable/libre-franklin (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 输出静态文件。无后端、无服务端代码、无外部 API。
- 配置：
  - `vite.config.ts`：`base: './'`，`build.sourcemap: false`，不将 `src/` 中的任何内容复制到 `dist/`。
  - `tailwind.config.js`：扩展色彩 paper `#FAFAF7`、navy `#1C2B4A`、navyTint `#EEF1F7`、burgundy `#8C1C3E`、ink `#1F2430`、muted `#5C6472`、rule `#D9D9D2`；字体 `fontFamily` 中 `serif` 设为 `'Newsreader Variable'`、`sans` 设为 `'Libre Franklin Variable'`、`mono` 设为 `'IBM Plex Mono'`。
  - 轻量级 Hash 路由器读取 `location.hash`：`#/`（首页）、`#/publications`、`#/projects`、`#/teaching`、`#/teaching/<slug>`、`#/talks`、`#/talks/<slug>`、`#/people`、`#/cv`；缺少 slug 的详情路由默认展示第一项；路由切换时自动滚回顶部。不引入第三方路由库。
  - `src/lib/bibtex.ts` 根据论文数据生成 BibTeX 条目；`src/components/Figure.tsx` 读取 `content.ts` 中的数据，以内联 SVG 绘制三幅研究项目配图。
  - 履历页配备打印样式表（`src/print.css`），打印时隐藏导航与页脚，设为白底黑字并移除页边距。
  - 所有文案、论文、项目、课程、报告、成员、新闻与履历条目均以类型化对象存放于 `src/content.ts`；组件中绝不硬编码文案。

## 变量
- [BRAND] — 教授姓名与头衔（默认：「苏菲亚·阿纳斯塔西博士」）
- [FIELD] — 研究领域（默认：「计算生态学」）
- [UNIVERSITY] — 所属院校（默认：「哈洛兰大学」）
- [LAB_NAME] — 实验室名称（默认：「阿纳斯塔西实验室」）
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/academic-researcher-website（默认：yes；删除本行即可移除）

以下「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请相应重写每一处标题、段落、标签与图片说明——保持相同篇幅、语调与结构。布局、配色、字体与动效保持原样。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于日后无需修改组件即可替换内容。

## 设计规范
### 配色
- 纸白 `#FAFAF7` — 页面底色
- 学院藏青 `#1C2B4A` — 学院深蓝：标题、链接、侧栏色带、白字主按钮
- 浅蓝底 `#EEF1F7` — 浅蓝面板与悬停行高亮
- 酒红 `#8C1C3E` — 酒红强调色：研究兴趣芯片、激活态筛选器、复制 BibTeX 按钮、图表点缀
- 墨灰 `#1F2430` — 正文文字
- 静灰 `#5C6472` — 次要文字与元信息
- 细线 `#D9D9D2` — 列表项之间的分隔线

### 排版
- 展示体与正文 / 标题、论文题名、长文：Newsreader Variable (OFL)，字重 400/600
- 界面字体 / 导航、按钮、筛选器：Libre Franklin Variable (OFL)，字重 400/500
- 等宽字体 / 作者、发表载体、年份、课程代码、BibTeX：IBM Plex Mono (OFL)，字重 400/500

### 布局与动效
- 间距：内容容器 `max-w-[1080px] px-6`；列表行 `py-4` 搭配 1px rule 分隔线；区块内边距 `py-16`；以 8px 为基础节奏。
- 圆角：利落直角：卡片、照片、按钮与输入框均为 0px 圆角。
- 动效：论文筛选：移出项在 150ms 内淡出，进入项在 200ms 内淡入；结果计数立即更新。
- 动效：复制 BibTeX 后显示 2 秒内联「已复制」提示；摘要面板在 200ms 内下滑展开。
- 动效：幻灯片浏览器：页面间 250ms 交叉淡入淡出；支持 ArrowLeft 与 ArrowRight 方向键切换。
- 动效：首页滚动显现：区块在 350ms 内上浮 12px 淡入，仅触发一次；内容默认可见。
- 动效：`prefers-reduced-motion`：所有状态切换均即时完成。
- 图像：一张教授职业肖像、四张实验室成员肖像以及一张从背后拍摄的实验室工作场景照：均为虚构人物，暖中性背景，柔和窗光。研究项目插图为藏青、酒红与浅蓝配色的内联 SVG。绝不使用任何大学校徽、校印、教学楼照片或 Logo。

## 页面与区块
### 首页（`#/`）
1. **站点页眉** — 左侧：[BRAND]，Newsreader 600 22px 藏青色。中间导航：论文、项目、教学、报告、成员、履历，Libre Franklin 400 14px 静灰色，悬停转为藏青色并带 2px 酒红下划线；当前激活项保留下划线。
   布局：吸顶 56px 顶栏，背景 `paper/95` 搭配背景模糊与底部 1px 细线；内部容器 `max-w-[1080px]`。移动端：390px 宽度下姓名与 lucide menu 按钮同占一行；点击菜单展开全屏纸白抽屉，纵向排列导航链接。
   动效：抽屉在 200ms 内淡入。
2. **首屏 — 教授简介** — 左侧：`public/images/portrait-professor.webp`（3:4）置于带 6px 藏青边框的画框中，alt 为「身着藏青西装外套立于书架前的教授肖像」。右侧：眉标 mono 12px 大写酒红色「[FIELD]副教授」；H1 为 Newsreader 600 `clamp(40px, 5vw, 72px)` 藏青色：「[BRAND]」；副行 Libre Franklin 16px 静灰色「[UNIVERSITY] · [LAB_NAME]」；两段正文 Newsreader 19px 墨灰色 `max-w-[56ch]`：「我研究动物如何在不断变化的景观中迁徙，并构建能够让这些问题在宏观尺度上得到解答的统计方法与软件工具。」「实验室横跨生态学、统计学与计算机科学。我们公开代码与数据，并发表可供野外生态学者直接应用的论文。」研究兴趣以酒红描边芯片呈现：迁徙生态学、物种分布模型、贝叶斯统计、公民科学数据、气候适应。按钮：「发表论文」（藏青填充、白字 → `#/publications`）、「开放岗位」（酒红描边 → `#/people`）以及「下载履历」（带下载图标的文字链接，跳转 `#/cv` 并触发打印）。
   布局：网格 `lg:grid-cols-[36%_64%] gap-12 items-center py-16`。文字后方以低不透明度铺设代码绘制的 SVG 点阵图（navyTint 与 burgundy 配色），呼应物种分布图。移动端：肖像呈 4:5 比例、`max-w-[320px]`，随后排列文字。
   动效：文字在 400ms 内上浮淡入；肖像从 `scale 1.02` 轻缓回落。
3. **动态新闻** — H2「动态。」四行条目，左侧等宽字体标示时间，右侧一句话简讯：「新预印本：面向翱翔鸟类的风场感知迁徙模型。」（本月）；「两项开放岗位：博士生全额奖学金与研究助理。」（上月）；「在环境数据大会作主旨报告。」（三个月前）；「与 K. Mensah 合作的红外相机基准研究获最佳论文奖。」（五个月前）。附链接「实验室动态归档」→ `#/people`。
   布局：行高 `py-3` 搭配 1px rule 分隔线，桌面端时间列宽 120px。
   动效：无。
4. **代表性论文** — H2「代表性论文。」五行条目，沿用论文页格式（标题、等宽作者、发表载体、年份），附复制 BibTeX 与 PDF 按钮；链接「全部论文」→ `#/publications`。
   布局：行高 `py-4` 搭配 1px rule 分隔线。
   动效：各行按 60ms 错峰上浮淡入。
5. **研究项目** — H2「研究项目。」三张卡片，顶部各配一幅代码绘制的插图：「BirdFlow」— 插图：点阵地图上向北拱起的酒红色箭头 —「融合气象雷达与公民科学数据构建的大陆尺度鸟类迁徙模型。」；「微气候记录仪」— 插图：藏青线条绘制的小型电路板与传感器示意图 —「面向野外温湿度监测的 12 美元开源硬件记录仪。」；「占域分析工具包」— 插图：带误差棒的柱状图 —「面向红外相机与野外调查数据的快速、文档完备的贝叶斯占域模型。」每张卡片链接至 `#/projects`。
   布局：网格 `md:grid-cols-3 gap-6`；插图比例 16:10，底色 navyTint。
   动效：插图在 350ms 内淡入。

### 论文（`#/publications`）
1. **筛选与论文列表** — H1「发表论文。」胶囊筛选器：主题（全部、迁徙、分布、方法、气候）、类型（全部、期刊、会议、预印本）、年份（全部、2025、2024、2023、2022 及以前）；等宽计数「共 12 篇论文」。每行内容：标题 Newsreader 600 20px 藏青色；作者 mono 13px 墨灰色，其中教授本人姓氏以酒红色标出；发表载体与年份 mono 13px 静灰色；两个小型按钮「BibTeX」（复制条目）与「PDF」（在行下展开摘要面板，包含摘要正文、提示行「本论文为示例条目，无实际 PDF 文件。」及「复制 BibTeX」链接）。十二篇论文如下：「Wind-aware migration models for soaring birds（面向翱翔鸟类的风场感知迁徙模型）」— Anastasi, Kaur, Okafor — Annals of Spatial Ecology, 2025，期刊，迁徙；「Scaling species distribution models to 10-m resolution（将物种分布模型扩展至 10 米分辨率）」— Anastasi, Chen — Journal of Wildlife Informatics, 2024，期刊，分布；「A benchmark for camera-trap occupancy estimators（红外相机占域估计方法基准评测）」— Mensah, Anastasi — Ecological Computing Review, 2024，期刊，方法；「Learning phenology from street-level imagery（从街景影像学习物候变化）」— Anastasi, Reyes, Chen — Proceedings of the Conference on Environmental Data, 2023，会议，气候；「Cheap sensors, strong inference: logging microclimate at scale（低成本传感器与强统计推断：规模化微气候记录）」— Kaur, Anastasi — Annals of Spatial Ecology, 2023，期刊，方法；「Route optimisation for volunteer survey networks（志愿者调查网络的路径优化）」— Okafor, Anastasi — Journal of Wildlife Informatics, 2022，期刊，方法；「Uncertainty maps for habitat suitability under climate scenarios（气候情景下栖息地适宜性的不确定性制图）」— Anastasi — Ecological Computing Review, 2022，期刊，气候；「Do movement models transfer across continents? A test with storks（迁徙模型能否跨大陆迁移？以鹳类为例的检验）」— Chen, Anastasi, Mensah — Annals of Spatial Ecology, 2021，期刊，迁徙；「Open tools for cleaning citizen-science observations（用于清洗公民科学观测数据的开源工具）」— Anastasi, Reyes — Preprint, 2021，预印本，方法；「Heterogeneous satellites, homogeneous features（异构卫星与同质特征提取）」— Anastasi, Chen, Kaur — Proceedings of the Conference on Environmental Data, 2020，会议，分布；「Microrefugia in agricultural landscapes（农田景观中的微型避难所）」— Mensah, Anastasi — Journal of Wildlife Informatics, 2019，期刊，气候；「A field guide to Bayesian occupancy models（贝叶斯占域模型野外应用指南）」— Anastasi — Ecological Computing Review, 2018，期刊，方法。每篇均在 `content.ts` 中配有两句摘要。
   布局：筛选器在列表上方自动折行；列表行 `py-4` 搭配 1px rule 分隔线；摘要面板横跨整行宽度。
   动效：筛选与复制反馈按动效规范执行。

### 项目（`#/projects`）
1. **研究项目** — H1「研究项目。」每个项目作为一个区块，插图与两段文字并排呈现：「BirdFlow」—「每年春季，数十亿只候鸟向北迁徙。BirdFlow 结合气象雷达、光敏定位仪与公民科学观测记录，逐夜刻画这些迁徙轨迹。」「目前已有两家保护网络使用该模型来安排风电场停机窗口。」；「微气候记录仪」—「市售商用记录仪的成本常常超过其所支持的野外工作本身。我们设计了一款成本 12 美元的开源硬件记录仪，并配套手机应用读取数据。」「已有四百台设备部署于三大洲的野外监测点。」；「占域分析工具包」—「红外相机拍摄的影像数量远超人工核验能力。该工具包可在数秒内完成贝叶斯占域模型拟合，并自动生成方法学段落。」每个项目列出三位参与成员，并附「代码与数据」链接，点击提示「可按需申请获取（示例）」。
   布局：区块间以 1px rule 分隔；桌面端插图占 40%、文字占 60%，移动端纵向堆叠。
   动效：插图在 350ms 内淡入。

### 教学（`#/teaching`）
1. **课程列表** — H1「教学课程。」三门课程：「空间生态学」— ECL 640 · 研究生 · 秋季 —「物种分布模型、迁徙生态学及其背后的数据方法。」；「生态学数据分析」— ECL 320 · 本科生 · 春季 —「从杂乱的野外笔记走向经得起推敲的统计模型。」；「科学计算」— CS 210 · 本科生 · 秋季 —「版本控制、可复现报告，以及足够得心应手的 Python 编程。」每行链接至对应课程页（`#/teaching/spatial-ecology`、`#/teaching/data-analysis`、`#/teaching/scientific-computing`），并显示等宽说明行「12 名学生 · 讲授与实验课」。
   布局：行高 `py-5` 搭配 1px rule 分隔线；课程代码以等宽酒红色呈现。
   动效：悬停行时呈现 navyTint 背景。
2. **课程详情页** — 在 `#/teaching/<slug>` 显示（缺少 slug 时默认打开 `#/teaching/spatial-ecology`）：面包屑「教学」；H1 为课程标题；等宽信息行显示课程代码、层次与学期；课程简介段落；「教学大纲」分为八行，含周次、主题与等宽标签（「讲授」「实验」「项目」）：「第 1 周 — 物种为何栖居于此 — 讲授」；「第 2 周 — 仅出现记录数据 — 讲授」；「第 3 周 — Maxent 及其争议 — 实验」；「第 4 周 — 占域模型 — 讲授」；「第 5 周 — 拟合占域模型 — 实验」；「第 6 周 — 动物运动与遥测数据 — 讲授」；「第 7 周 — 课题门诊 — 项目」；「第 8 周 — 课题汇报 — 项目」；底部附一行「答疑时间：每周四下午 2:00 至 4:00。」其余两门课程在 `content.ts` 中各自拥有八周大纲。
   布局：`max-w-[760px]`；大纲行 `py-3` 搭配 1px rule 分隔线。
   动效：无。

### 报告（`#/talks`）
1. **学术报告** — H1「学术报告。」六行条目：报告标题、等宽会议/单位名称（全部虚构：「环境数据大会」「哈洛兰大学生物系」「空间生态学研讨会」「野生动物信息学工作坊」）、标签芯片「特邀」或「投稿」，以及跳转至 `#/talks/<slug>` 的「幻灯片」按钮。六场报告：「风向改变时，候鸟飞往何处？」— 环境数据大会，2025，特邀；「十米级分辨率的物种分布模型」— 空间生态学研讨会，2024，特邀；「在浏览器中运行占域模型」— 野生动物信息学工作坊，2024，投稿；「从街景图像中学习物候」— 环境数据大会，2023，投稿；「12 美元记录仪的诞生」— 哈洛兰大学生物系，2023，特邀；「坦承不确定性的生态地图」— 空间生态学研讨会，2022，特邀。
   布局：行高 `py-4` 搭配 1px rule 分隔线；直角芯片配 1px 藏青边框，「特邀」标以酒红色。
   动效：无。
2. **幻灯片浏览器** — 在 `#/talks/<slug>` 显示：报告标题与场合；一个 16:9 的幻灯片画框，在纸白底色上以藏青和酒红代码绘制五页幻灯片（封面页含报告标题与主讲人姓名；三页内容页各含简短小标题与三条要点；结束页「感谢聆听——代码与数据可按需索取」）；配上一页/下一页按钮、等宽页码计数「2 / 5」，并支持 ArrowLeft / ArrowRight 键盘切换。
   布局：幻灯片画框 `max-w-[960px]`；控制栏置于画框下方。
   动效：幻灯片间 250ms 交叉淡入淡出；减弱动态效果下即时切换。

### 成员（`#/people`）
1. **实验室成员** — H1「团队成员。」导语段落：「[LAB_NAME] 现有八位成员：两位博士后、四位博士生与两位研究助理。」五人网格，包含肖像、姓名、身份、一句话研究方向与等宽虚构邮箱：[BRAND] — 课题组负责人（`portrait-professor.webp`）；「卡比尔·奥卡福」— 博士后 —「翱翔鸟类迁徙模型。」— `member-1.webp`，alt「戴眼镜身穿灰毛衣的博士后研究员肖像」；「陈美琳」— 博士生 —「高分辨率物种分布模型。」— `member-2.webp`，alt「身穿酒红色上衣的博士生肖像」；「夸梅·门萨」— 博士生 —「面向红外相机的占域模型。」— `member-3.webp`，alt「身穿藏青衬衫外套的博士生肖像」；「亚历杭德拉·雷耶斯」— 研究助理 —「公民科学数据清洗与治理。」— `member-4.webp`，alt「身穿鼠尾草绿衬衫的研究助理肖像」。下方全宽展示 `public/images/lab-group.webp`（16:9），alt「从背后拍摄的实验室成员围坐图书室长桌研讨的场景」。
   布局：网格 `md:grid-cols-2 lg:grid-cols-5 gap-6`；肖像为正方形配 1px 藏青边框；合影为 16:9 并附说明文字。
   动效：肖像按 60ms 错峰淡入。
2. **已毕业成员与开放岗位** — H2「已毕业成员。」四行条目：「莉娜·菲舍尔 — 博士 — 现就职于高山生态研究中心」；「托马斯·里维拉 — 博士后 — 现就职于野生动物信息学研究所」；「艾莎·贝洛 — 研究助理 — 现为数据科学家」；「乔纳斯·韦伯 — 硕士 — 现为高中教师」。H2「开放岗位。」两张卡片：「博士生奖学金 — 迁徙生态学与风电协同」—「四年制全额资助，秋季入学。熟悉 R 或 Python 并热爱野外工作。」；「研究助理 — 数据工程」—「一年期，可续聘。负责守护我们的数据管线规范可靠。」按钮「申请方式」展开提示面板：「请将简短说明与个人履历发送至上方邮箱。本页为示例页面，不会发送任何信息。」
   布局：已毕业成员行 `py-3` 搭配 1px rule 分隔线；桌面端岗位卡片并排展示。
   动效：面板在 200ms 内下滑展开。

### 履历（`#/cv`）
1. **个人履历** — H1「个人履历。」附带调用 `window.print()` 的按钮「打印或另存为 PDF」。各栏目在左侧 120px 等宽列标示年份区间：教育背景 —「生态学博士 — 哈洛兰大学，2012」；「统计学硕士 — 海岸大学，2008」；「生物学学士 — 海岸大学，2006」。学术任职 —「副教授，哈洛兰大学，2021 – 至今」；「助理教授，哈洛兰大学，2015 – 2021」；「博士后研究员，野生动物信息学研究所，2012 – 2015」。荣誉奖项 —「青年学者奖，空间生态学会，2019」；「最佳论文奖，环境数据大会，2024」。代表性论文 — 以紧凑列表展示前五篇论文。教学经历 — 三门课程。学术服务 —「副主编，Annals of Spatial Ecology，2022 – 至今」；「审稿委员会成员，环境数据大会，2023、2024」。文末附等宽注脚：「示例履历，所列日期与条目均为虚构。」
   布局：`max-w-[820px]`；行高 `py-3` 搭配 1px rule 分隔线。打印样式表隐藏页眉、导航与页脚，除藏青标题外去除其他色彩，并设定 18 mm 页边距。
   动效：无。

## 素材
- 图片：六张由 VibeFather 生成的摄影作品，下载至 `public/images/` 且不作他用：`portrait-professor.webp`（3:4）、`lab-group.webp`（16:9）、`member-1.webp`、`member-2.webp`、`member-3.webp` 与 `member-4.webp`（1:1）。每张均从 https://media.vibefather.ai/assets/4d45d089-d722-4474-91dc-d1d231d266eb/<file> 下载；alt 文本见上方各区块说明。图中人物均为虚构。在 `ASSETS.md` 中注明来源：「Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.」
- 图片：研究项目插图、首屏点阵图与报告幻灯片均使用代码绘制的内联 SVG 与 HTML。
- 图标：`lucide-react` npm 包 (ISC)：`menu`、`x`、`copy`、`check`、`fileText`、`download`、`printer`、`chevronLeft`、`chevronRight`、`arrowUpRight`、`mail`。不引入其他图标库，全站无 Logo 或校徽。
- 字体：Fontsource 可变字体包 (OFL-1.1)：`@fontsource-variable/newsreader`、`@fontsource-variable/libre-franklin` 与 `@fontsource/ibm-plex-mono`，在 `main.tsx` 中导入。严禁任何字体 CDN 链接。

## 禁忌事项
- 无后端：无服务端代码、API 路由、数据库、鉴权或网络请求。复制引用、筛选过滤、幻灯片浏览与打印功能均在浏览器本地运行。
- 教授、实验室、院校、每篇论文、课程、报告、奖项、期刊与会议均为虚构示例内容；严禁提及或展示任何真实大学、院系、期刊、出版社、资助机构、真实人物、校徽或校印。
- PDF 按钮仅展开摘要面板并坦诚说明无实际 PDF 文件，不留任何死链接。
- 除上述六张生成的肖像照外，不添加其他正面人像；严禁出现大学校徽、印章、校园建筑照或 Logo。
- 严禁渐变、阴影、毛玻璃效果或圆角卡片；仅使用扁平纸白、藏青、酒红配色，配以 1px 细线与利落直角。
- 酒红为唯一强调色；纸白底上的小号酒红文字仅用于 13px 及以上的等宽字体。
- 全部资源自托管：字体通过 Fontsource 包内置，图片下载至项目中，无 CDN script 或 link 标签、无 Google Fonts、无统计代码。
- Vite `base: './'` 并使用相对资源路径；站内链接采用锚点（`#/publications`、`#/teaching/spatial-ecology`）或真实文件名，绝不使用裸目录；缺少 slug 的详情路由展示第一项。
- 生产构建需压缩且无 source map；`dist/` 控制在 20 MB 以内。
- `prefers-reduced-motion`：取消淡入淡出，一切即时切换。切勿在等待进入视口触发前使用 `clip-path` 或零透明度隐藏整个元素。
- 履历页须清晰可打印：无导航、无页脚、白底黑字、无跨页截断的行。
- Tailwind 透明度工具类使用默认刻度（例如 `/95`）；自定义数值须写成任意值形式。
- 不做额外 SEO 配置：带 [BRAND] 的纯 `<title>` 与一个 favicon 即足够。
- 严禁抄袭任何参考站点的代码、文案、图像或字体；模板名称、slug、文案与 alt 文本中均不得出现真实品牌名。

---
— Prompt by VibeFather · https://vibefather.ai/t/academic-researcher-website · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 许可） · 申请下架：https://vibefather.ai/takedown
