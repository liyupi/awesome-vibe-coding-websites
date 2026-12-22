> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 定制音乐会三角钢琴工坊

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余部分保持不变。

## 简介
为位于 [ATELIER_CITY] 的虚构欧洲手工阿尔卑斯云杉音乐会三角钢琴工坊 [BRAND] 打造的明澈日光旗舰官网。首屏铺展沐浴阳光的石灰灰泥音乐厅独奏画面，主体为一台无商标缎面乌木漆音乐会三角钢琴，支起的琴盖露出金色砂铸青铜铁骨与浅色云杉音板（`./images/hero-concert-grand-piano.webp`），左侧留出舒缓浅色负空间以衬托 Cormorant Garamond 展示体、琴弦张力参数，以及直达「交互式泛音与触键配重声学工作室」与「定制乐器档案抽屉」的主入口。页面顺次展开招牌交互式泛音与触键配重声学工作室（支持自由选择琴体长度 188cm 沙龙级 / 225cm 室内乐级 / 278cm 音乐会大三角、音板木材 Val di Fiemme 阿尔卑斯云杉 / 巴伐利亚高海拔云杉，以及弦槌整音风格 温润抒情 / 均衡独奏 / 辉煌交响，实时绘制涵盖第 1–8 泛音列的 SVG 泛音衰减曲线，同步更新琴弦总张力吨数、琴键下键配重克数 48g–54g、音板拱度 mm 与定制委托报价，并可保存至持久化在 `localStorage` 的侧滑乐器档案抽屉）、三联声学与制琴工艺画廊（手工缠铜低音弦与青铜挂弦钉微距、纯新美利奴羊毛弦槌击弦机、阳光室内乐独奏阁楼）、阿尔卑斯云杉音板与整音工作台工艺流程（`./images/alpine-spruce-soundboard.webp` 与 `./images/voicing-tools-bench.webp`），以及私人独奏厅试奏与选琴预约区。

- 目标受众：定制音乐会三角钢琴工坊、音乐厅声学总监、音乐学院演奏家与建筑声学设计机构。
- 核心目标：礼赞高海拔阿尔卑斯云杉的鲜活共鸣、手工针刺整音的微妙音色层次与传世琴壳弯制技艺，并将演奏家与音乐厅转化为私人试奏预约与定制委托。
- 语调风格：饱满共鸣、建筑理性、沉思克制且精准——维也纳独奏阁楼与阿尔卑斯林木声学的交融。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 目录生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（400、500、600）、`@fontsource/dm-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 在 `src/content.ts` 中集中维护所有品牌变量、3 款三角钢琴型号（188/225/278 cm）及其泛音衰减曲线数据、2 种阿尔卑斯云杉音板选项、3 种整音风格、3 组声学展板，以及 4 阶段制琴工序。
  - 将全部 6 张生成的摄影图下载至 `public/images/`，并通过 `./images/<file>` 路径引用。

## 变量
- [BRAND] — 钢琴工坊名称（默认：「云杉回响琴坊」）。虚构的欧洲音乐会三角钢琴制作工坊名
- [ATELIER_CITY] — 工坊所在地（默认：「格拉茨与因斯布鲁克」）。虚构的阿尔卑斯欧洲制琴城市
- [HERO_HEADLINE] — 首屏主标题（默认：「高海拔云杉，经由双手整音焕发鲜活共鸣。」）。富有诗意的声学手作主标题
- [PIANO_BASE] — 沙龙级三角钢琴起订价（默认：「€118,000」）。188cm 手工沙龙级三角钢琴定制起订价
- [ATELIER_EMAIL] — 独奏厅试奏邮箱（默认：「audition@klangfichte.example」）。虚构的钢琴工坊试奏联络邮箱
- [CREDIT] — 在页脚保留一处小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/bespoke-concert-grand-piano-atelier（默认：yes；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。如果你的变量值不同，请相应重写每一处标题、段落、标签与图片说明——保持相同的篇幅、语调与结构。布局、配色、字体与动效须严格按规范执行。
请将所有文案、图片路径与链接集中在同一份内容文件中（例如 `src/content.ts`），并按区块作为键值组织，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/bespoke-concert-grand-piano-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
