> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 独立电影导演提案演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
一份 12 页、16:9 宽银幕 35mm 导演阐述与电影融资项目书演示文稿，面向 [BRAND]，推介由 [DIRECTOR_NAME] 执导的长片 '[FILM_TITLE]'（[BUDGET_TIER]）。夜场影院放映美学：暗厅黑曜石（#0B0C0F）、暖放映机炭灰（#16181F）、35mm 钨丝琥珀（#E09F3E）、影院 tally 绯红（#C83737）、银幕象牙白（#F2EFE9），并以 4 张原创 Nano Banana 电影摄影照片为锚点，照片下载自 https://media.vibefather.ai/assets/d03dbf7e-090b-465a-9bc7-17fa0e9e6511/。12 张宽银幕电影感幻灯片，气质克制、专著般沉稳：(01) 宽银幕片名卡，使用 film-hero-rain-neon-street.webp（蓝调时刻湿润小巷，右侧暖色障子门洞，左侧深炭灰底上压 monumental 衬线体 '[FILM_TITLE]' + 'A Film by [DIRECTOR_NAME]' + [BRAND]）；(02) 一句话梗概与主题脊柱（单句锐利 logline + 三幕结构节奏）；(03) 导演视觉阐述与色彩脚本，含 5 色宽银幕夜场色彩演进条（Rain Blue / Shoji Amber / Sodium Crimson / Cedar Fog / Sodium Black）；(04) 摄影、镜头与画幅比，使用 film-anamorphic-lens-macro.webp + 2.39:1 宽银幕光学语法说明；(05) 勘景与氛围世界，使用 film-dusk-coastal-highway.webp 全出血宽银幕构图，配稀疏氛围场景说明；(06) 角色肖像与选角方向（3 个主角原型，通过戏剧张力、弧光与调性说明描述——虚构角色，零真实演员姓名）；(07) 剪辑节奏与声景蓝图，使用 film-editing-lighttable-frames.webp + 模拟拟音与配乐说明；(08) 可比独立票房原型（3 个通用突破性独立市场基准，配预算到全球票房倍数的 SVG 条形图——绝不使用真实受版权保护的电影片名）；(09) 交互式制作融资与回款瀑布模拟器（真正可交互：总预算 $2M-$12M、地区税收返还 20%-40%、海外预售 % 15%-45%、预计电影节/流媒体收购倍数 1.2x-3.5x 的实时滑块，重新计算所需股权、回款走廊、净股权利润与投资人 IRR，并配动画 SVG 融资堆叠瀑布图）；(10) 制作日程（筹备 -> 28 天主体拍摄 -> 离线剪辑与混音 -> 世界首映巡回，使用周数计数，零日历年）；(11) 创意团队与制作 pedigree（[DIRECTOR_NAME]、摄影指导与 [BRAND] 执行制片人的虚构履历）；(12) 结尾剧本请求与资方放映联系方式（[CONTACT_EMAIL]）。完整键盘（Left/Right/Space/Home/End）、触摸滑动、微妙的钨丝琥珀底部进度轨 + 01/12 计数器、G 幻灯片总览网格、N 演讲者备注 + 实时计时器、F 全屏，以及专用的 @media print 每页 1 张幻灯片的 PDF 导出。

- 受众：独立电影导演、剧集主创、精品制作工作室、摄影指导与娱乐资方。
- 目标：交付一份 unmistakably 影院感的 16:9 电影项目书演示文稿，将 35mm 级 Nano Banana 制作剧照与交互式电影融资与回款瀑布图配对。
- 调性：氛围感、诗意、克制、资方可信——艺术影院专著遇上电影融资精度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/ibm-plex-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（400、500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/ibm-plex-mono（400、500）。
  - 从 https://media.vibefather.ai/assets/d03dbf7e-090b-465a-9bc7-17fa0e9e6511/ 下载全部 4 张电影摄影照片到 public/images/，并通过 ./images/*.webp 引用——切勿热链。
  - 在 src/index.css 中编写 @media print CSS，使用 @page { size: 16in 9in; margin: 0; }，每页精确打印 1 张干净的 16:9 幻灯片，并隐藏 UI 控件。
  - 将所有 12 张幻灯片、3 幕注释、色彩脚本色板、融资瀑布模型和演讲者备注集中到 src/content.ts 中。

## 变量
- [BRAND] — 制作公司名称（默认：“Nocturne Pictures”）。虚构的独立电影制作公司
- [FILM_TITLE] — 剧情长片工作标题（默认：“After the Last Ferry”）。富有诗意的独立长片标题
- [DIRECTOR_NAME] — 编剧兼导演姓名（默认：“Mina Harada”）。虚构导演全名
- [BUDGET_TIER] — 目标制作预算（默认：“$4.8M Feature · 35mm”）。预算与格式胶囊标签
- [CONTACT_EMAIL] — 制片与销售邮箱（默认：“slate@nocturnepictures.example”）。虚构的制作办公室邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/independent-film-director-pitch-deck（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/independent-film-director-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
