> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 从可可豆到巧克力排块的工坊

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余部分保持不变。

## 简介
面向 [BRAND]——一家在 [STUDIO_CITY] 烘焙微批次庄园可可的虚构单一产地 Bean-to-Bar 巧克力工坊——打造的感官奢华 DTC 官网商店。首屏以洞石上极具戏剧张力的几何调温黑巧克力碎块微距摄影为锚点，搭配温润 Fraunces 展示体、庄园溯源信息条，以及直达「交互式风土风味雷达探索器」与「四块品鉴礼盒自选台」的核心入口。页面顺次呈现招牌交互式单一产地风土与 SVG 风味雷达探索器（点击 5 款原创单一庄园排块——72% 埃斯梅拉达花香、78% 桑比拉诺柑橘、68% 皮乌拉烤燕麦、84% 基洛姆贝罗烟熏李子、70% 托莱多香料无花果——实时驱动 5 轴 SVG 风味雷达图在花香、柑橘、坚果、莓果与烘焙香料维度间平滑形变，同步呈现烘焙时长、精磨小时数与一键「加入单块」操作）、交互式 4 块装品鉴礼盒自选构建器（任选 4 块排块填入可视化礼盒槽位，附赠手写贺卡留言，一键将整套礼盒加入持久化在 `localStorage` 且带实时数量与小计控制的侧滑购物袋抽屉）、石磨精炼工艺跨页与花岗岩研磨机微距图，以及对比合作社直采溢价的透明农场收购价台账。

- 目标受众：手工 Bean-to-Bar 巧克力工坊、精品可可烘焙商、高端风味食品 DTC 品牌与感官编辑感电商网站。
- 核心目标：借助美术馆级微距食物摄影、交互式风味科学与流畅的品鉴礼盒选购流程，令访客仿佛亲口品尝到单一产地的风土风味并顺畅转化下单。
- 语调风格：感官丰沛、雅致克制、大地质感且深度透明——宛如精品葡萄酒侍酒师遇见手作可可匠艺。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 目录生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（400、500、600、700）、`@fontsource/dm-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 在 `src/content.ts` 中集中维护所有品牌变量、5 款单一产地巧克力排块及其 5 轴风味雷达数值、品鉴礼盒组合定价、4 阶段石磨精炼工艺与农场直采透明台账行数据。
  - 将全部 6 张生成的摄影图下载至 `public/images/`，并通过 `./images/<file>` 路径引用。

## 变量
- [BRAND] — 巧克力工坊名称（默认：「可可织坊」）。虚构的 Bean-to-Bar 手工巧克力工坊名
- [STUDIO_CITY] — 烘焙工坊城市（默认：「波特兰与瓦哈卡」）。虚构的巧克力烘焙工坊所在地
- [HERO_HEADLINE] — 首屏主标题（默认：「单一庄园可可，经花岗岩石磨慢研七十二小时。」）。富于感官张力的展示主标题
- [FLIGHT_PRICE] — 四块品鉴礼盒售价（默认：「¥328」）。四块装品鉴礼盒零售价
- [ATELIER_EMAIL] — 工坊联络邮箱（默认：「tasting@cacaoloom.example」）。虚构的客服联络邮箱
- [CREDIT] — 在页脚保留一处小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/bean-to-bar-chocolate-atelier（默认：yes；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。如果你的变量值不同，请相应重写每一处标题、段落、标签与图片说明——保持相同的篇幅、语调与结构。布局、配色、字体与动效须严格按规范执行。
请将所有文案、图片路径与链接集中在同一份内容文件中（例如 `src/content.ts`），并按区块作为键值组织，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/bean-to-bar-chocolate-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
