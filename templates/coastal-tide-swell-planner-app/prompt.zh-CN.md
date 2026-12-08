> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 海岸潮汐涌浪规划应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款零边框航海日光海岸潮汐与涌浪规划 PWA（[BRAND]，默认浪点 '[DEFAULT_BREAK]'，海岸 '[DEFAULT_REGION]'）。功能包括可交互触摸拖动的谐波潮汐曲线 SVG、涌浪/风罗盘评分卡、月相大潮/小潮表盘、6 个精选海岸浪点、`m`/`ft` 单位切换，以及离线 localStorage 会话日志。

- 受众：海岸冲浪者、冷水游泳者、海上皮划艇爱好者、潮池探索者和港口帆船爱好者，用于查看每日潮汐窗口。
- 目标：让查看今日精确的涨潮/退潮高度和最洁净的离岸涌浪窗口变得轻松且视觉上令人平静，一目了然。
- 基调：阳光航海图专著——温暖的粉笔沙色日光纸、深海石板色排版、半透明潮汐青色曲线，以及清晰的赤陶色黎明/离岸点缀。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 渲染真正的无边框移动端 PWA 布局（桌面端使用 `max-w-[430px] min-h-screen mx-auto` 置于安静的 `#EFECE6` 背景之上，在 390x844 移动端上全边到边——绝不渲染假的 iPhone 边框、刘海、灵动岛或假的操作系统状态栏）。
  - 为 7 个相对日（`Today`、`Tomorrow`、`Day +2`..`Day +6`——零日历年！）内的 6 个海岸浪点计算真实感的确定性谐波潮汐曲线（`h(t) = z0 + A1*cos(w1*t - phi1) + A2*cos(w2*t - phi2)`），支持沿 SVG 曲线进行指针/触摸拖动以读取精确高度、潮汐状态（`Rising +0.42 m/hr`）以及一天中任意分钟的最佳冲浪/游泳评级，外加 localStorage 收藏和会话笔记。

## 变量
- [BRAND] — 海岸潮汐规划应用名称（默认：“TideGlass”）。虚构的航海实用工具 PWA 品牌
- [DEFAULT_BREAK] — 默认海岸浪点名称（默认：“Driftwood Cove”）。首次加载的虚构海岸浪点
- [DEFAULT_REGION] — 海岸坐标副标题（默认：“West Headland · 43.8°N”）。不带年份的含蓄地理说明
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/coastal-tide-swell-planner-app（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/coastal-tide-swell-planner-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
