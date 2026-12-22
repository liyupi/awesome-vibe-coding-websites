> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 在线生鲜配送商店

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一座清爽实用的在线生鲜配送商店：按货架分区浏览与关键词搜索、带数量步进器的快速加购、配送时段选择器、缺货替代偏好、一键将全套食材加入购物篮的食谱页、历史订单一键再来一单，以及带实时总价与免运费进度条的购物篮。商品摄影出自同一组明亮纯白棚拍，不含任何品牌标签。纯白底色搭配鲜叶绿 `#2DB34A`、番茄红 `#FF5A3C` 与香蕉黄 `#FFE066`。

- 目标受众：提供本地配送的独立生鲜杂货铺与农场直供店，以及需要构建生鲜电商界面的开发者。
- 目标：快速装满购物篮、挑选配送时段并提交示例订单，或回访一键复购历史订单。
- 语气风格：明快而务实：商品名简短直观、标价清晰，摒弃大卖场式浮夸口号。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource/baloo-2 (OFL-1.1)、@fontsource/nunito (OFL-1.1)、@fontsource/dm-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置说明：
  - `vite.config.ts`：`base: './'`，`build.sourcemap: false`，不将 `src/` 中任何文件复制到 `dist/`。
  - `tailwind.config.js`：扩展配色 `leaf #2DB34A`、`leafDark #187A2E`、`tomato #FF5A3C`、`tomatoDark #D93A1E`、`banana #FFE066`、`white #FFFFFF`、`cream #FAFAF7`、`ink #1B2420`、`muted #56635C`、`line #E6EAE6`；`fontFamily` 设为 `display: 'Baloo 2'`、`sans: 'Nunito'`、`mono: 'DM Mono'`。
  - 商品图格从五张 3 × 3 商品拼图中精准裁取单格：`src/components/ProductTile.tsx` 接收图片文件名与格子坐标（`col` 与 `row` 取值 0 至 2），渲染正方形 `div`，设置 `background-image`、`background-size: 300% 300%` 以及 `background-position: (col × 50)% (row × 50)%`。
  - 轻量哈希路由读取 `location.hash`：`#/`（商店）、`#/recipes`（食谱）、`#/basket`（购物篮）、`#/orders`（历史订单）；切换路由时自动滚动回顶部。不引入第三方路由库。
  - `src/data/seed.ts` 存放 45 件商品、货架分区、食谱、配送时段与两笔历史订单；`src/store/useShop.ts` 使用 reducer 管理购物篮、配送时段、缺货替代偏好、下单与复购，以 `[BRAND_SLUG]-basket`、`-orders` 与 `-prefs` 为键名持久化至 `localStorage`（其中 `[BRAND_SLUG]` 为 `[BRAND]` 转小写并用连字符连接的形式）。
  - 配送日期依据当前时钟依次标记为「今天」、「明天」及随后五个星期名称；各时段运费与余量状态来自初始数据。
  - 全部文案、货架名、搜索提示与表单标签均集中在 `src/content.ts`，组件绝不硬编码文案。

## 变量
- [BRAND] — 商店名称（默认：「绿巷鲜选」）
- [CITY] — 配送城镇（默认：「枫木镇」）
- [FREE_DELIVERY] — 免运费门槛金额（默认：「$40」）
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/online-grocery-delivery-store（默认：保留；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与画面内容——保持相近的篇幅、语气与结构。布局、配色、字体与动效保持原样不变。
将所有文案、图片路径与链接集中保存在一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/online-grocery-delivery-store?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
