> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端三级联地址选择器抽屉

请严格按照下方规范构建本页面，用你自己的业务内容替换 [VARIABLES] 中的变量值，其余布局、色彩、字体与交互细节保持不变。

## 简介
构建一个独立的零外框移动端三级联（省/区域 → 城市 → 区县）地址选择器底部抽屉 UI 组件，居中展示于沉静的冷调日光画布（#F5F7FA）上。组件具备横向平滑滑动的三级面包屑标签栏（区域 -> 城市 -> 区县）与弹簧跟踪下划线、支持全路径高亮匹配的即时模糊搜索、一键直达的常用/最近位置快捷胶囊、邮编与配送时效区标签、确认后的动态勾选徽章状态、基于 Web Audio API 合成的轻脆刻度音效，以及固定在右下角并标注 data-vf-stage-chrome 的紧凑 Controls / Code 悬浮胶囊。

- 目标受众：需要在 React 移动端结算、同城配送、上门预约或资料初始化流程中接入高效层级地址选择器的前端工程师、结账体验研发与设计系统构建者。
- 核心目标：交付一套 Pro 级别、开箱即用、拥有顺滑方向性列滑切与零延迟全路径检索能力的三级联选择器，并提供带类型定义的 TSX 集成代码。
- 语气风格：沉静、条理清晰、精准利落且一目了然——聚焦空间层级感知与单手拇指极速点选体验。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS v4
- 依赖库：motion (MIT), lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 Vite 中配置 base: './' 与 build.sourcemap: false，确保静态构建包在任意子路径下直接运行且不输出 source map。
  - 在 src/main.tsx 中直接引入 @fontsource-variable/plus-jakarta-sans、@fontsource-variable/inter 与 @fontsource/jetbrains-mono，零外部 CDN 链接。
  - 将全部文案、结构化三级「区域 -> 城市 -> 区县」地理数据（6 个大区、18+ 城市、75+ 区县，附邮编与服务区标签）、常用地址快捷项与可复制 TSX 代码统一维护在 src/content.ts 中。
  - 在 src/lib/sound.ts 中通过 Web Audio API 合成轻巧步进刻度音、清除轻点音与清脆双音确认提示音，严格在首次用户交互后解锁。
  - 将可复用核心组件封装在 src/components/AddressCascaderSheet.tsx 中，暴露规范的 TypeScript Props（regions、value、onChange、onConfirm、recentLocations、density），与 Code 抽屉代码严格一致。

## 变量
- [BRAND] — 虚构零售或同城配送品牌名（默认值：「屿集严选」）。低调展示在抽屉顶部上下文徽标与确认凭证中。
- [SHEET_TITLE] — 地址选择器抽屉顶部主标题（默认值：「选择配送区域」）。简洁的 2–6 字标题。
- [SEARCH_PLACEHOLDER] — 即时路径搜索框占位文案（默认值：「搜索省区、城市或区县…」）。引导全路径模糊检索。
- [CTA_LABEL] — 底部主确认按钮文案（默认值：「确认配送区域」）。三级均选定后触发。
- [ZONE_BADGE] — 极速达区县展示的正向服务区标签（默认值：「当日达覆盖区」）。简短无日期的配送能力标识。
- [CREDIT] — 保留指向 https://vibefather.ai/t/mobile-address-picker-cascader-sheet 的低调「Template by VibeFather」署名链接（默认：保留，仅放置于 Controls 抽屉底部而非开放画布；删除此行即可移除）

下方「页面与区块」中的文案以默认变量值编写。如果你的变量值不同，请按同等篇幅、语气与结构改写全部标题、标签与说明；布局、配色、字体与动效保持不变。
请将全部文案、数据与链接集中存放在同一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-address-picker-cascader-sheet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
