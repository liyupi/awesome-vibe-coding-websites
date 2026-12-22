> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 柴烧炻器窑工作室

严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余部分保持不变。

## 简介
为虚构的山坡穴窑柴烧炻器工作室 [BRAND]（位于 [KILN_VALLEY]）打造的静谧乡野陶艺专著旗舰网站。首屏呈现阳光洒落的原色石灰抹灰墙面，淡色木架上错落陈列三件自然落灰釉炻器（`./images/hero-woodfired-stoneware-shelf.webp`），左侧保留澄明温暖的灰泥留白空间，承托 Cormorant Garamond 展示体排版、窑炉烧成遥测指标，以及直达交互式穴窑烧成工作室与配额档案抽屉的主操作按钮。页面依次展开：标志性交互式穴窑烧成与松灰釉曲线工作室（可选器型——茶碗 Chawan / 执壶 Tokkuri / 建筑感储物陶罐；选泥料——粗长石炻土 / 含铁深色炻土 / 浅色半瓷土；选窑室位置——前膛火口 1320°C / 中膛落灰带 1280°C / 后膛还原棚 1230°C；同时实时绘制 SVG 110 小时热工烧成与还原保温曲线以及松灰熔融剖面图，联动呈现坯体克重、自然落灰釉层 mm 厚度与出窑配额费，并可保存至持久化在 `localStorage` 中的侧滑出窑配额档案抽屉）、三幅已烧成器物典藏画册（焦雪松台上的哑光铁釉茶碗与执壶、脚踏拉坯机上的湿润粗泥茶碗素坯、自然松灰熔融肩部微距）、五日赤松柴投柴与自然闷窑降温规程（`./images/anagama-red-pine-cordwood.webp` 与 `./images/potter-bamboo-tools-bench.webp`），以及开窑日与藏家私享看展预约台。

- 受众：茶道器物藏家、室内建筑师、精品酒店与茶空间陶艺策展人以及手作陶器爱好者。
- 目标：致敬山野原土慢拉坯、五昼夜赤松木柴烧与不可复制的自然松灰玻化落釉，同时将藏家转化为私享开窑观展预约与单品配额登记。
- 调性：沉静、泥土本真、元素感、从容不迫——山坡柴窑的静气与建筑专著的克制交汇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 和 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（400、500、600）、`@fontsource/dm-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 将全部品牌变量、3 种器型（含 SVG 110 小时烧成曲线与落灰熔融剖面）、3 种泥料、3 个窑室温区、3 件烧成典藏画册以及 4 个柴烧工艺阶段统一保存在 `src/content.ts` 中。
  - 将全部 6 张生成摄影图下载至 `public/images/`，并通过 `./images/<file>` 引用。

## 变量
- [BRAND] — 陶窑工作室名称（默认：「赤松窑」）。虚构的柴烧炻器窑工作室名称
- [KILN_VALLEY] — 山坡窑址区域（默认：「丹波筱山岭」）。虚构的乡野山谷窑址地名
- [HERO_HEADLINE] — 首屏主标题（默认：「山野原土，经五日赤松柴火自然玻化。」）。8–10 词或简练中文的柴烧炻器主标题
- [VESSEL_BASE] — 茶碗起售价（默认：「$340」）。柴烧炻器茶碗起始价格
- [KILN_EMAIL] — 开窑预约邮箱（默认：「kiln@kamapine.example」）。虚构的陶窑工作室邮箱
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/wood-fired-stoneware-kiln-atelier（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相应主题重写所有标题、段落、标签与图片说明——保持相同篇幅、调性与结构。布局、配色、字体与动效严格维持如下规范。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/wood-fired-stoneware-kiln-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
