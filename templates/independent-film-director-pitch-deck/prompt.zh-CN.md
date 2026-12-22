> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 独立电影导演提案

请严格按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
为 [BRAND] 打造一套 12 页 16:9 变形宽银幕 35mm 胶片风格导演阐述与电影融资视觉企划书，呈现由 [DIRECTOR_NAME] 执导的长片《[FILM_TITLE]》（[BUDGET_TIER]）。整体采用夜幕影院放映美学：暗影放映厅黑曜石（#0B0C0F）、暖调放映机炭灰（#16181F）、35mm 钨丝琥珀金（#E09F3E）、摄影机录影警示绯红（#C83737）及银幕象牙白（#F2EFE9），并以从 https://media.vibefather.ai/assets/d03dbf7e-090b-465a-9bc7-17fa0e9e6511/ 下载的 4 张 Nano Banana 原创电影摄影剧照为视觉锚点。全套 12 页宽银幕电影幻灯片兼具克制而沉稳的画册气质：(01) 变形宽银幕片名主卡，采用 film-hero-rain-neon-street.webp（蓝调雨夜湿漉小巷与右侧暖光障子门，左侧深炭底上排布纪念碑式衬线体《[FILM_TITLE]》+「[DIRECTOR_NAME] 导演作品」+ [BRAND]）；(02) 故事梗概与主题脊梁（一句凝练的核心一句话故事 + 三幕剧结构节奏）；(03) 导演视觉阐述与色彩脚本，内置 5 色块宽银幕夜景色彩演进条（雨夜蓝 / 障子琥珀 / 钠灯绯红 / 雪松雾灰 / 钠光黑）；(04) 摄影美学、镜头与画幅比例，搭配 film-anamorphic-lens-macro.webp 与 2.39:1 变形宽银幕光学语法批注；(05) 堪景与氛围世界观，全出血宽银幕呈现 film-dusk-coastal-highway.webp 并附极简意境取景地注脚；(06) 角色肖像与选角方向（通过戏剧张力、人物弧光与情绪基调刻画 3 位核心主角原型——全部为虚构角色，零真实演员姓名）；(07) 剪辑节奏与声景蓝图，呈现 film-editing-lighttable-frames.webp 及模拟拟音与配乐构想；(08) 可比独立电影票房原型（3 个通用突围独立片市场基准，配预算与全球票房回报倍数 SVG 柱状图——绝不使用真实受版权保护的片名）；(09) 交互式制片融资与回本瀑布模型模拟器（真正可交互：实时拖动总预算 $2M-$12M、地区退税 20%-40%、海外预售比例 15%-45% 与预期影展/流媒体收购倍数 1.2x-3.5x 滑块，即时重算股权缺口、回本通道、净股权收益与投资人 IRR，并伴随动态 SVG 融资结构瀑布图）；(10) 制片周期排期（筹备期 -> 28 天主体拍摄 -> 离线剪辑与声音混录 -> 全球首映巡展，仅以周数标示，零日历年份）；(11) 主创团队与制片履历（为 [BRAND] 下的 [DIRECTOR_NAME]、摄影指导与执行制片人编写虚构代表作履历）；(12) 结语剧本索阅与资方试映联系页（[CONTACT_EMAIL]）。完整支持键盘导航（Left/Right/Space/Home/End）、触屏滑动、底部细腻钨丝琥珀进度轨道 + 01/12 计数、G 键缩略图总览网格、N 键演讲者备注 + 实时计时器、F 键全屏以及专用 @media print 每页一帧 PDF 导出。

- 目标受众：独立电影导演、剧集主创、精品制片厂、摄影指导及影视投资人。
- 核心目标：交付一套极具剧场仪式感的 16:9 电影视觉提案画册，将 35mm 质感 Nano Banana 制片剧照与交互式电影融资回本瀑布模型融为一体。
- 整体调性：氛围浓郁、诗意克制、严谨且具资方说服力——艺术影院专著美学与电影融资精密逻辑的完美交汇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/cormorant-garamond (400, 500, 600, 700)、@fontsource/inter (400, 500, 600) 及 @fontsource/ibm-plex-mono (400, 500)。
  - 将全部 4 张电影剧照从 https://media.vibefather.ai/assets/d03dbf7e-090b-465a-9bc7-17fa0e9e6511/ 下载至 public/images/ 并通过 ./images/*.webp 引用——严禁盗链。
  - 在 src/index.css 中编写 @media print 样式并设置 @page { size: 16in 9in; margin: 0; }，确保打印时隐藏界面控件且每页精准输出 1 张纯净 16:9 幻灯片。
  - 在 src/content.ts 中集中管理全部 12 页幻灯片内容、三幕笔记、色彩脚本色块、融资瀑布模型与演讲者备注。

## 变量
- [BRAND] — 制片厂名称（默认：「夜曲影业」）。虚构独立电影制片厂
- [FILM_TITLE] — 电影长片暂定片名（默认：「末班渡轮之后」）。诗意独立电影片名
- [DIRECTOR_NAME] — 编剧兼导演姓名（默认：「原田美奈」）。虚构导演全名
- [BUDGET_TIER] — 目标制片预算规格（默认：「$4.8M 长片 · 35mm 胶片」）。预算与拍摄格式徽标
- [CONTACT_EMAIL] — 制片与发行联系邮箱（默认：「slate@nocturnepictures.example」）。虚构制片办公室邮箱
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/independent-film-director-pitch-deck 的小号「Template by VibeFather」链接（默认：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、调性和结构改写每一处标题、段落、标签与画面文案。布局、色彩、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/independent-film-director-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
