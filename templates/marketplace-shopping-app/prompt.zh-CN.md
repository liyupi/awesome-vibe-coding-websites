> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 市集购物 App

请严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND]——一个面向 [AUDIENCE] 的虚构多店铺精选市集——打造一款信息密度恰当且体验精致的市集购物 Web 应用。默认内容围绕 [FEATURED_COLLECTION] 展开，传递「[TAGLINE]」的选购主张。应用包含发现式市集首页、完整的商品详情与规格选配页，以及按店铺分组的购物车。全站采用虚构的商品、独立店铺、用户评价、价格、库存与促销活动；每一个交互控件都接入共享的客户端状态。

- 受众：注重设计感、热衷在独立店铺淘选实用好物的消费者，以及希望无需后端基础设施就能直接改造使用的独立品牌主理人或小型零售团队。
- 目标：引导访客从逛店发现顺畅完成一笔清晰透明的模拟下单——搜索或筛选商品、点开商品详情、选择有货的颜色与尺码、加入多店铺购物车、领取符合条件的优惠券，并在核对模拟订单前一眼看清每一笔优惠与运费明细。
- 语气：明快、温暖、实用且具体。使用精炼的购物语言、真实可信的商品细节、透明的示例数据标注以及轻松愉悦的促销氛围，不搞制造焦虑的倒计时套路，也不声称发生真实交易。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource-variable/bricolage-grotesque (OFL)、@fontsource-variable/inter (OFL)
- 构建：`npm run build` → 在 `dist/` 目录生成静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 Vite 中配置 `base: './'` 与 `sourcemap: false`；生产构建命令必须仅向 `dist/` 输出静态文件。
  - 使用哈希路由承载首页、商品详情与购物车视图；直接访问 `#/product` 且尚未选择商品时，默认选中目录中的第一款商品。
  - 将全部商品、店铺、类目、优惠券、评价、导航标签以及依赖变量的文案统一保存在 `src/content.ts` 中；当变量值变更时，同步重写默认文案。
  - 使用 React Context 与 reducer 建立唯一的共享市集状态库，统一管理搜索关键词、当前类目、选中的商品与 SKU、已领取优惠券、购物车商品行以及瀑布流推荐批次。
  - 将已领取的优惠券与购物车行持久化至 `localStorage` 通用键名 `marketplace-shopping-state-v1`；加载时须依据当前库存校验并修正缓存数量。
  - 通过 `lucide-react` 使用 Lucide 图标，并通过所列 Fontsource 包自托管两套字体；仅导入实际用到的字重与样式。
  - 仅使用 CSS 与 Web Animations 实现过渡动效，并提供 `prefers-reduced-motion` 覆盖规则；不要额外引入动效库或第三方状态管理库。
  - 将生产构建包体控制在 20 MB 以内，图片使用相对路径，且不要将 `src/` 复制到 `dist/`。

## 变量
- [BRAND] — 市集品牌名（默认："织木集"）。一个简洁的虚构市集名称，并据此派生简洁的纯文字标志。
- [TAGLINE] — 市集主张（默认："实用好物，欣喜相逢。"）。一句原创简短标语，用于发现页头部及空状态提示。
- [AUDIENCE] — 目标消费人群（默认："热爱设计、寻觅实用家居与日常好物的挑剔买家"）。针对该人群重写推荐文案、类目说明与促销话术。
- [FEATURED_COLLECTION] — 精选企划（默认："周末好物选集"）。用于命名限时特惠与发现故事，并相应调整商品目录与区块文案。
- [CURRENCY] — 展示币种（默认："USD"）。所有价格均通过 `Intl.NumberFormat` 格式化，全部金额计算一律使用整数最小货币单位（分）。
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/marketplace-shopping-app（默认：保留；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。若你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签及配图说明；布局、色彩、字体与动效保持不变。
将全部文案、图片路径与链接集中存放在同一内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/marketplace-shopping-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
