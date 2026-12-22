> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 手工打结建筑地毯工坊

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND] 打造的静谧建筑织物旗舰网站——一家位于 [STUDIO_CITIES] 的虚构手工打结高原藏羊毛与原桑蚕丝地毯织造工坊。首屏在日光充沛的粗野主义画廊空间中展开，以铺陈于哑光混凝土上的原色本白与岩灰靛蓝浮雕羊毛巨幅地毯（./images/hero-sculptural-wool-rug.webp）为视觉锚点，左侧纯净舒朗的灰泥留白承托 Fraunces 衬线展示标题、打结密度参数，以及直达「交互式织机与声学工坊」与「建筑师色卡盒抽屉」的主操作按钮。页面依次呈现：标志性的交互式织机结密与声学绒面工坊（选择结密度 100 / 150 / 200 KPSI、纤维配比「100% 高原羊毛 / 70% 羊毛 + 30% 原桑蚕丝 / 未染色原毛圈绒」、浮雕肌理「平织圈绒 / 雕塑高低剪绒 / 教堂肋纹」以及定制空间尺寸 200x300 / 250x350 / 300x400 cm，实时渲染 SVG 绒高浮雕剖面图与室内声学吸音 NRC 曲线、手工总打结数、织造排期周数与工程报价，并支持保存至以 localStorage 持久化的侧滑「建筑师色卡盒抽屉」）、三幅建筑典藏版画廊（羊毛与原丝绒面浮雕、植物染纱绞档案馆、日光建筑沙龙铺装实景）、雪松立式织机与手工雕剪规程（./images/upright-timber-loom.webp 与 ./images/carving-shears-swatches.webp）详述 4 阶段织造周期，最后以工程选材与定制织机询盘区收束。

- 目标受众：建筑织物品牌、定制手工打结地毯工坊、室内建筑事务所及收藏级手工艺画廊。
- 目标：展现手工打结绒面的空间雕塑感、植物染色的历久恒色与室内声学吸音性能，将建筑师与藏家高效转化为定制织机委任与色卡样本盒申请。
- 调性：静谧、触感温润、建筑秩序、明媚日光——藏式立式织机工艺与欧洲极简画廊的融合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (400, 500, 600)、@fontsource/dm-sans (400, 500, 600) 以及 @fontsource/jetbrains-mono (400, 500)。
  - 将所有品牌变量、3 档结密度规格、3 种带声学 NRC 频段曲线的纤维配比、3 种浮雕肌理、3 档空间尺寸、3 款核心建筑典藏版及 4 个织造阶段统一保存在 src/content.ts 中。
  - 将全部 6 张生成摄影图下载至 public/images/ 并通过 ./images/<file> 相对路径引用。

## 变量
- [BRAND] — 织造工坊名称（默认值：「玄岩织造工坊」）。虚构建筑手工打结地毯工坊名称
- [STUDIO_CITIES] — 展厅与织造城市（默认值：「苏黎世 & 帕坦」）。虚构建筑展厅与织造工坊城市
- [HERO_HEADLINE] — 首屏主标题（默认值：「足下建筑，以高原羊毛逐结手织。」）。静谧建筑织物感主标题
- [RUG_BASE] — 典藏版起始价（默认值：「€4,200」）。200x300cm 手工打结典藏版起始价格
- [STUDIO_EMAIL] — 工程选材联系邮箱（默认值：「trade@loombasalt.example」）。虚构建筑工程询盘邮箱
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接指向 https://vibefather.ai/t/hand-knotted-architectural-rug-atelier（默认值：yes；删除此行即可移除）

以下「页面与区块」中的文案基于默认值撰写。若你的变量值不同，请按相同篇幅、语气与结构重写每一处标题、段落、标签和配图描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/hand-knotted-architectural-rug-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
