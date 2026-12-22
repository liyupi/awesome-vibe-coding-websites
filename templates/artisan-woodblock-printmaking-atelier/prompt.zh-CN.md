> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 匠人木版画工坊

严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余部分保持不变。

## 简介
为虚构的手工山樱木雕版与楮皮和纸版画出版工坊 [BRAND]（位于 [STUDIO_CITY]）打造的静谧京都木版画（Mokuhanga）旗舰网站。首屏呈现晨光洒入的桧木工作台，一块深雕抽象海浪纹的山樱木印版静置在竹箨马连（baren）与新拓靛蓝赭石版画旁（`./images/hero-carved-cherry-woodblock.webp`），左侧保留安宁的留白空间，承托 Fraunces 展示体排版、套色版次指标，以及直达交互式多版套色工作室与版画夹抽屉的主操作按钮。页面依次展开：标志性交互式多版套色对位与版次工作室（可独立开关 4 道雕版套色——01 墨线主版 / 02 普鲁士靛蓝海浪版 / 03 生赭石地平线版 / 04 朱砂矿彩点睛版；选择楮皮和纸克重——42gsm 薄楮纸 / 68gsm 馆藏奉书纸 / 90gsm 厚越前和纸；选择马连拓印力度——轻柔晕染 Bokashi / 利落平涂；同时实时查看分层 SVG 木版画套印打样视图，清晰显示见当（kento）角位对版槽、水性矿物颜料透叠效果、版次印数与画夹报价，并可保存至持久化在 `localStorage` 中的侧滑版画夹抽屉）、三幅限量版画与矿物颜料图书馆（微湿楮皮和纸晾晒木架、矿物颜料瓷碟、阳光桧木版画工作室）、山樱木雕刻与马连拓印工艺规程（`./images/cherry-woodblock-macro.webp` 与 `./images/woodblock-gouges-linen.webp`），以及藏家版画夹与工坊驻留预约区块。

- 受众：艺术木版画工坊、典藏纸本版画出版机构、当代画廊策展人以及限量版画藏家。
- 目标：直观展现多版见当对位的毫米级精度、水性矿物颜料的通透叠色与楮皮纤维的百年耐久，并将藏家转化为签名版画收藏与私享工坊造访。
- 调性：沉静、富触感、严谨自律、意境悠远——京都晨光木版画工作台与博物馆版画专著的相遇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 和 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（400、500、600）、`@fontsource/dm-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 将全部品牌变量、4 道可开关木版套色及其矿物颜料 SVG 图层、3 种楮皮和纸克重、2 种晕染压力模式、3 组限量版画作品以及 4 个木版画工艺阶段统一保存在 `src/content.ts` 中。
  - 将全部 6 张生成摄影图下载至 `public/images/`，并通过 `./images/<file>` 引用。

## 变量
- [BRAND] — 木版画工坊名称（默认：「樱木见当」）。虚构的日式传统木版画工作室名称
- [STUDIO_CITY] — 工坊所在城市（默认：「京都与松本」）。虚构的日本木版画工坊城市
- [HERO_HEADLINE] — 首屏主标题（默认：「陈年山樱木雕琢，拓印流动矿物本色。」）。7–10 词或简练中文的静谧版画工艺主标题
- [PRINT_BASE] — 限量版画起售价（默认：「¥48,000」）。多版套色限量版画起始价格
- [STUDIO_EMAIL] — 版画夹咨询邮箱（默认：「folio@sakurakento.example」）。虚构的版画工作室邮箱
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/artisan-woodblock-printmaking-atelier（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相应主题重写所有标题、段落、标签与图片说明——保持相同篇幅、调性与结构。布局、配色、字体与动效严格维持如下规范。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/artisan-woodblock-printmaking-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
