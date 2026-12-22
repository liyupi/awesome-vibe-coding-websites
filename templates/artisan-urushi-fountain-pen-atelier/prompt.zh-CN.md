> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 漆艺手作钢笔工坊

严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余部分保持不变。

## 简介
为虚构的手工车制硬橡胶（Ebonite）与天然生漆（Urushi）钢笔工坊 [BRAND]（位于 [ATELIER_CITY]）打造的雅致日式漆艺书写器旗舰网站。首屏呈现晨光洒入的生亚麻布台面，一支摘帽无笔夹的赤溜涂（Aka-Tamenuri）生漆钢笔静卧其间，露出一枚温润闪耀的 18K 金笔尖（`./images/hero-urushi-fountain-pen.webp`）；左侧保留静谧浅色留白，承托 Cormorant Garamond 展示体排版、漆层道数指标，以及直达交互式笔尖打磨工作室与藏家笔谱抽屉的主操作按钮。页面依次展开：标志性交互式笔尖打磨与生漆涂层工作室（可选笔尖打磨规格——极细 EF 0.25mm / 中细 MF 0.40mm / 建筑师尖 Architect 0.30x0.85mm / 手写斜体 Cursive Italic 0.80x0.28mm；选生漆涂装——赤溜涂朱砂 Aka-Tamenuri / 黑吕色曜黑 Kuro-Roiro / 青溜涂靛蓝 Ao-Tamenuri；选出墨调校——干爽利落 / 均衡顺滑 / 丰沛饱满；同时实时渲染 SVG 铱粒触纸示意与纵横笔画宽度对照书法试样，并动态展示漆层道数、干笔身克重、荫室固化周数与定制报价，点击可保存至持久化在 `localStorage` 中的侧滑藏家笔谱抽屉）、三幅漆艺与礼盒典藏画廊（桧木荫室阴干笔杆、燕尾榫桐木礼盒、静谧建筑感书桌）、硬橡胶车制与荫室固化工艺规程（`./images/lacquer-spatulas-bench.webp` 与 `./images/gold-nib-tines-macro.webp`），以及私享笔尖调校与定制委托区块。

- 受众：高端定制钢笔工坊、日式生漆工艺工作室、制尖大师以及传世文房书写品牌。
- 目标：致敬多层溜涂生漆的深邃光泽、温润硬橡胶的握持平衡以及手工打磨 18K 金尖的书写反馈，并将书写者与藏家转化为专属执笔角度的笔尖定制委托。
- 调性：沉思、精准、温润生辉、历久传世——京都荫室漆艺工作台与触感建筑书写工艺的融合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 和 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（400、500、600）、`@fontsource/dm-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 将全部品牌变量、4 种手工打磨笔尖配置（含精确纵横 mm 比例）、3 种生漆配方（含涂层道数与透色基调）、3 档出墨调校、3 款代表性典藏版次以及 4 个工坊工艺阶段统一保存在 `src/content.ts` 中。
  - 将全部 6 张生成摄影图下载至 `public/images/`，并通过 `./images/<file>` 引用。

## 变量
- [BRAND] — 漆艺钢笔工坊名称（默认：「玄漆笔坊」）。虚构的日式生漆钢笔工坊名称
- [ATELIER_CITY] — 工坊所在城市（默认：「金泽与京都」）。虚构的日本漆艺工艺城市
- [HERO_HEADLINE] — 首屏主标题（默认：「手车硬橡胶胎，十二道生漆荫室养成。」）。7–10 词或简练中文的雅致书写工艺主标题
- [PEN_BASE] — 定制钢笔起售价（默认：「¥138,000」）。手工车制生漆钢笔起始价格
- [ATELIER_EMAIL] — 定制台咨询邮箱（默认：「muro@kurourushi.example」）。虚构的漆艺工坊邮箱
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/artisan-urushi-fountain-pen-atelier（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相应主题重写所有标题、段落、标签与图片说明——保持相同篇幅、调性与结构。布局、配色、字体与动效严格维持如下规范。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/artisan-urushi-fountain-pen-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
