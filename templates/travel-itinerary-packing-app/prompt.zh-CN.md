> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 旅行行程与行李打包应用

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款阳光编辑风的移动优先响应式旅行伴侣 PWA（[BRAND]），预置为 [TRAVELERS] 打造的虚构五日 [DESTINATION] 海岸度假行程（[TRIP_DURATION]，预算 [TRIP_BUDGET]）。移动端（<768px）采用底部 4 标签导航栏（行程、预算、打包、去处）；桌面端呈现左侧导航栏 + 左侧时间轴与右侧海岸路线图/详情的分栏布局。无伪造手机外框。

- 受众：在离线环境下整理多日行程、预算与打包清单的休闲旅行者、伴侣与旅行规划师。
- 目标：让每日安排、预订编号、汇率换算与打包进度在旅途中随时随地轻松更新。
- 气质：阳光明媚、松弛宁静、编辑杂志感、井然有序的海岸愉悦氛围。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL)、@fontsource/plus-jakarta-sans (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入 @fontsource/fraunces（600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）与 @fontsource/jetbrains-mono（400、500、600）。
  - 将全部 6 张风格统一的黄金时刻海岸旅行 WebP 图片下载至 public/images/，并通过 ./images/... 引用。
  - 在 src/data/tripSeed.ts 中预置完整 5 天（第 1 天–第 5 天）的行程站点、旅行开支、分类打包物品与 6 处收藏海岸去处；所有修改均持久化至 localStorage。

## 变量
- [BRAND] — 旅行应用名称（默认值：「屿行笺」）。虚构的旅行伴侣 PWA 名称
- [DESTINATION] — 海岸目的地（默认值：「晴湾海岸」）。虚构的地中海风情度假地
- [TRAVELERS] — 同行旅伴标签（默认值：「林晴 & 沈舟」）。展示在行程页头
- [TRIP_BUDGET] — 旅行预算上限（默认值：「¥19,800」）。目标总预算
- [TRIP_DURATION] — 行程天数标签（默认值：「5 天 · 4 晚」）。不含具体日历日期的相对时长
- [CREDIT] — 在页脚保留一小行「Template by VibeFather」链接，指向 https://vibefather.ai/t/travel-itinerary-packing-app（默认：保留；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的篇幅、语气与结构重写每一条标题、段落、标签和图像描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/travel-itinerary-packing-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
