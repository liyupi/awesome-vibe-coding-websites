> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 收藏级灯具画廊

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为位于 [GALLERY_CITY] 的当代建筑设计画廊旗舰 [BRAND] 打造的线上展馆，当前呈现展览「[EXHIBITION_TITLE]」。开篇以美术馆级布光的首屏引入：全出血呈现一座散发温润光晕的手工雕琢雪花石膏台灯展厅摄影，搭配克制典雅的衬线排版、当期展期与开放时间信息条，以及直达「互动环境色温调光台」与「限量编号作品图录」的入口。核心亮点包括：标志性的「日间至暮色环境色温调光台」（将色温从 5600K 画廊自然日光平滑滑动至 2400K 烛光暮色，或一键切换「自然日光 / 黄金时刻 / 暮色夜曲」预设，实时观察展厅墙面、建筑光晕暗角与灯具暖光质感的变化）；可筛选的「限量编号作品图录」（支持按类别——雕塑灯具、铸铜家具、陶瓷器皿——及状态——可藏 / 私人收藏——筛选 6 件编号收藏级作品；点击任意作品即可展开侧滑式「出处档案与私人洽购抽屉」，查看版数如「第 3 / 12 版」、尺寸、材质产地，以及写入 localStorage 的私人洽购表单）；策展人展览导言弹窗；以及私人观展预约弹窗。

- 目标受众：收藏级设计画廊、雕塑灯具工作室、当代家具工坊与建筑室内策展人。
- 建设目标：在网页中还原切尔西区或玛黑区收藏级设计画廊沉静而富有触感的空间氛围，同时直观展现雪花石膏与铸铜在日光与暮色之间的光影演变。
- 风格基调：策展感、静谧、建筑秩序、极致触感——兼具美术馆专著般的权威气质。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入 @fontsource/cormorant-garamond (400, 500, 600)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将所有画廊变量、6 件编号收藏级作品（含尺寸、版数、出处档案）、色温调光预设（5600K / 3200K / 2400K）、策展专文与观展预约时段统一存放在 src/content.ts 中。
  - 将全部 6 张生成摄影图片下载至 public/images/，并通过 ./images/<file> 相对路径引用。

## 变量
- [BRAND] — 设计画廊名称（默认：「溯光画廊」）。虚构收藏级设计画廊名称
- [EXHIBITION_TITLE] — 当期展览标题（默认：「石与铸铜的夜曲」）。虚构季度特展标题
- [HERO_HEADLINE] — 首屏主标题（默认：「以限量编号呈现雕塑之光与整石形态。」）。6–10 词（中文约 12–20 字）策展级展示主标题
- [GALLERY_CITY] — 画廊分布城市（默认：「安特卫普 · 纽约 · 京都」）。虚构展厅所在城市
- [DIRECTOR_EMAIL] — 典藏洽购邮箱（默认：「acquisitions@galeriesolaire.example」）。虚构画廊总监联系邮箱
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/collectible-lighting-gallery（默认：是；删除本行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步重写每一处标题、段落、标签与配图描述——保持相同的篇幅、语气与结构；布局、配色、字体与动效则严格按规范保留。
请将所有文案、图片路径与链接集中在单一内容文件中（例如 `src/content.ts`），按区块分键管理，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/collectible-lighting-gallery?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
