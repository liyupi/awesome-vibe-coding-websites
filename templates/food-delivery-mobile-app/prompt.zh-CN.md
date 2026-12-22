> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 外卖送餐移动应用

请严格按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的内容；其余所有细节保持不变。

## 简介
面向 [NEIGHBORHOOD] 打造的一款移动优先响应式社区外卖与自提点餐 PWA（[BRAND]）。移动端（<768px）提供底部标签栏（探索、搜索、订单、我的）、上滑菜品定制面板与悬浮购物车胶囊；桌面端自动扩展为侧边导航 + 多列餐厅网格 + 粘性右侧购物车栏。严禁使用虚假手机边框。

- 目标受众：使用手机或电脑点购周边美食的本地食客，以及希望推出自有品牌点餐应用的独立餐饮聚合平台。
- 目标：打造流畅诱人的端到端订餐体验，涵盖菜系浏览、菜品客制化、优惠码结账以及动态骑手地图追踪。
- 语气与氛围：温暖诱人、贴近邻里、高效利落且信息清晰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL)、@fontsource/plus-jakarta-sans (OFL)、@fontsource/ibm-plex-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入 @fontsource/fraunces (600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/ibm-plex-mono (400, 500, 600)。
  - 将「素材」中列出的全部 6 张风格统一的美食 WebP 图片下载至 public/images/，并通过 ./images/... 相对路径引用。
  - 将所有虚构社区厨房、菜单菜品、客制化加料项以及预置的历史/进行中订单统一存放在 src/data/marketplace.ts；购物车、收藏、优惠码状态与订单数据持久化至 localStorage。
  - 严禁将界面套在虚假手机外框中；采用真正的响应式布局（<768px 为移动端底部标签栏 + 底部面板；>=1024px 为桌面端导航 + 多列浏览 + 粘性右侧购物车栏）。

## 变量
- [BRAND] — 平台应用名称（默认值："番红花速达"）。虚构本地外卖点餐 PWA 名称
- [NEIGHBORHOOD] — 配送地址 / 商圈（默认值："枫林街区 · 雪松路 218 号"）。虚构配送地址顶栏文案
- [PROMO_CODE] — 可用模拟优惠码（默认值："WELCOME5"）。在购物车抽屉中输入可减免 ¥15
- [USER_NAME] — 食客账号昵称（默认值："林远航"）。虚构个人账户用户名
- [DELIVERY_FEE] — 标准配送费（默认值："¥5.50"）。展示于餐厅卡片与购物车结算明细
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/food-delivery-mobile-app（默认值：yes；删除此行即可移除）

以下「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写每一处标题、段落、标签与画面文案。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/food-delivery-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
