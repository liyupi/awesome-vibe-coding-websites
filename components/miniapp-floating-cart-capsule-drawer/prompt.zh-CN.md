> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 小程序悬浮购物车胶囊抽屉组件

严格按照以下规范构建此页面。将其中的 [VARIABLES] 替换为你的目标值，其余结构、视觉与动效保持不变。

## 简介
一个纯净零多余装饰（Zero-Chrome）的独立 UI 组件展示舞台，在暖雪花石膏色（#F6F3EC）背景中央呈现 [BRAND] 小程序悬浮购物车胶囊抽屉组件。在精致的高对比度曜石黑购物胶囊（#171513）上方，悬浮着 3 枚具有触感反馈的快捷加购迷你商品芯片；点击任意芯片即可触发平滑的二次贝塞尔抛物线圆点飞入动画，精准落入购物袋徽章中。曜石黑胶囊内置面向 [FREE_DELIVERY_THRESHOLD] 门槛的满额免运费进度条、带弹性跳动的商品计数角标、垂直滚动的等宽数字价格里程表，以及柑橘金（#F4B426）[CHECKOUT_CTA] 胶囊按钮。点击胶囊主体会向上平滑展开一张暖白瓷可滚动商品步进抽屉，支持数量增减、空袋恢复、内联模拟下单确认态，以及可选的 Web Audio 程序化微点击音效。所有演示控制项、TSX 代码导出以及可选署名链接均严格收纳于固定在右下角（fixed bottom-4 right-4）且带有 data-vf-stage-chrome 属性的紧凑浮动药丸内。

- 受众：移动端电商前端工程师、产品设计师与小程序开发团队，用于打造高触感加购物理动效、滚动价格计数器与可展开结算抽屉。
- 目标：交付一个开箱即可交互的博物馆级悬浮购物车胶囊与可展开步进抽屉原语，具备真实的抛物线轨迹物理、滚动价格里程表、免运门槛进度条以及可直接复制的 React + Tailwind TSX 代码。
- 语气：温暖人文触感极简主义——沉静的暖雪花石膏纸感画布、利落的曜石黑体量，以及富有亲和力的柑橘金行动高亮。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保静态 CDN 子路径部署干净可用且不含 source map。
  - 在 src/main.tsx 中本地引入 @fontsource-variable/plus-jakarta-sans 与 @fontsource/jetbrains-mono；在 Tailwind 中配置 fontFamily 的 sans 与 mono，并对价格里程表与数量计数器启用 font-variant-numeric: tabular-nums。
  - 将 [BRAND]、[SHOP_CATEGORY]、[FREE_DELIVERY_THRESHOLD]、[CHECKOUT_CTA]、3 款快捷加购迷你商品数据（名称、风味短标签、单价、原创几何 SVG 餐点图标键、柔和色调）、初始预填购物车数量、主题强调色预设以及可复制 TSX 代码模板集中存放在 src/content.ts 中。
  - 在 src/lib/audio.ts 中实现轻量级 Web Audio 程序化音频合成器（在首次用户手势后延迟解锁 AudioContext），生成轻柔木质弹出启动音、清脆入袋落点滴答声、温和步进点击声、柔和双音符免运达成提示音与温暖结算和弦。
  - 通过 requestAnimationFrame 实现抛物线圆点飞入动画：实时计算被点击的快捷加购芯片按钮中心到购物袋徽章中心的 DOM 边界坐标，并结合抬高控制点绘制二次贝塞尔曲线，保证在 1440px 桌面端与 390px 移动端均以 60fps 顺滑飞行。
  - 将页面 `<title>` 设为 '[BRAND] — 小程序悬浮购物车胶囊抽屉组件'，并在 index.html 中内置曜石黑与柑橘金购物袋内联 SVG 站点图标。

## 变量
- [BRAND] — 虚构手作小店品牌名（默认：「藏红花手作烤炉」）。用于页面标题、无障碍 aria 标签、抽屉副标题与导出 TSX 代码中的虚构烘焙馆、咖啡馆或轻食小店名称。
- [SHOP_CATEGORY] — 简短品类标签（默认：「手作烘焙 · 冷萃茶饮」）。静谧显示在展开后购物车抽屉顶部的 2–4 字品类说明。
- [FREE_DELIVERY_THRESHOLD] — 免运费门槛金额（默认：「20」）。控制实时免运费进度条与解锁状态的数值门槛（例如 20）。
- [CHECKOUT_CTA] — 主结算按钮文案（默认：「去结算」）。位于曜石黑购物胶囊右侧柑橘金药丸按钮内的简短行动文案。
- [CREDIT] — 保留指向 https://vibefather.ai/t/miniapp-floating-cart-capsule-drawer 的轻巧 "Template by VibeFather" 署名链接（默认：是；删除此行即可移除）。

下文「页面与区块」中的文案基于默认值编写。若你的变量取值不同，请按相同长度、语气与结构重写每一处标题、标签与商品示例；布局、配色、字体与动效保持原规范不变。
将全部文案、示例商品数据与链接统一存放在单个内容文件（如 `src/content.ts`）中并按区块索引，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/miniapp-floating-cart-capsule-drawer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
