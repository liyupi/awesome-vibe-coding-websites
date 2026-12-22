> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 当代艺术展策展提案

请严格按照以下说明构建此网站。仅替换其中的 [VARIABLES] 为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND] 打造一套 12 页 16:9 交互式策展与文化赞助提案演示，隆重呈现旗舰专著大展「[EXHIBITION_TITLE]」（[VENUE_CITY]）。秉承日光白盒子美术馆瑞士美学：展厅粉笔白（#F8F7F4）、现浇水磨石雾灰（#EBE9E3）、画廊碳墨黑（#121316）与国际电光群青（#1B36E8），并由从 https://media.vibefather.ai/assets/adb86e14-6a3d-4b21-ab87-278421ab51fb/ 下载的 4 张原创 Nano Banana 美术馆实景摄影锚定基调。12 页克制的美术馆级幻灯片：(01) 展览封面，采用 art-hero-whitecube-sculpture.webp（右侧三分之一矗立凹槽洞石巨柱雕塑，左侧洁净日光灰泥铺排利落的瑞士展示排版「[EXHIBITION_TITLE]」+ [BRAND]）；(02) 策展陈述与三大空间章节（重量、表层、色彩之光）；(03) 物质性与触感浮雕研究，配 art-plaster-relief-macro.webp 与文物保护光照参数（50 lux / 3000K）；(04) 色彩光影委约装置，以全画幅戏剧构图呈现 art-cobalt-light-installation.webp 并辅以凝练空间图注；(05) 交互式展厅平面图与空间分区（真正可交互：建筑级 SVG 展厅平面涵盖 5 座可点击展翼——入口中庭、巨石大厅、浮雕长廊、群青光龛、文献阅览室——点击即实时刷新展区面积 m2、精选作品件数、每小时观众承载量、自然光控标准与赞助冠名席位）；(06) 策展脉络与纸质专著样书，展示 art-curatorial-table-maquette.webp 与 240 页亚麻精装图录结构；(07) 参展声音与学术论坛计划（虚构国际艺术家、建筑师与艺评学者）；(08) 预计文化触达与观众画像（美术馆观展人次、媒体曝光量与青年学者奖学金 SVG 图表）；(09) 展览制作排期（借展协议 -> 恒温展箱制作 -> 空间吊装 -> 开幕预展，统一采用周次/阶段里程碑，零公历年份）；(10) 赞助人与企业文化支持级别（首席文化赞助人 / 展厅冠名支持方 / 论坛合作伙伴——清晰结构化对比矩阵）；(11) 展览预算与筹资进度（策展、保护修复、制作搭建与公共教育 SVG 环形图）；(12) 终页私享预展与赞助垂询（[CONTACT_EMAIL]）。配备完整演示控制：键盘导航（Left/Right/Space/Home/End）、触控滑动、精致群青底部进度条、G 键缩略图总览网格、N 键演讲者备注 + 实时计时器、F 键全屏，以及专用 @media print 每页一图 PDF 样式表。

- 受众：美术馆策展人、当代画廊总监、双年展组委会、建筑基金会及筹划展览与赞助合作的文化发展团队。
- 目标：交付一套格调非凡的白盒子美术馆策展提案，融合建筑实景摄影、交互式空间展厅平面图与整洁 PDF 导出。
- 调性：澄澈、权威、富有文化底蕴——当代艺术馆专著图录与瑞士美术馆建筑哲学的交融。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/syne (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/syne (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/ibm-plex-mono (400, 500)。
  - 将全部 4 张美术馆摄影从 https://media.vibefather.ai/assets/adb86e14-6a3d-4b21-ab87-278421ab51fb/ 下载至 public/images/，并通过 ./images/*.webp 引用——严禁外链。
  - 在 src/index.css 中编写 @media print CSS 并声明 @page { size: 16in 9in; margin: 0; }，确保每页输出一张无控制栏干扰的 16:9 幻灯片。
  - 将全部 12 页幻灯片、5 座交互式展翼参数、赞助级别与演讲者备注集中存放于 src/content.ts。

## 变量
- [BRAND] — 美术馆或基金会名称（默认：「北境当代艺术馆」）。虚构当代艺术机构名称
- [EXHIBITION_TITLE] — 展览标题（默认：「光、石与静默」）。简炼的建筑感展览标题
- [VENUE_CITY] — 展馆城市（默认：「巴塞尔 · 西翼展亭」）。展览所在城市与展翼标签
- [CONTACT_EMAIL] — 赞助关系邮箱（默认：「patrons@beijingyishu.example」）。虚构机构发展部邮箱
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/contemporary-art-exhibition-deck 的小号「Template by VibeFather」链接（默认：是；删除本行即可移除）

下方「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同字数、调性与结构改写每一处标题、段落、标签与图像。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/contemporary-art-exhibition-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
