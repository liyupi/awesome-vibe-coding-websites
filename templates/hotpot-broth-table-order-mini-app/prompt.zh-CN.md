> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 火锅锅底定制与桌边点餐小程序

请严格按照下方说明构建本网站。将 [VARIABLES] 替换为你自己的内容值，其余设计、交互与工程规范全部保持不变。

## 简介
为位于 [CITY] 的精品新中式火锅馆 [BRAND] 打造一款富有触感与暖纸质感、移动优先的桌边点餐与实时涮煮伴侣 Web 应用。入座 [TABLE_LABEL] 的食客可在应用内自由定制鸳鸯双拼锅或四宫格锅底（主打招牌锅底 [SIGNATURE_BROTH]），浏览分门别类的新鲜涮菜并一键启动单品涮煮倒计时与轻柔 Web Audio 提示音，自助调配专属蘸料配方，并完成多人同桌点单、按席位分账结账与完整的 localStorage 本地持久化。

- 目标受众：在餐桌旁通过手机协同点单的火锅食客，以及在平板或桌面端浏览菜单、管理桌台账单的东道主与聚餐小团体。
- 核心目标：从选锅底、挑鲜菜、精准掌控每一口食材的涮煮秒数，到饭后按人头或按菜品清晰分账，让围炉共餐的每一步都直观、顺手且充满仪式感。
- 整体调性：温暖、杂志感、讲究器物工艺的新中式待客之道——以素雅陶土触感承托鲜活诱人的味觉细节，摒弃嘈杂的快餐式信息堆砌。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化与工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态资源在任意子路径下都能正确加载。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/cormorant-garamond`（字重 500、600、700）、`@fontsource/plus-jakarta-sans`（字重 400、500、600、700）与 `@fontsource/jetbrains-mono`（字重 400、500、600）。
  - 在 `tailwind.config.ts` 与 `src/index.css` 中注册自定义色板变量（paper、stoneware、walnut、smoked、cinnabar、saffron、celadon、hairline）与细腻弹簧动效，同时完整遵循 `@media (prefers-reduced-motion: reduce)`。
  - 将全部门店文案、锅底配置、食材目录、蘸料配方、预设涮煮时长与初始桌台食客状态集中存放在单一清晰的 `src/content.ts` 文件中，并由模板变量驱动。
  - 在 `src/lib/audio.ts` 中实现零外部依赖的 Web Audio API 音效模块：仅在首次用户手势后惰性初始化，纯代码合成温润的瓷器轻触滴答声与轻柔的颂钵完成提示音，并严格响应持久化的静音/开启切换开关。
  - 以品牌 slug 派生的键名，在 `localStorage` 中持久化锅底方案、当前同桌食客名单、购物车菜品、已下单厨师波次、自定义蘸料配方、运行中的涮煮计时器、小费比例与静音状态，并提供一键「重置演示桌台」操作。

## 变量
- [BRAND] — 餐厅品牌名称（默认：「炉火清汤」）。印章徽标、顶部栏与小票抬头中使用的虚构精品火锅馆名称。
- [CITY] — 餐厅所在城市（默认：「成都」）。展示于餐堂副标题及厨房小票抬头。
- [TABLE_LABEL] — 当前桌号与包间标签（默认：「08号 · 庭院雅座」）。展示于吸顶桌台状态条与桌台账单。
- [SIGNATURE_BROTH] — 镇店招牌麻辣锅底名称（默认：「川味牛油麻辣锅」）。鸳鸯/四宫格锅底 A 槽位默认主打的朱砂红油锅名称。
- [CURRENCY_SYMBOL] — 货币符号（默认：「¥」）。所有菜品价格、锅底费、调料台费及分账金额前缀。
- [CREDIT] — 在页脚保留一枚精巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/hotpot-broth-table-order-mini-app（默认：开启；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与配图描述；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，确保后续替换内容时无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/hotpot-broth-table-order-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
