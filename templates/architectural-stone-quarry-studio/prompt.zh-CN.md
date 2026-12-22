> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 建筑石材采石场工作室

严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余部分保持不变。

## 简介
为虚构的天然石材采石场与建筑大板工坊 [BRAND]（位于 [QUARRY_REGION]）打造的纪念碑式建筑展示网站。首屏以震撼的全出血建筑摄影开篇，呈现阶梯状白色大理石矿山崖壁（`./images/hero-quarry-monolith.webp`），左侧保留沉静的玄武岩阴影留白，承托 Cormorant/Fraunces 展示体排版、矿山海拔坐标，以及直达表面肌理对比器与设计师样板箱的主路径。页面依次展开：标志性交互式表面肌理与侧掠光对比器（在 4 种触感饰面间切换——丝绒哑光、荔枝面浮雕、高温火烧面、皮纹拉丝；拖动 15° 低角侧掠光至 75° 顶光的实时太阳入射角滑块，结合微距石材纹理摄影动态呈现凹凸阴影对比、光泽特性、DIN 防滑等级、孔隙率 % 与推荐室内外适用场景）、可筛选巨石荒料与大板库（大理石、洞石、火山玄武岩、绿蛇纹石——每块大板标注荒料编号、最大板面尺寸 cm、标准厚度 mm、矿脉纹理说明，并支持点击「加入 15×15cm 样板箱」，与持久化在 `localStorage` 中的侧滑设计师样板箱抽屉实时同步）、三幅建筑实景落地作品画廊（对纹大板展厅、悬挑洞石楼梯、整石凿刻玄武岩面盆），以及负责任开采与闭环水循环切割账册搭配展厅看板预约。

- 受众：建筑石材采石场、高端大理石与洞石供应商、室内建筑师、雕塑家具设计师以及奢华建材展厅。
- 目标：树立纪念碑般的静谧气度与博物馆级材料权威感，同时让建筑师能够轻松评估石材表面工艺并一键组装物理样板箱。
- 调性：巨石感、静谧、地质学维度、技术精准——瑞士建筑专著与维罗纳石材工坊的相遇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 和 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（400、500、600）、`@fontsource/dm-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 将全部品牌变量、4 种石材表面工艺技术参数、涵盖 4 大石种的 6 款矿山荒料大板、3 组建筑落地案例图以及开采遥测数据统一保存在 `src/content.ts` 中。
  - 将全部 6 张生成摄影图下载至 `public/images/`，并通过 `./images/<file>` 引用。

## 变量
- [BRAND] — 采石场工作室名称（默认：「北岩矿坊」）。虚构的建筑石材采石场与大板工坊名称
- [QUARRY_REGION] — 采石产区（默认：「阿普安山麓与维罗纳」）。虚构的采石场产区或石材矿区
- [HERO_HEADLINE] — 首屏主标题（默认：「取自整山矿脉的纪念碑式建筑石材。」）。6–10 词或简练中文的建筑展示主标题
- [CRATE_LEAD_TIME] — 样板箱发运时效（默认：「48 小时专业直发」）。建筑师样板箱发运周期
- [STUDIO_EMAIL] — 专业展厅邮箱（默认：「slabs@cavanordica.example」）。虚构的建筑师专业咨询邮箱
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/architectural-stone-quarry-studio（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相应主题重写所有标题、段落、标签与图片说明——保持相同篇幅、调性与结构。布局、配色、字体与动效严格维持如下规范。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/architectural-stone-quarry-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
