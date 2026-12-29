> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端可展开物流进度时间轴卡片

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的独立无装饰（zero-chrome）移动端折叠展开式包裹追踪时间轴卡片组件，居中陈列于澄澈柔雾日光舞台（`#F5F6F8`）。将可折叠的在途摘要顶栏、发光动态横向进度轨道与丝滑展开的 5 节点竖向快递里程碑时间轴融为一体，内置一键复制运单号胶囊、实时推进下一站模拟按钮与柔和可选 Web Audio 交互音效。

- 目标受众：打造高信任感售后物流追踪原语的电商产品设计师、移动 Web 工程师与设计系统团队。
- 核心目标：以利落的日光舞台比例呈现单一可复用的宁静工作区展开式订单追踪卡片，兼具顺滑折叠/展开弹簧物理、实时里程碑推进、剪贴板复制确认与一键代码复制。
- 语气风格：沉静克制、结构清晰、可靠安心、利落易扫读。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 以及 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/plus-jakarta-sans` 与 `@fontsource-variable/jetbrains-mono`。
  - 将全部可配置默认值（品牌名、商品名称、运单编号、始发分拨中心、目的地片区、严格采用相对经过时长的 5 个物流里程碑与强调色主题）集中维护在 `src/content.ts`。
  - 将纯 Web Audio API 轻触滴答音、复制提示音与送达完成和弦合成逻辑独立封装在 `src/lib/sound.ts`，且仅在用户首次手势后解锁。
  - 在 `src/components/OrderTimelineCard.tsx` 中构建可折叠追踪卡片与 5 节点时间轴，在 `src/components/StageControls.tsx` 中构建悬浮 Controls/Code 胶囊。

## 变量
- [BRAND] — 快递服务名称（默认：「途线速运」）。显示于卡片顶部的虚构包裹快递品牌名。
- [ITEM_NAME] — 寄送商品名称（默认：「手冲陶瓷滤杯套装」）。展示于快递品牌下方的简洁虚构商品说明。
- [TRACKING_ID] — 包裹运单编号（默认：「WL-8492-KX7」）。用于一键复制胶囊的字母数字虚构运单号。
- [ORIGIN_HUB] — 始发分拨中心（默认：「杭州滨江仓」）。展示在路线条与首个里程碑中的虚构始发站点。
- [DESTINATION_CITY] — 目的地片区（默认：「上海徐汇区」）。展示在路线条与最终里程碑中的虚构收件片区。
- [CREDIT] — 在 Controls 抽屉底部保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-expandable-order-timeline-card（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-expandable-order-timeline-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
