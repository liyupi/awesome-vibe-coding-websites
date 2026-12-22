> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 植物护肤品牌发布演示文稿

请严格按照以下说明构建本网站。将文中的 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [BRAND]（[CITY_ORIGIN]）打造一套 12 页 16:9 纯净植萃护肤品牌发布与高端百货买手演示文稿，正式揭晓「[COLLECTION_NAME]」。采用沐浴日光的草本药房色板：浅雪花石膏白（#F8F6F1）、哑光洞石米（#ECE7DC）、深邃鼠尾草绿（#3F5343）、温润药瓶琥珀（#A86428）与浓缩炭墨黑（#1D1E1B），并以从 https://media.vibefather.ai/assets/8ad8bf7e-9d01-41eb-af05-4414f29a818d/ 下载的 4 幅原创 Nano Banana 静物与空间摄影作品作为视觉锚点。全套 12 页精炼 16:9 编辑风幻灯片涵盖：（01）品牌发布封面，运用 skin-hero-frosted-serum.webp（右侧呈现洞石台面上的磨砂鼠尾草绿与琥珀精华瓶，左侧沉静暖光雪花石膏底面上以 Cormorant Garamond 衬线体排印 [BRAND] 与「[COLLECTION_NAME]」）；（02）品类机遇与静奢美妆趋势跃迁（3 组易扫读市场核心数据 + SVG 品类增长柱状图）；（03）冷压萃取与屏障修护科学，配 skin-botanical-droplet-macro.webp 与临床保湿实测亮点（屏障锁水 +42%、0% 人工合成香精）；（04）单一产地植物供应链，配 skin-raw-botanical-ingredients.webp 与 4 大核心植萃成分矩阵（抹茶矿物泥、沙棘果油、超临界洋甘菊萃取、冷压山茶籽油）；（05）首发 4 款核心 SKU 产品架构（洁面 / 精粹水 / 屏障修护油 / 舒缓霜——标明零售单价、可替换玻璃瓶占比与毛利率）；（06）交互式零售渠道与 LTV 单位经济模型模拟器（**真实可交互**：支持实时拖动 DTC 直销与奢品零售渠道配比 %、明星精华零售价 $68-$140、以及 90 天复购补货率 35%-75% 三组滑块，动态计算综合毛利率 %、24 个月客户生命周期价值 LTV、获客回本周期与贡献利润，并驱动实时 SVG 堆叠渠道柱状图）；（07）触感旗舰店石材试妆洗手台与体验式零售，以建筑级跨页构图展示 skin-flagship-stone-sink.webp 并凸显现场咨询转化率提升；（08）可替换包装与减碳账本（玻璃瓶循环复用减重指标）；（09）媒体公关、皮肤管理师社群与口碑种草飞轮；（10）分阶段上市节奏（配方稳定性验证 -> 精品买手店首发 -> 旗舰专柜入驻 -> 空瓶替换计划，采用 Phase 01-04 阶段编号且不出现日历年份）；（11）种子轮融资与库存资金分配（[RAISE_TARGET] SVG 资金配置图表）；（12）收尾体验装申领与买手洽谈联络页（[CONTACT_EMAIL]）。完整演示控制体验：键盘翻页（Left/Right/Space/Home/End）、触屏滑动、纤细鼠尾草绿进度条 + 01/12 计数、G 幻灯片网格总览、N 演讲者备注 + 实时计时器、F 全屏切换，以及专属 @media print 每页一屏 PDF 打印导出。

- 目标受众：纯净美妆品牌创始人、护肤配方实验室、高端百货买手以及消费品牌风险投资人。
- 目标：交付一套日光通透、如美术馆般沉静克制的 16:9 护肤品牌发布演示文稿，将通透质感 Nano Banana 瓶器与植萃摄影同实时零售单位经济模型融为一体。
- 调性：自然植萃、宁静克制、临床可信且商业敏锐——建筑感现代药房画册美学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（400、500、600）、@fontsource/plus-jakarta-sans（400、500、600）与 @fontsource/ibm-plex-mono（400、500）。
  - 将全部 4 幅植物护肤摄影图从 https://media.vibefather.ai/assets/8ad8bf7e-9d01-41eb-af05-4414f29a818d/ 下载至 public/images/，并统一使用 ./images/*.webp 相对路径引用——严禁外部热链。
  - 在 src/index.css 中编写 `@media print` 样式，配置 `@page { size: 16in 9in; margin: 0; }`，打印时隐藏所有界面控件，确保每页输出一张干净的 16:9 幻灯片。
  - 将全部 12 页幻灯片文案、SKU 规格、零售毛利模拟器计算公式与演讲者备注集中存放于 src/content.ts。

## 变量
- [BRAND] — 护肤品牌名称（默认：「植序森屿」）。虚构高端植物护肤品牌名
- [COLLECTION_NAME] — 首发产品系列名（默认：「静息屏障修护系列」）。精炼首发系列名称
- [CITY_ORIGIN] — 配方实验室所在城市（默认：「哥本哈根 · 植萃实验室」）。实验室产地副标题
- [RAISE_TARGET] — 种子轮融资金额目标（默认：「$2.8M」）。融资目标规模
- [CONTACT_EMAIL] — 买手与投资人联系邮箱（默认：「buyers@zhixusenyu.example」）。虚构商务联系邮箱
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/botanical-skincare-brand-launch-deck（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应改写每一处标题、段落、标签与画面内容——保持相同的篇幅、语气与结构。布局、色彩、字体与动效则保持与说明一致。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/botanical-skincare-brand-launch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
