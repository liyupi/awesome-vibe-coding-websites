> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端纵向包裹物流追踪卡片

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的独立零装饰（zero-chrome）移动端包裹与快递运输进度卡片 UI 组件，实时追踪从 [ORIGIN_HUB] 发往 [DEST_AREA] 的包裹 [TRACKING_ID]（[PARCEL_ITEM]），纯净居中陈列于明亮洁净的工作室画布（#F5F7FA）。集成了带脉动活跃枢纽信标的动态路线进度条、三态承运状态切换器（运输中 / 派送中 / 已签收）、可展开瑞士风纵向物流节点时间轴、实时倒计时 ETA 胶囊、一键复制运单号与轻提示，以及右下角唯一紧凑悬浮且带 `data-vf-stage-chrome` 属性的 Controls & Code 工具胶囊。

- 目标受众：打造清透日光风格订单追踪卡片与纵向状态步进器的移动端产品设计师、电商前端工程师与设计系统团队。
- 核心目标：以真实可复用的移动端组件比例，居中呈现单一博物馆级磨砂日光瑞士风包裹追踪卡片，加载即处于标志性「派送中」高亮态，零外围页面杂质并支持一键导出 TSX/CSS 代码。
- 语气风格：磨砂日光通透感、瑞士平面编排美学、极简精密、高信任度物流遥测与利落触感弹簧动效。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/plus-jakarta-sans`、`@fontsource-variable/inter` 与 `@fontsource-variable/jetbrains-mono`，并在 `tailwind.config.ts` 中完成字体映射。
  - 在 `src/content.ts` 中集中维护全部可配置默认值（[BRAND]、[TRACKING_ID]、[ORIGIN_HUB]、[DEST_AREA]、[PARCEL_ITEM]）、3 套承运状态预设（运输中、派送中、已签收及其路线进度百分比、ETA 倒计时秒数、实时枢纽备注与 5 个严格采用相对时间表达如「刚刚」「18 分钟前」「2 小时前」的纵向物流扫描节点）、强调色覆写方案以及干净可复制的 TSX 与 CSS 代码片段。
  - 在 `src/components/RouteProgressBeacon.tsx` 中构建带脉动同心活跃枢纽信标的动态 SVG/CSS 横向路线走廊，在 `src/components/VerticalCheckpointList.tsx` 中构建可展开瑞士风纵向节点步进器，在 `src/components/ParcelTrackerCard.tsx` 中构建一体化独立包裹追踪卡片，并在 `src/components/StageControls.tsx` 中构建右下角悬浮 Controls/Code 胶囊（严格标注 `data-vf-stage-chrome`）。

## 变量
- [BRAND] — 虚构快递承运商品牌（默认：「弧光速递」）。展示于卡片顶栏几何包裹徽标旁的虚构快递品牌名。
- [TRACKING_ID] — 示例运单追踪号（默认：「ARC-8492-7104」）。支持单击一键复制的等宽字母数字运单号。
- [ORIGIN_HUB] — 始发分拨中心（默认：「波特兰分拨仓」）。展示在路线进度轨起点的简短虚构始发枢纽。
- [DEST_AREA] — 收件送达区域（默认：「雪松高地 · 6C 室」）。展示在路线进度轨终点的简短虚构收件目的地。
- [PARCEL_ITEM] — 包裹物品摘要与重量（默认：「意式磨豆机 · 3.2 kg」）。显示在顶栏紧凑信息条中的虚构货品名称与重量。
- [CREDIT] — 在页脚（Controls 抽屉底部）保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-step-vertical-parcel-tracker（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-step-vertical-parcel-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
