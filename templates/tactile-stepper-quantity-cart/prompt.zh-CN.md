> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 触感滚轮步进数量购物卡

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色暖石纸画布（#F4F2ED）之上，全屏零常驻页头、零导航栏、零商城顶栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚精致的触感电商单品与结算摘要卡片：包含一枚原创定制矢量器物徽标、可点击的规格/釉面胶囊（「Small」「Studio」「Grand」）、顺滑纵向滚动里程表式数量步进器（`− / 2 / +`）、可折叠内联优惠码胶囊（输入或点选 `[PROMO_CODE]` 平滑生效 `-20%` 折扣）、实时滚动更新的小计与总价数字，以及手势解锁的实体机械按压咔嗒 Web Audio 音效。音频静音开关、Controls 参数弹层（预应用 CRAFT20 开关、数量预设与重置购物车）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 打造触感迷你购物车与结算摘要卡片的器物直营品牌、设计驱动电商团队与前端工程师。
- 核心目标：在温暖纯粹的 `#F4F2ED` 暖石纸舞台中央呈现一枚典藏触感数量购物卡，让点选 Small/Studio/Grand 规格、拨动纵向滚轮里程表步进器（− / 2 / +）与展开使用 CRAFT20 优惠码都拥有清脆真实的机械手感与丝滑数值更新。
- 整体调性：暖石纸极简美学、实体手作器物触感、克制编排留白与精密机械感。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/newsreader (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/newsreader`（400, 500, 600）、`@fontsource/inter`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500, 600）；零外部 CDN 链接。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/cart.ts`、`src/lib/mechanicalAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/StudioObjectBadgeSvg.tsx`、`src/components/OdometerNumber.tsx`、`src/components/QuantityCartCard.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台画布严格保持纯均匀实色 `#F4F2ED`，严禁出现覆盖视口边缘的纸纹噪点层、径向渐变或暗角边界。
  - 将 `StudioObjectBadgeSvg.tsx` 绘制为 100% 原创定制内联 SVG 器物插画，嵌于 72px×72px 圆角 16px 的暖凹嵌石质展格（`#EFECE4` 边框 `#E2DDD2`）内：呈现一只建筑感竖棱哑光粗陶手冲壶，带细腻暖陶高光、克制赤陶口沿环与柔和桌面接触阴影——切换「Small」「Studio」「Grand」时平缓缩放比例（`0.90x` / `1.00x` / `1.08x`）并微调釉面色温。
  - 在 `src/content.ts` 中定义 3 枚可点击规格/釉面胶囊：(1)「Small」（单价 68，说明「240 ml · 粉白哑釉」）、(2)「Studio」（默认激活——单价 94，说明「480 ml · 石灰岩釉」）、(3)「Grand」（单价 128，说明「820 ml · 烟熏石陶」）。点击任意胶囊利落落入浓焙炭黑激活态（`#1D1B18` 填充、`#FCFBF8` 文字），同步平滑刷新小计与总价。
  - 将 `OdometerNumber.tsx` 打造为真正的纵向滚动机械数字里程表，同时驱动中央数量步进器（`− / 2 / +`，初始数量为 2，范围 1–99）以及实时动态小计与总价金额数字！每位数字均在 `overflow-hidden` 遮罩列内渲染完整 0–9 纵向数字带，以 `cubic-bezier(0.22, 1, 0.36, 1)`（260ms）沿 `translateY` 平滑上下滚动，带来精密机械计数器般的真实体感（在 `prefers-reduced-motion` 下干净即时切换）。
  - 雕琢触感数量步进胶囊（`− / 2 / +`）：凹嵌 `#F2EFE8` 边框 `#DDD7CB` 胶囊内左右配 34px–36px 圆形触感按压键（含 `translate-y-[1px]` 与 `scale(0.95)` 实体按压阻尼）夹持纵向滚轮读数，具 `min=1` 边界反馈并支持键盘 `+`/`−` 快捷键。
  - 在数量行下方优雅实现可折叠内联优惠码胶囊：默认呈简洁静息行（「使用优惠码」配可一键展开并预填的「[PROMO_CODE]」微芯片）。点击后平滑展开内联横向输入托盘（等宽输入框占位「输入 CRAFT20」+「应用」按钮）；提交 `[PROMO_CODE]`（不区分大小写 `CRAFT20`）后原地平滑变形为植物鼠尾草绿省额徽章（`CRAFT20 · 已享 −20%` 配清除 `×` 键），展开绿色 −20% 优惠明细行并丝滑滚动更新总价；输入无效码时以赤陶轻提示（「试试 CRAFT20 享 8 折」）并轻柔抖动。
  - 在卡片底部排布利落的结算摘要区：等宽小计、生效后的 −20% 优惠减免行、工作室礼盒包装行（「已含」）、细分隔线、配纵向滚轮 `OdometerNumber` 的大号编排总价，以及炭黑触感「确认订单」按钮——点击后原地切换为克制的「订单摘要已预留」确认态，不离开当前舞台也不提交外部后端。
  - 在 `src/lib/mechanicalAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次交互手势解锁）：模拟柔和真实的物理机械开关声——加减步进键触发清脆 18ms 滤波木质/黄铜段落咔嗒声（加号略清亮、减号略沉稳），切换 Small/Studio/Grand 触发柔和陶石轻叩，展开优惠码托盘伴随轻微纸页掀开滴答，应用 CRAFT20 或确认订单奏响温润双音提示音。
  - 确保 `QuantityCartCard.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉一键复制导出干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构手作器物工坊品牌（默认：「织窑器物」）。展示在商品名称上方的虚构陶瓷或建筑家居工作室名。
- [PRODUCT_NAME] — 工作室器物名称（默认：「竖棱粗陶手冲壶」）。位于定制矢量器物徽标旁的编排衬线商品名。
- [FINISH_SUBTITLE] — 默认材质工艺说明（默认：「手工注浆哑光粗陶」）。展示于商品名称下方的简洁触感工艺短注。
- [PROMO_CODE] — 8 折优惠码口令（默认：「CRAFT20」）。输入后平滑生效 −20% 购物车折扣的大写优惠码。
- [CURRENCY_SYMBOL] — 价格货币前缀（默认：「$」）。显示在单价、小计、优惠与总价前的单一货币符号。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/tactile-stepper-quantity-cart（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

## 设计规范
### 色彩
- 暖石纸画布 `#F4F2ED` — 默认 100dvh 均匀纯色画廊舞台画布
- 雪花石膏卡面 `#FCFBF8` — 居中触感结算卡片外壳与角落控制胶囊
- 凹嵌陶土展槽 `#EFECE4` — 矢量器物徽标格、步进器轨道与未选中规格胶囊
- 压纹纸极细边线 `#E1DBD0` — 1px 卡片外框、分隔细线与优惠码输入框描边
- 浓焙炭黑主墨 `#1C1917` — 商品主标题、激活规格填充、滚轮数字与主按钮（对比度 >15:1）
- 暖褐次级墨 `#6B645A` — 工坊眉标、釉面说明、小计标签与优惠码引导（对比度 >5.4:1）
- 窑烧赤陶点缀 `#B55D3C` — 定制矢量器物釉面高光、微点缀与轻柔校验提示
- 植物鼠尾草绿 `#2E6F52` — 已生效 CRAFT20 折扣胶囊、−20% 省额行与订单确认对勾

### 字体排版
- 商品主标题与编排结算总价强调：Newsreader (OFL)，字重 400/500/600
- 规格/釉面胶囊、优惠码标签、摘要行、CTA 与 Controls 界面：Inter (OFL)，字重 400/500/600
- 纵向滚轮数字、CRAFT20 码芯片、金额数值与 TSX 代码：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距规范：全屏 100dvh 居中弹性画廊舞台，居中呈现一枚紧凑触感结算购物卡（宽 `clamp(360px, 34vw, 456px)`，内边距 22px–24px）于充裕的 `#F4F2ED` 暖石纸留白之中。清晰 16px–18px 垂直节律依次串联定制矢量器物头部、可点击规格胶囊、纵向滚轮步进器行、可折叠优惠码胶囊与动态结算底栏，所有交互键触控热区 ≥40px；390×844 手机端宽 `calc(100vw - 24px)`、0px 水平溢出；右下角控制胶囊严格固定于距边 16px（`bottom-4 right-4`）。
- 圆角规范：暖雪花石膏外壳 24px 圆角配 1px 压纹纸边线与柔和画廊阴影；矢量器物展格 16px 圆角；展开后的优惠码内联托盘 12px 圆角；规格胶囊、圆形步进键、滚轮胶囊、CRAFT20 激活折扣胶囊、主按钮与右下角控制胶囊均为 9999px 全圆角。
- 动效：纵向滚轮里程表步进器：260ms `cubic-bezier(0.22, 1, 0.36, 1)` 逐位纵向数字带平滑滚动，同步驱动数量（− / 2 / +）与货币总额且零宽度跳动。
- 动效：实体机械按压阻尼：120ms `scale(0.95)` 叠加 1px 下沉回弹作用于步进按键与 Small/Studio/Grand 规格胶囊，同步响起 Web Audio 合成机械咔嗒声。
- 动效：可折叠优惠码托盘：240ms 平滑高度与透明度内联展开 CRAFT20 输入框，应用后无缝变形为植物鼠尾草绿 −20% 徽章。
- 动效：器物徽标比例响应：280ms 丝滑缩放与釉面色温过渡，直观呼应所选尺寸规格。
- 动效：减弱动态兼容：遵循 `prefers-reduced-motion: reduce`，滚轮与优惠码状态清爽即时更新无持续动画。
- 视觉素材：100% 纯代码原创内联 SVG 工作室粗陶器物徽标与利落 Lucide 矢量图标——零外部图片或 CDN 资源。

## 页面与区块
### [BRAND] — 触感滚轮步进数量购物卡 (`index.html`)
1. **暖石纸纯净画廊舞台** — 全视口均匀纯色暖石纸画布（`#F4F2ED`），零常驻导航栏、零商城页头、零营销首屏文案、零侧边栏、零页脚、零 VibeFather 署名文字，正中聚焦呈现唯一的触感滚轮步进数量购物卡。
   布局：`min-h-[100dvh] w-full bg-[#F4F2ED] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative`。
   动效：静止均匀纯色 `#F4F2ED` 画布，边缘零大范围渐变或纹理边框。
2. **定制矢量器物头部与规格/釉面胶囊选择器** — 居中 `#FCFBF8` 雪花石膏卡片上部，左侧 `#EFECE4` 凹嵌方格内展示原创内联 SVG 粗陶器物徽标，右侧排布「[BRAND]」、Newsreader 衬线「[PRODUCT_NAME]」、「[FINISH_SUBTITLE]」与实时单价；下方为 3 枚可点击规格/釉面胶囊（「Small」「Studio」「Grand」）配简洁容量标注与浓焙炭黑激活态。
   布局：`flex flex-col gap-4`；头部 `flex items-center gap-3.5`；规格组 `grid grid-cols-3 gap-2`。
   动效：280ms SVG 器物缩放与釉色切换，以及 140ms 触感规格胶囊吸附。
3. **纵向滚轮里程表步进器与可折叠优惠码胶囊** — 中段触感行左侧为「数量」标签，右侧为由真实纵向滚动数字带驱动的机械步进胶囊（`− / 2 / +`）；其下衔接可折叠内联优惠码胶囊（「有优惠码？」配快捷填充芯片 `[PROMO_CODE]`），点击平滑展开内联输入框与「应用」按钮，提交 `[PROMO_CODE]` 即刻切换为鼠尾草绿 −20% 优惠胶囊。
   布局：`mt-4 pt-4 border-t border-[#E1DBD0] flex flex-col gap-3.5`。
   动效：260ms 纵向滚轮数字滚动、120ms 物理机械按压咔嗒与 240ms 优惠码托盘展开及 −20% 徽章变身。
4. **实时动态小计、优惠明细与确认底栏** — 底部结算摘要区清晰呈现实时动态小计、生效后的鼠尾草绿 −20% CRAFT20 折扣行、工作室包装说明、加粗滚轮 `OdometerNumber` 总价，以及浓焙炭黑「确认订单」胶囊按钮，点击原地丝滑切入克制确认态。
   布局：`mt-4 pt-4 border-t border-[#E1DBD0] flex flex-col gap-2.5`。
   动效：260ms 小计、折扣与总价同步滚轮数字滚动及利落订单确认反馈。
5. **右下角舞台控制胶囊、参数弹层与可复制 TSX 抽屉（`data-vf-stage-chrome`）** — 严格固定于 `fixed bottom-4 right-4`（距边 16px），外层 `fixed` 容器必须携带精确 HTML 属性 `data-vf-stage-chrome`。默认折叠为一枚极简雪花石膏胶囊（高 38px，边框 `#E1DBD0`，`bg-[#FCFBF8]/95 backdrop-blur-md`），包含三个触发器：音频静音/开启（Volume2/VolumeX）、「Controls」（SlidersHorizontal）与「Code」（Code2）。点击「Controls」打开精致暖石弹层，支持一键开关「预应用 CRAFT20」、快速切换数量预设（「Qty 1」「Qty 2」「Qty 10」）与「重置购物车」；点击「Code」从右侧滑出代码抽屉，展示干净独立、一键可复制的 shadcn/Tailwind + React TypeScript 组件代码（`QuantityCartCard.tsx`）。
   布局：外层包装含 `data-vf-stage-chrome` 且 `fixed bottom-4 right-4 z-30`；Controls 弹层 `fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]`；Code 抽屉 `fixed inset-y-0 right-0 w-full max-w-[540px] z-50`。
   动效：180ms 弹层缩放淡入与 240ms 右侧代码抽屉滑入，支持 Escape 与点击外部关闭。

## 素材
- icon：通过 npm 安装 `lucide-react`（ISC 协议）提供步进控制、优惠标签、订单确认与角落控制栏图标（Minus、Plus、Tag、Sparkles、Check、ShoppingBag、SlidersHorizontal、Volume2、VolumeX、Code2、Copy、RotateCcw、X）。
- font：在 `src/main.tsx` 中通过 `@fontsource/newsreader`（OFL-1.1）、`@fontsource/inter`（OFL-1.1）与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管字体，零外部字体请求。

## 禁忌事项
- 严禁省略右下角悬浮控制栏外层 `fixed` 容器（`fixed bottom-4 right-4`）上的精确 HTML 属性 `data-vf-stage-chrome`。
- 严禁在居中数量购物卡片之外渲染任何常驻顶部导航栏、电商商城页头、营销首屏文案、侧边栏或页面页脚。
- 严禁在 `#F4F2ED` 暖石纸舞台边缘绘制全屏径向渐变、触边噪点边界或暗色暗角；视口外围必须严格保持均匀纯色 `#F4F2ED`。
- 严禁在在线界面中渲染任何「VibeFather」或「Template by VibeFather」署名文字、徽章或链接——本纯净舞台独立组件不渲染 [CREDIT]。
- 严禁在配送或收据文案中显示任何公历年份（如 2024、2025、2026）或绝对送达日期。
- 严禁在器物徽标中绘制具有辨识度的商用硬件或品牌产品轮廓，必须原创绘制竖棱粗陶手冲壶。
- 严禁发起任何外部网络请求、加载外部商品照片或 CDN 字体或外部音频文件；须用内联 SVG 绘制器物徽标、手势解锁 Web Audio API 合成机械咔嗒声，本地打包字体，Vite 须配置 `base: './'` 与 `build.sourcemap: false`。
- 严禁出现数字列宽跳动，或在 390×844 手机端及 1440×900 桌面端产生水平溢出。
- 严禁在 `QuantityCartCard.tsx` 或导出的一键复制 TSX 代码中导入任何演示外框组件。

---
— Prompt by VibeFather · https://vibefather.ai/t/tactile-stepper-quantity-cart · CC BY-NC 4.0（非商业用途；商用需 VibeFather Pro 授权）· 申诉移除：https://vibefather.ai/takedown
