> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 越野跑爬升配速应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个零边框的高山地形日光越野跑 PWA（[BRAND]，默认路线 '[DEFAULT_COURSE]'，配置文件 '[DEFAULT_STATS]'）。将可触摸拖动的 SVG 山脊海拔剖面图与 Minetti 风格的坡度调整配速分段表、可点击的补给站关门时间、碳水/补水计时器、`km`/`mi` 切换以及离线越野日志相结合。

- 受众：越野跑者、天空跑者、超马拉松跑者以及规划海拔配速和补给分段的登山耐力运动员。
- 目标：让越野跑者直接在手机上即时获得超级易读的海拔剖面图和真实的坡度调整补给站分段计划，且零冗余。
- 基调：瑞士地形高山越野地图——温暖阳光下的山岳白垩色、精细等高线线条、松杉墨色、赤陶色海拔标记，以及清晰的分段配速数字。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对的 ./assets/... 脚本和样式表（绝不要使用绝对的 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 渲染真正的无边框移动端 PWA 布局（桌面端在 `#EFECE5` 地形等高线粉笔质感背景上使用 `max-w-[430px] min-h-screen mx-auto`，在 390x844 移动端上边到边显示——绝不要渲染假的 iPhone 边框、刘海、灵动岛或 OS 状态栏）。
  - 在 5 条详细的虚构山地赛道上实现逼真的 Minetti 多项式坡度调整配速（GAP）成本方程（`src/lib/gapEngine.ts`），计算分段配速、累计已用时间、垂直爬升/下降（`+D / -D`）、关门安全缓冲、指针/触摸海拔擦洗、实时碳水/补水补给倒计时计时器、`km`/`mi` 切换，以及 localStorage 越野日志。

## 变量
- [BRAND] — 越野跑配速应用名称（默认：“RidgePace”）。虚构的高山越野耐力 PWA 品牌
- [DEFAULT_COURSE] — 默认山地越野路线（默认：“Granite Ridge 50K”）。第 1 帧预加载的虚构路线
- [DEFAULT_STATS] — 路线距离与爬升（默认：“50.2 km · +2,480 m D+”）。显示在路线选择器下方
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/trail-running-elevation-pace-app（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/trail-running-elevation-pace-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
