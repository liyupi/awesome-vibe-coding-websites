> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 手工厨刀锻造工坊

请严格按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的内容；其余所有细节保持不变。

## 简介
为 [BRAND]（[FORGE_LOCATION]）打造的戏剧感暗黑锻炉工艺工坊官网，由首席刀匠 [MASTER_SMITH] 主持锻造 [SIGNATURE_STEEL] 料理厨刀（[LEAD_TIME]）。整站以 4 幅实拍质感锻炉摄影图版为核心锚点，融合交互式刀型与刀柄配置器、天然砥石研磨指南，以及定制锻造配额估算器。

- 目标受众：行政主厨、厨刀收藏家，以及希望定制可传世手工厨刀的资深家庭烹饪爱好者。
- 目标：在首屏即刻传递博物馆级冶金造诣，同时让厨师在申请锻炉排期前，自由调配刀身轮廓、钢芯夹钢与刀柄木料。
- 语气与氛围：静谧而本真的匠心掌控——炭火墨烟、微燃余烬、拉丝黄铜，杜绝浮躁电商促销感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 始终输出相对路径 ./assets/... 资源引用。
  - 从 https://media.vibefather.ai/assets/509ef148-ffde-4f8b-85bd-2111047fb269/ 下载全部 4 张托管摄影图版至 public/images/，并通过相对路径 ./images/... 引用。
  - 在 src/main.tsx 中引入 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在 src/content.ts 中围绕 [BRAND]、[FORGE_LOCATION]、[MASTER_SMITH]、[SIGNATURE_STEEL] 与 [LEAD_TIME] 集中维护 4 种刀型、3 种夹钢工艺、3 种刀柄木料、砥石目数规格与锻造工序，并将已保存的自定义刀型配置持久化至 localStorage。

## 变量
- [BRAND] — 锻造工坊名称（默认值："玄铁锻坊"）。虚构手工厨刀锻造品牌
- [FORGE_LOCATION] — 工坊溯源副标（默认值："山林松炭锻炉 · 纯手工锻打"）。展示于顶栏与首屏眉标
- [MASTER_SMITH] — 首席刀匠姓名（默认值："佐藤晴斗"）。虚构铸刀大师姓名
- [SIGNATURE_STEEL] — 招牌钢材规格（默认值："63 HRC 折叠高碳钢芯"）。首屏工艺规格徽章
- [LEAD_TIME] — 定制排期周期（默认值："12 周季度定制排期"）。展示于定制配额估算器
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/handcrafted-kitchen-knife-forge（默认值：yes；删除此行即可移除）

以下「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写每一处标题、段落、标签与画面文案。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/handcrafted-kitchen-knife-forge?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
