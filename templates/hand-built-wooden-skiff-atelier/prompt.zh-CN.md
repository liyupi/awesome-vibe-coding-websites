> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 手工木质划艇工坊

严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余部分保持不变。

## 简介
为虚构的北欧叠板结构西加云杉与桃花心木划艇工坊 [BRAND]（位于 [BOATYARD_FJORD]）打造的清冽航海船厂旗舰网站。首屏呈现阳光洒入的刷白松木船坞，一艘修长的清漆木质叠板划艇架在木马支架上，敞开的船坞大门外即是薄雾缭绕的峡湾水面（`./images/hero-clinker-wooden-skiff.webp`）；左侧以柔和淡木留白空间承托 Fraunces 展示体排版、船体轻量化规格以及直达交互式船体线型工作室与排期档案抽屉的主操作按钮。页面依次展开：标志性交互式船体线型与水动力阻力工作室（可选船型级别——4.8m 单人峡湾小艇 / 5.4m 沿岸巡航划艇 / 6.1m 双人远航艇；选船板木材——径切西加云杉 / 西部红雪松 / 落叶松配桃花心木舷缘；选铆接工艺——手工锤铆紫铜叠板铆钉 / 胶合搭接板；同时实时绘制双视图 SVG 造船学船体舷弧线与舯剖面图以及 3–6 节航速水动力阻力曲线，联动计算干船重 kg、湿表面积 sqm 及定制船位报价，并保存至持久化在 `localStorage` 中的侧滑建造排期档案抽屉）、三幅沿岸划艇船队与木桨工艺画廊（晨雾峡湾系泊划艇、手工弧刨层压云杉桨、清漆桃花心木座板与青铜桨架）、蒸汽弯肋与紫铜叠板铆接工艺规程（`./images/copper-clinker-rivets-macro.webp` 与 `./images/boatbuilder-planes-bench.webp`），以及船厂建造排期与峡湾试航咨询区块。

- 受众：传统木船匠人、沿岸划艇工艺工作室、北欧海事设计机构以及钟情木质船体的划艇爱好者。
- 目标：致敬羽量级云杉叠板木作、手工锤铆紫铜的传世耐久与峡湾静水滑行效率，同时将划艇爱好者转化为定制船体排期预约与沿岸试航申请。
- 调性：清冽、海风拂面、具建筑感、历久弥新——薄雾北欧船坞与传统造船美学的融合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 和 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（400、500、600）、`@fontsource/dm-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 将全部品牌变量、3 种沿岸划艇船型（含 SVG 舷弧路径与 3–6 节阻力曲线）、3 种船板木材、2 种紧固工艺、3 幅船队展陈摄影以及 4 个造船工艺阶段统一保存在 `src/content.ts` 中。
  - 将全部 6 张生成摄影图下载至 `public/images/`，并通过 `./images/<file>` 引用。

## 变量
- [BRAND] — 船厂工坊名称（默认：「舷木铜铆」）。虚构的北欧叠板木质划艇船厂名称
- [BOATYARD_FJORD] — 沿岸船厂地点（默认：「奥鲁斯特与卑尔根」）。虚构的北欧沿岸造船地名
- [HERO_HEADLINE] — 首屏主标题（默认：「羽量西加云杉，实心紫铜铆就静水之舟。」）。7–10 词或简练中文的北欧木船工艺主标题
- [SKIFF_BASE] — 单人艇起售价（默认：「€16,800」）。4.8m 单人叠板木质划艇起始价格
- [BOATYARD_EMAIL] — 排期预约邮箱（默认：「loft@strakerove.example」）。虚构的木船厂邮箱
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/hand-built-wooden-skiff-atelier（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相应主题重写所有标题、段落、标签与图片说明——保持相同篇幅、调性与结构。布局、配色、字体与动效严格维持如下规范。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/hand-built-wooden-skiff-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
