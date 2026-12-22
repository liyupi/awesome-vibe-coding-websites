> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 手工编织纺织品画廊

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余部分保持不变。

## 简介
为位于 [GALLERY_CITY] 的虚构当代手工地毯与墙面挂毯画廊 [BRAND] 打造的沐浴日光建筑感旗舰官网。首屏铺展通透的石灰灰泥画廊展厅全幅摄影图（`./images/hero-textile-salon.webp`），左侧施以柔和阴影灰泥遮罩，令 Fraunces 展示体在静谧负空间中清晰醒目，辅以触感溯源徽章，直达「交互式空间尺度地毯规划器」与「手工织造系列目录」。页面依次流转至招牌交互式 SVG 空间尺度与绒高比例规划器（可在客厅沙龙、餐厅空间、画廊长廊三大建筑场景间切换，并自由选择 200×300cm、250×350cm、300×400cm 或定制走廊条毯尺寸，同时实时观看精准建筑俯视 SVG 平面图中手工地毯在比例尺橡木家具轮廓下动态缩放，联动更新边缘净距 cm、每平方米结数、绒高 mm、预计手工织造周数与准确报价）、可筛选的手工织造系列目录（手工打结羊毛、生丝浮雕、平织基里姆、墙面挂毯——每张卡片标明纤维配比、植物染色色卡点，并提供「加入 20×20cm 纱线色样」按钮，实时同步至持久化在 `localStorage` 中的侧滑色样盒与设计师询单抽屉）、触感织机与植物染色图文特辑（美利奴毛绒微距、天然植物染纱线束、立式实木手工织机、餐厅平织基里姆实景），以及展厅预约与设计师贸易合作区块。

- 目标受众：当代地毯画廊、手工编织纺织品屋、定制建筑地毯的室内建筑师，以及注重材质触感的高端家居美学品牌。
- 核心目标：传递澄澈日光、原生羊毛温润触感与建筑级严谨比例，同时让室内设计师与藏家轻松完成地毯精准选尺并申领实物纱线色样盒。
- 语调风格：沐浴日光、静谧克制、建筑理性且富于触感——宛如《Cereal》建筑生活专刊与传世织造行会的交汇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 目录生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（400、500、600）、`@fontsource/dm-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 在 `src/content.ts` 中集中维护所有品牌变量、3 套房间平面 SVG 几何数据、4 种织机尺寸及对应定价与织造周数、6 件手工织造作品目录，以及 4 张植物染色原料溯源卡。
  - 将全部 6 张生成的摄影图下载至 `public/images/`，并通过 `./images/<file>` 路径引用。

## 变量
- [BRAND] — 纺织品画廊名称（默认：「经纬土窑」）。虚构的建筑感手工编织地毯与纺织品画廊名
- [GALLERY_CITY] — 画廊城市（默认：「哥本哈根与瓦哈卡」）。虚构画廊展厅与手工织造工坊所在地
- [HERO_HEADLINE] — 首屏主标题（默认：「每一寸建筑羊毛与生丝，皆由手工逐结织就。」）。精炼静谧的画廊展示主标题
- [SWATCH_FEE] — 色样盒押金说明（默认：「¥240 可抵扣货款押金」）。定制实物纱线色样盒收费说明
- [GALLERY_EMAIL] — 设计师贸易邮箱（默认：「trade@tramaterra.example」）。虚构展厅贸易联络邮箱
- [CREDIT] — 在页脚保留一处小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/artisan-handwoven-textile-gallery（默认：yes；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。如果你的变量值不同，请相应重写每一处标题、段落、标签与图片说明——保持相同的篇幅、语调与结构。布局、配色、字体与动效须严格按规范执行。
请将所有文案、图片路径与链接集中在同一份内容文件中（例如 `src/content.ts`），并按区块作为键值组织，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/artisan-handwoven-textile-gallery?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
