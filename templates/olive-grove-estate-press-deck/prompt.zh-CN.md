> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 橄榄园庄园投资推介演示文稿

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余部分保持不变。

## 简介
一套 10 页 16:9 实拍质感地中海建筑橄榄园与冷榨庄园投资推介演示文稿，面向位于 [ESTATE_REGION] 的 [BRAND]（[ROUND_BADGE]、「[HERO_METRIC]」）。将 4 幅沐浴日光之地中海建筑与风味摄影图版，与交互式 5 地块风土等高线 SVG 地图及实时采收产量与庄园旅宿现金流模拟器深度融合。

- 目标受众：高端旅宿与再生农田私募股权基金、精品食材投资人及奢华农庄度假开发商。
- 核心目标：呈现地中海石砌建筑恒久质感的同时，以机构级清晰度论证严谨农业产出、高多酚 DTC 定价权与庄园旅宿现金流模型。
- 语调风格：阳光地中海建筑专著——洞石触感的克制美学、翡翠生机与机构级尽调清晰度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 目录生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 始终在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 将全部 4 张托管实拍图版从 https://media.vibefather.ai/assets/9d161473-51d9-4b2e-939a-d073425151fa/ 下载至 `public/images/`，并通过 `./images/...` 相对路径引用，确保每页均呈现清晰本地摄影。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `src/index.css` 中编写专用的 `@media print` 样式表，隐藏所有交互式控制栏/弹窗/备注，并以精确 16:9 横向比例逐页输出全部 10 页幻灯片（`break-after: page`）。

## 变量
- [BRAND] — 橄榄庄园品牌名（默认：「奥莱雅石丘庄园」）。虚构的地中海橄榄庄园名
- [BRAND_SLUG] — 小写域名标识（默认：「tenutaolea」）。用于投资人联络邮箱后缀
- [ESTATE_REGION] — 山坡海拔与风土标签（默认：「海岸石灰岩山丘 · 海拔 380m」）。虚构的地中海风土定位徽标
- [ROUND_BADGE] — 投资备忘录眉标（默认：「庄园股权 · 精品风味与旅宿」）。演示顶栏眉标
- [HERO_METRIC] — 核心品质与毛利指标（默认：「710 mg/kg 多酚含量 · 76% DTC 毛利率」）。封面核心论证数据
- [CREDIT] — 在页脚保留一处小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/olive-grove-estate-press-deck（默认：yes；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。如果你的变量值不同，请相应重写每一处标题、段落、标签与图片说明——保持相同的篇幅、语调与结构。布局、配色、字体与动效须严格按规范执行。
请将所有文案、图片路径与链接集中在同一份内容文件中（例如 `src/content.ts`），并按区块作为键值组织，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/olive-grove-estate-press-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
