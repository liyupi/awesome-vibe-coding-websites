> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 植物护肤品牌发布演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
为 [BRAND]（[CITY_ORIGIN]）打造一套 12 页 16:9 的纯净美妆品牌发布暨奢侈品百货买手提案演示文稿，正式揭晓“[COLLECTION_NAME]”。阳光植物药剂师调色板：浅雪花石膏灰泥（#F8F6F1）、磨光洞石（#ECE7DC）、植物深鼠尾草绿（#3F5343）、温暖药剂师琥珀色（#A86428）与浓缩咖啡炭墨（#1D1E1B），并以 4 张原创 Nano Banana 摄影作品为视觉锚点，图片下载自 https://media.vibefather.ai/assets/8ad8bf7e-9d01-41eb-af05-4414f29a818d/。12 页聚焦的 16:9 编辑式幻灯片：（01）品牌揭晓封面，使用 skin-hero-frosted-serum.webp（右侧洞石上摆放磨砂鼠尾草绿与琥珀色瓶身，左侧宁静阳光雪花石膏背景上以静谧的 Cormorant Garamond 衬线字体呈现 [BRAND] + “[COLLECTION_NAME]”）；（02）品类机遇与静奢美妆转向（3 个可扫读市场数据 + SVG 品类增长条形图）；（03）冷压萃取与屏障科学，使用 skin-botanical-droplet-macro.webp + 临床保湿标注（+42% 屏障锁水，0% 合成香精）；（04）单一产地植物供应链，使用 skin-raw-botanical-ingredients.webp + 4 种活性植物矩阵（Matcha Clay、Sea Buckthorn、Chamomile CO2、Cold-Pressed Camellia）；（05）核心 4-SKU 上市架构（Cleanse / Essence / Barrier Oil / Balm——单价、可补充玻璃瓶占比 %、毛利率）；（06）交互式零售渠道与 LTV 单位经济模拟器（真正可交互：DTC 与奢侈品零售组合占比 %、Hero Serum 零售价 $68-$140、90 天补货复购率 35%-75% 的实时滑块，动态计算混合毛利率 %、24 个月客户 LTV、回本周期与贡献利润，并配有实时 SVG 堆叠渠道条形图）；（07）触感旗舰水槽与体验式零售，使用 skin-flagship-stone-sink.webp，以建筑感跨页突出咨询转化提升；（08）可补充包装与碳减排台账（玻璃瓶重复使用重量指标）；（09）媒体、美容师公会与种子投放飞轮；（10）推广阶段（实验室稳定性 -> 精品药剂师发布 -> 旗舰柜台 -> 补充计划，Phase 01-04，不含日历年份）；（11）种子轮融资与库存资本分配（[RAISE_TARGET] SVG 分配图）；（12）结尾样品套件与买手咨询（[CONTACT_EMAIL]）。完整演示控制：键盘（Left/Right/Space/Home/End）、触摸滑动、细微鼠尾草绿进度条 + 01/12 计数器、G 幻灯片总览网格、N 演讲者备注 + 实时计时器、F 全屏，以及专用的 @media print 每页 1 张幻灯片的 PDF 导出。

- 受众：纯净美妆创始人、护肤配方实验室、奢侈品零售买手与消费品牌风投。
- 目标：交付一套 unmistakably sunlit、博物馆般静谧的 16:9 护肤发布演示文稿，将明亮的 Nano Banana 瓶身/植物摄影与实时零售单位经济相结合。
- 基调：植物系、静谧、临床可信、商业锐利——建筑药剂师编辑风格。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/ibm-plex-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（400、500、600）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/ibm-plex-mono（400、500）。
  - 从 https://media.vibefather.ai/assets/8ad8bf7e-9d01-41eb-af05-4414f29a818d/ 下载全部 4 张植物护肤照片到 public/images/，并通过 ./images/*.webp 引用——切勿热链。
  - 在 src/index.css 中编写 @media print CSS，使用 @page { size: 16in 9in; margin: 0; }，每页打印 1 张干净的 16:9 幻灯片，并隐藏 UI 控件。
  - 将所有 12 张幻灯片、SKU 规格、零售利润模拟器公式和演讲者备注集中到 src/content.ts 中。

## 变量
- [BRAND] — 护肤品牌名称（默认："Verdena Botanica"）。虚构的奢华植物护肤品牌名称
- [COLLECTION_NAME] — 首发产品线标题（默认："Stillness Barrier Collection"）。简洁的发布产品线名称
- [CITY_ORIGIN] — 配方实验室所在城市（默认："Copenhagen · Botanical Lab"）。实验室来源副标题
- [RAISE_TARGET] — 种子轮融资需求（默认："$2.8M"）。融资目标
- [CONTACT_EMAIL] — 买家与投资者邮箱（默认："buyers@verdenabotanica.example"）。虚构的联系邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/botanical-skincare-brand-launch-deck（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/botanical-skincare-brand-launch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
