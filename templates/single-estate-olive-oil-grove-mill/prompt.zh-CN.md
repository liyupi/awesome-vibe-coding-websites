> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 单一庄园橄榄园与榨油坊

严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余部分保持不变。

## 简介
为虚构的地中海古山坡橄榄园与花岗岩石磨冷榨油坊 [BRAND]（位于 [ESTATE_REGION]）打造的阳光庄园旗舰网站。首屏以金色暮光下的梯田山坡开篇，古老苍劲的银绿橄榄树与干砌石灰岩矮墙构成画面主体（`./images/hero-ancient-olive-grove.webp`），左侧保留澄澈的暖阳天光留白，承托 Fraunces 展示体排版、680 mg/kg 多酚检测读数，以及直达交互式品种风味轮与当季配额抽屉的主操作按钮。页面依次展开：标志性交互式采收品种与多酚风味轮探索器（切换 3 款单一庄园品种——十月初早摘 Frantoio 680 mg/kg、深秋 Picual 540 mg/kg、山地 Arbequina 390 mg/kg；切换采榨窗口——初绿首榨 / 中秋珍藏；选择避光器皿规格——500ml 手拉陶土油壶 / 750ml 防紫外线药瓶玻璃 / 主厨 3 罐配额；同时实时驱动清晰的 SVG 六轴感官风味雷达图，平滑变形呈现胡椒辛辣尾韵、青杏仁、鲜朝鲜蓟、青草香、番茄叶与苦度六项评分，同步展示实验室游离脂肪酸 0.14%、石磨榨油温度 20.5°C、餐酒搭配建议与装瓶配额报价，并可加入持久化在 `localStorage` 中的侧滑采收配额盒抽屉）、三幅采收与冷榨萃取专著画廊（翠金未过滤鲜油倾倒、手工防紫外线陶土油壶、晨露手摘青橄榄草编筐）、石磨榨油坊与橄榄树荫庭院品鉴长桌区块（`./images/limestone-stone-mill.webp` 与 `./images/grove-tasting-courtyard.webp`）及 4 小时「从枝头到压榨」工艺纪实，最后以橄榄园品鉴席位与当季配额预约区块收束。

- 受众：精品手工橄榄油庄园、地中海农耕世家、高端风味食材商以及餐饮与精品酒店采购方。
- 目标：传递金色石灰岩庄园的宁静质感、实验室级早摘新鲜度与陶器承装的历久之美，并将主厨与家庭料理爱好者转化为当季新油配额预订。
- 调性：暖阳轻拂、本真质朴、植物学般精确、从容不迫——地中海石灰岩庭院与实验室级鲜榨标准的交融。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 和 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（400、500、600）、`@fontsource/dm-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 将全部品牌变量、3 款单一庄园橄榄品种及其六轴感官雷达分值、2 个采榨窗口、3 种防紫外线器皿规格、3 块庄园梯田微地块以及 4 个「从枝头到压榨」工艺阶段统一保存在 `src/content.ts` 中。
  - 将全部 6 张生成摄影图下载至 `public/images/`，并通过 `./images/<file>` 引用。

## 变量
- [BRAND] — 橄榄油庄园名称（默认：「石磨青榄」）。虚构的地中海橄榄园与石磨油坊名称
- [ESTATE_REGION] — 庄园产区（默认：「奥尔恰谷与哈恩」）。虚构或区域性地中海橄榄丘陵产区
- [HERO_HEADLINE] — 首屏主标题（默认：「早摘青榄，离枝四小时内低温冷榨。」）。7–10 词或简练中文的暖阳编辑风主标题
- [CRUET_BASE] — 油壶起售价（默认：「€48」）。500ml 编号手工陶土油壶起始价格
- [ESTATE_EMAIL] — 庄园咨询邮箱（默认：「frantoio@pietraulivo.example」）。虚构的橄榄油坊邮箱
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/single-estate-olive-oil-grove-mill（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相应主题重写所有标题、段落、标签与图片说明——保持相同篇幅、调性与结构。布局、配色、字体与动效严格维持如下规范。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/single-estate-olive-oil-grove-mill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
