> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 定制皮具马具旅行箱工坊

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余部分保持不变。

## 简介
为位于 [ATELIER_CITY] 的虚构欧洲植鞣马具革与定制旅行箱工坊 [BRAND] 打造的传世级 DTC 旗舰官网。首屏铺展明暗对比浓郁的棚拍微距画面——手工马鞍针缝制的干邑色马具革旅行箱包角与实心砂铸黄铜扣件（`./images/hero-bridle-trunk.webp`），左侧施以沉稳浓缩褐阴影，衬托 Fraunces 展示体、每英寸针距工艺参数，以及直达「植鞣革包浆养色时间轴」与「定制旅行箱选配台」的主入口。页面顺次展开招牌交互式植鞣革包浆养色时间轴滑块（可在「第 0 年 新裁生皮 → 第 1 年 沐光蜜色 → 第 5 年 旅途琥珀 → 第 10 年 温润栗褐」间连续拖动，涵盖原色植鞣牛皮、干邑马具革、深哈瓦那褐 3 种皮革，实时联动皮革色卡渐变、表面光泽度、折痕包浆笔记与牛脂/蜂蜡养护周期，右侧并置手工卷皮实拍图 `./images/rolled-leather-hides.webp`）、可定制马具与旅行箱目录（内置皮色选择器、五金表面切换「无漆实心黄铜 / 拉丝钯金」，以及实时 3 字母压纹盲印行李牌预览，一键加入持久化在 `localStorage` 的侧滑工坊定制袋）、三幕工作台工艺长文（双针蜡麻线马鞍针法、锻造斩齿与菱锥、橡木树皮坑鞣工艺），以及私人石灰岩沙龙量身预约区块。

- 目标受众：定制皮具工坊、手工马具匠人、奢华旅行箱工作室与注重传世触感的 DTC 品牌。
- 核心目标：传递跨越世代的坚韧耐用性、植鞣革包浆养成魅力与一丝不苟的手工双针缝制，并将藏家转化为定制旅行箱与皮具订单。
- 语调风格：传世气韵、触感饱满、克制内敛、工艺深厚——欧洲传统马具工作台与建筑沙龙的交融。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 目录生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（400、500、600、700）、`@fontsource/dm-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 在 `src/content.ts` 中集中维护所有品牌变量、3 种皮革的 10 年包浆色阶节点、5 件定制皮具作品、五金表面选项与终身免费重缝规格。
  - 将全部 6 张生成的摄影图下载至 `public/images/`，并通过 `./images/<file>` 路径引用。

## 变量
- [BRAND] — 马具工坊名称（默认：「瓦伦纳皮具世家」）。虚构的欧洲定制皮具马具与旅行箱工坊名
- [ATELIER_CITY] — 工坊城市（默认：「里昂与佛罗伦萨」）。虚构的欧洲马具制革城市
- [HERO_HEADLINE] — 首屏主标题（默认：「橡木树皮植鞣马具革，恪守双针手工马鞍缝制。」）。精炼的传世手作展示主标题
- [TRUNK_PRICE] — 旗舰周末旅行箱起订价（默认：「€3,850」）。定制周末旅行箱起订参考价
- [SALON_EMAIL] — 定制沙龙邮箱（默认：「salon@maisonvarenne.example」）。虚构的私人定制垂询邮箱
- [CREDIT] — 在页脚保留一处小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/bespoke-leather-saddlery-trunk-atelier（默认：yes；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。如果你的变量值不同，请相应重写每一处标题、段落、标签与图片说明——保持相同的篇幅、语调与结构。布局、配色、字体与动效须严格按规范执行。
请将所有文案、图片路径与链接集中在同一份内容文件中（例如 `src/content.ts`），并按区块作为键值组织，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/bespoke-leather-saddlery-trunk-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
