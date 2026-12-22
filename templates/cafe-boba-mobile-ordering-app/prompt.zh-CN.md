> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 咖啡与波霸茶饮移动点单应用

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
一款真正全宽响应式的移动优先精品咖啡与手作波霸茶饮到店自提点单 PWA 应用，品牌名为 [BRAND]（位于「[STORE_LOCATION]」），重点推介当季招牌饮品「[HERO_DRINK]」及「[LOYALTY_CLUB]」。移动端配备简洁的 4 标签底部导航栏（点单、积分礼遇、订单、我的）；桌面端采用清爽顶栏 + 宽敞菜单网格 + 粘性右侧购物袋与实时排队进度栏（绝不使用虚假手机外框）。视觉上以 6 张风格统一的影棚级饮品与烘焙摄影作品为锚点（每张照片在菜单中各自独立使用，绝不相邻重复！）。核心功能包括：分类快速跳转胶囊、互动式饮品客制化底部抽屉/弹窗（杯型、冰/热、冰度、甜度百分比、换奶选项、小料加选，并实时汇总价格）、互动式 8 枚印章会员集点卡、基于 localStorage 持久化的购物袋与模拟结算，以及动态实时自提取餐号牌界面（「#A-204 · 制作中 -> 可取餐」）。

- 目标受众：精品咖啡馆、抹茶茶室、手作波霸茶饮品牌、餐饮科技开发者以及打造移动自提点单应用的体验设计师。
- 核心目标：交付一款令人垂涎且触感温润的移动自提点单 PWA 起始模板，开箱即带真实的饮品客制化加价逻辑与实时取餐进度追踪。
- 品牌基调：温暖的匠心咖啡馆待客之道、利落清透的现代秩序、令人食欲大开的影棚精修质感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 Vite 配置中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/plus-jakarta-sans (600, 700, 800)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 从「素材」部分将全部 6 张风格统一的饮品与烘焙 webp 照片下载至 public/assets/，并严格通过相对路径 ./assets/<file> 加载。
  - 在 src/content.ts 中存储 6 款独立实拍招牌菜单单品、客制化选项及加价规则、会员集点奖励以及 2 条预置历史订单；预先在购物袋中放入 1 件可客制化饮品，并提供保存在 localStorage 中的实时自提取餐示例号牌。

## 变量
- [BRAND] — 咖啡馆与茶饮店名称（默认值：「云岚茶咖」）。原创精品咖啡/波霸茶饮品牌名
- [STORE_LOCATION] — 自提门店与预计取餐时间（默认值：「安福路店 · 约 4 分钟可取」）。精炼的门店自提副标题
- [HERO_DRINK] — 当季招牌饮品（默认值：「宇治抹茶燕麦云顶」）。主推招牌饮品名称
- [LOYALTY_CLUB] — 会员集点计划名称（默认值：「茶豆集章礼遇卡」）。8 枚印章积分俱乐部名称
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/cafe-boba-mobile-ordering-app（默认：保留；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。若你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签和图像文案。布局、色彩、字体排版与动效保持原样不变。
将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块分键管理，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/cafe-boba-mobile-ordering-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
