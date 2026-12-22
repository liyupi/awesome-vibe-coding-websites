> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 精品纸张与活版印刷装订工坊

严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余部分保持不变。

## 简介
为虚构的植物棉浆造纸坊、铸铁活版印刷工坊及手工锁线专著装订工作室 [BRAND]（位于 [PRESS_CITY]）打造的典藏级编辑风格旗舰网站。首屏以静谧的侧掠自然光呈现，展示淡色橡木桌上的厚重手工毛边棉纸、亚麻布面专著与朱砂印石（`./images/hero-deckle-cotton-folio.webp`），左侧保留舒缓的本色亚麻留白空间，承托 Fraunces 展示体排版、棉浆典藏指标以及直达交互式版次配置器与纸样抽屉的主操作按钮。页面依次展开：标志性交互式纸张材质与活版版次配置器（切换 3 种纸坊原纸——600gsm 纯棉破布浆纸、240gsm 半透明楮皮桑皮纸、420gsm 亚麻毛边纸；选择 3 种压印工艺——420µm 深层无墨盲压、碳黑与朱砂双色印、热压黄铜烫金；选择 3 种手工装订针法——裸脊亚麻锁线装、四孔线装、典藏蛤壳函套；并设定印数 25 / 100 / 250 册；同时实时联动精炼的触感 SVG 对开本与压痕深度蓝图，动态更新纸面纹理、毛边轮廓、微米级压印深度、pH 7.4 中性典藏保存年限、机台调校工时及版次报价，并可保存至基于 `localStorage` 持久化的侧滑纸样与印务档案抽屉）、三幅印刷与装订典藏画册（600gsm 盲压浮雕微距、铸铁平压活版印刷机、裸脊亚麻锁线书脊）、融合黄铜字盘（`./images/brass-type-case.webp`）与木梁晒纸阁楼（`./images/paper-drying-loft.webp`）的「从造纸到装订」工艺流程，以及纸样册申请与专著定制委托区块。

- 受众：艺术微喷与版画印刷师、高端定制文具与专著出版人、建筑专著工作室、手工装订师以及定制触感印刷品的奢华酒店与生活方式品牌。
- 目标：唤起活版印刷与手工装订特有的纸张克重、棉纤维肌理与静谧节律，同时将出版人与设计师转化为版次定制报价与纸样册申请咨询。
- 调性：具触感、典藏级、静谧克制、如书法般精准——京都和纸工坊与意大利棉浆印刷坊的交汇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 和 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（400、500、600）、`@fontsource/dm-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 将全部品牌变量、3 种纸张材质（含 gsm 克重/pH 值/纸厚规格）、3 种压印工艺（含微米级压深）、3 种手工装订针法、3 件典藏版次作品以及 4 个造纸至装订阶段统一保存在 `src/content.ts` 中。
  - 将全部 6 张生成摄影图下载至 `public/images/`，并通过 `./images/<file>` 引用。

## 变量
- [BRAND] — 纸坊与装订工坊名称（默认：「楮铁印社」）。虚构的棉纸工坊与活版装订工作室名称
- [PRESS_CITY] — 印坊所在城市（默认：「京都与博洛尼亚」）。虚构的造纸坊与印刷工坊城市
- [HERO_HEADLINE] — 首屏主标题（默认：「手工抄制纯棉纸，铸铁深压历久浮雕。」）。6–10 词或简练中文的触感编辑风格主标题
- [EDITION_BASE] — 起订版次价格（默认：「€1,450」）。25 册起订的定制专著或请柬版次起始价
- [PRESS_EMAIL] — 装订坊咨询邮箱（默认：「colophon@kartaplaten.example」）。虚构的印刷工坊邮箱
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/fine-paper-letterpress-bindery（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相应主题重写所有标题、段落、标签与图片说明——保持相同篇幅、调性与结构。布局、配色、字体与动效严格维持如下规范。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/fine-paper-letterpress-bindery?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
