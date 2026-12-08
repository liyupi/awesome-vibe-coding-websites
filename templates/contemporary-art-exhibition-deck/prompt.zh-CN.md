> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 当代艺术展览演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
为 [BRAND] 制作一份 12 页 16:9 的互动策展与文化赞助演示文稿，呈现旗舰专著展览 '[EXHIBITION_TITLE]'（[VENUE_CITY]）。阳光充沛的白立方博物馆瑞士美学：画廊粉笔白（#F8F7F4）、浇筑水磨石雾（#EBE9E3）、碳黑画廊墨（#121316），以及电光国际群青（#1B36E8），并以 4 张原创 Nano Banana 博物馆照片为锚点，照片下载自 https://media.vibefather.ai/assets/adb86e14-6a3d-4b21-ab87-278421ab51fb/。12 页克制的博物馆级幻灯片：(01) 展览封面，使用 art-hero-whitecube-sculpture.webp（右侧三分之一处为凹槽洞石独石，左侧洁净阳光石膏面上为清晰瑞士展示字体 '[EXHIBITION_TITLE]' + [BRAND]）；(02) 策展陈述与三个空间章节（重量、表面、色彩之光）；(03) 材料性与触觉浮雕研究， featuring art-plaster-relief-macro.webp + 文物保护光照规格（50 lux / 3000K）；(04) 色彩之光委任作品， featuring art-cobalt-light-installation.webp，采用全出血戏剧性构图并配简洁空间说明；(05) 互动展览平面图与空间分区（真正可互动：建筑 SVG 画廊平面图，含 5 个可点击翼区——入口中庭、独石大厅、浮雕走廊、群青壁龛、阅览室——实时更新翼区面积 m2、重点作品数量、每小时访客容量、日光控制规格及赞助人冠名机会）；(06) 策展过程与印刷专著样书， featuring art-curatorial-table-maquette.webp + 240 页亚麻布图录拆解；(07) 参与声音与研讨会计划（虚构的国际艺术家、建筑师与随笔作者）；(08) 预计文化影响力与受众画像（博物馆参观量、媒体曝光、学生奖学金 SVG 图表）；(09) 展览制作时间线（借展协议 -> 板条箱制作 -> 吊装 -> 预展，使用周/阶段里程碑，零日历年）；(10) 赞助人与企业赞助层级（首席文化赞助人 / 翼区承保人 / 研讨会合作伙伴——清晰结构化对比矩阵）；(11) 展览预算与资金进度（策展、文物保护、制作、公共项目 SVG 环形图）；(12) 闭幕私人预览与赞助人咨询（[CONTACT_EMAIL]）。完整演示文稿控制：键盘（左/右/空格/Home/End）、触摸滑动、微妙的群青底部进度轨、G 幻灯片概览网格、N 演讲者备注 + 实时计时器、F 全屏，以及专用的 @media print 每页 1 张幻灯片的 PDF 样式表。

- 受众：博物馆策展人、当代画廊总监、双年展组织者、建筑基金会及文化发展团队，用于推介展览与赞助人。
- 目标：交付一份无可置疑地尊贵的白立方博物馆策展演示文稿，将建筑摄影与互动空间画廊平面图及干净的 PDF 导出相结合。
- 语调：明亮、权威、文化流畅——Kunsthalle 专著遇上瑞士博物馆建筑。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/syne（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/ibm-plex-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/syne（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/ibm-plex-mono（400、500）。
  - 从 https://media.vibefather.ai/assets/adb86e14-6a3d-4b21-ab87-278421ab51fb/ 下载全部 4 张博物馆照片到 public/images/，并通过 ./images/*.webp 引用——切勿热链。
  - 在 src/index.css 中编写 @media print CSS，使用 @page { size: 16in 9in; margin: 0; }，每页精确输出 1 张干净的 16:9 幻灯片，并隐藏控件。
  - 将所有 12 张幻灯片、5 个交互式平面图翼区规格、赞助人层级和演讲者备注集中到 src/content.ts 中。

## 变量
- [BRAND] — 博物馆或基金会名称（默认："Kunsthalle Nord"）。虚构的当代艺术机构名称
- [EXHIBITION_TITLE] — 展览标题（默认："Light, Stone & Silence"）。简洁的建筑展览标题
- [VENUE_CITY] — 画廊城市（默认："Basel · Pavilion West"）。展览城市与展馆区域标签
- [CONTACT_EMAIL] — 赞助人关系邮箱（默认："patrons@kunsthallenord.example"）。虚构的发展办公室邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/contemporary-art-exhibition-deck（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/contemporary-art-exhibition-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
