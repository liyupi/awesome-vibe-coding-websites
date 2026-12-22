> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 越野跑爬升配速应用

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
一款无边框瑞士高山等高线日光风格的越野跑 PWA 应用（[BRAND]，默认赛道「[DEFAULT_COURSE]」，赛道数据「[DEFAULT_STATS]」）。集可触控滑动检视的 SVG 山脊海拔剖面图、Minetti 坡度等效配速（GAP）分段表、可点击补给站关门时间、碳水/补水计时器、`km`/`mi` 单位切换与离线越野日志于一体。

- 目标受众：越野跑者、天空跑选手、超马跑者以及规划爬升配速与补给分段的山地耐力运动员。
- 核心目标：让越野跑者在手机上即刻获得清晰易读的海拔剖面图与贴合实际的坡度等效补给站分段计划，彻底告别臃肿冗余。
- 视觉基调：瑞士高山等高线越野地图——沐浴日光的山岩白垩底色、精细等高线纹样、松针花岗岩墨色、赤陶色爬升标尺与利落的等宽表格配速数字。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 的脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 渲染真正的无边框移动端 PWA 布局（桌面端在 `#EFECE5` 等高线白垩背景上居中显示 `max-w-[430px] min-h-screen mx-auto`，在 390x844 移动端贴边铺满——绝不绘制虚假的 iPhone 边框、刘海、灵动岛或系统状态栏）。
  - 实现真实的 Minetti 多项式坡度等效配速（GAP）能耗方程（`src/lib/gapEngine.ts`），内置 5 条细节丰富的虚构山地赛道，计算分段配速、累计用时、垂直爬升/下降（`+D / -D`）、关门时间安全余量、指针/触控海拔滑动定位、实时碳水/补水补给倒计时器、`km`/`mi` 单位切换与 `localStorage` 越野日志。

## 变量
- [BRAND] — 越野跑配速应用名称（默认：「山脊配速」）。原创高山越野耐力 PWA 品牌名
- [DEFAULT_COURSE] — 默认山地越野赛道（默认：「花岗岩脊 50K」）。首屏预载的虚构赛道名
- [DEFAULT_STATS] — 赛道距离与累计爬升（默认：「50.2 km · +2,480 m D+」）。显示于赛道选择器下方
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/trail-running-elevation-pace-app（默认：是；删除此行即可移除）

「页面与区块」中的文案按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同的篇幅、语气与结构。布局、色彩、字体与动效保持如下规范。
请将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中，按区块键值组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/trail-running-elevation-pace-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
