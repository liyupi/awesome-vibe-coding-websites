> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 鲜花花束同城速递小程序

严格按照以下规范构建本网站。请将 [VARIABLES] 替换为你自己的内容值，其余所有设计、布局与交互细节保持不变。

## 简介
面向位于 [ATELIER_DISTRICT] 的 [BRAND] 打造的移动优先当日匠心花束定制、手写贺卡工坊与冷链鲜花速递小程序。在移动端视口（<=640px）下以全屏贴边原生小程序形态呈现，零横向溢出；在桌面端（>640px）下以温润雪花石膏建筑感移动视口框架居中展示，并在右侧搭配实时场景切换展示台。

- 目标受众：追求花材自由配比、温润手写贺卡仪式感、透明 2 小时达时效与冷链派送追踪的礼赠消费者、审美型买手及精品花艺工坊主理人。
- 核心目标：让顾客实时组合花材、包装纸与丝带并在画布中即刻预览花束成品、撰写带火漆印章的手写贺卡、选择 2 小时同城速递时段、通过上滑抽屉完成极速下单，并在持久化至 localStorage 的冷链轨迹中追踪派送。
- 视觉气质：雕塑感、纸张触感温润、沐浴晨光、富有诗意且低调奢华——宛如一间亚麻精装植物版画花房化身为掌心礼赠仪式。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 配置要点：
  - 在 vite.config.ts 中设置 `base: './'` 与 `build.sourcemap: false`，确保所有静态资源走相对路径且不生成 Source Map。
  - 在 src/main.tsx 中直接引入 @fontsource/cormorant-garamond (500, 600, 700 及 500-italic/600-italic)、@fontsource/plus-jakarta-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部花房文案、工坊片区信息、鲜切花材、精选花束配方、包装纸材、丝带色系、火漆印章、2 小时速递时段、贺卡文案模板与常用收花人集中写在 src/content.ts 中，替换变量即可干净同步全站视图。
  - 将自定义花枝数量、包装纸、丝带颜色、手写贺卡内容、火漆印章、速递时段、实时派送阶段与常用收花人持久化到以 [BRAND] 为命名空间的 localStorage 中，并在桌面展示面板提供一键重置。
  - 以多层纯代码 SVG 植物花朵与温润纸感细描边打造雕塑质感，严格保证 WCAG AA 文字对比度，并全面支持 prefers-reduced-motion 优雅暂停环境光斑动画。

## 变量
- [BRAND] — 精品花房品牌名（默认：「拾瓣花艺工坊」）。虚构精品花艺工作室或同城鲜花速递品牌名称。
- [ATELIER_DISTRICT] — 花房街区与城市（默认：「梧桐里花街·上海」）。显示在顶栏的虚构花房街区与城市名。
- [SIGNATURE_BOUQUET] — 招牌精选花束名（默认：「晨露芍药诗集」）。默认预选的主打匠心花束配方名。
- [DELIVERY_PROMISE] — 同城当日达履约承诺（默认：「2 小时冷链直达」）。展示在状态胶囊中的极速配送保障文案。
- [BLOOM_ORIGIN] — 鲜切批次工坊标签（默认：「晨间直采 · 当日鲜切」）。展示在花房状态条中的鲜花新鲜度说明。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/fresh-flower-bouquet-express-mini-app（默认：开启；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值编写。当你替换变量值时，请按相同字数、语气与信息结构改写全部标题、说明、标签与视觉文案；布局、配色、字体与动效保持不变。
请将全部文案、资源路径与链接统一存放在单个内容文件（如 `src/content.ts`）中并按区块分键，方便后续不改组件即可快速换皮。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/fresh-flower-bouquet-express-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
