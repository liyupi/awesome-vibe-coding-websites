> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 海岸潮汐涌浪规划 App

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容；其余一切保持不变。

## 简介
一款无边框航海日光风格的海岸潮汐与涌浪规划 PWA 应用（[BRAND]，默认浪点「[DEFAULT_BREAK]」，海域「[DEFAULT_REGION]」）。内置支持触摸拖拽滑动的交互式调和潮汐曲线 SVG、涌浪/风向罗盘评分卡、月相大潮/小潮表盘、6 个精选海岸浪点、`m`/`ft` 单位切换，以及基于 localStorage 的离线活动日志。

- 受众：每日查看潮汐窗口期的海岸冲浪者、冷水冬泳爱好者、海上皮划艇玩家、潮间带探索者与港湾帆船水手。
- 目标：让用户一眼就能轻松、平静且清晰地掌握当日精确的涨落潮水位与最清澈的离岸风涌浪窗口期。
- 基调：日光航海图志专刊——温润的粉笔沙砾日光纸底、深海石板色排版、半透明潮汐青绿曲线与利落的陶土色破晓/离岸风点缀。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/plus-jakarta-sans`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 渲染纯粹的无边框移动端 PWA 布局（桌面端在静谧的 `#EFECE6` 背景上居中呈现 `max-w-[430px] min-h-screen mx-auto`，在 390x844 移动端全屏无边贴合——绝不绘制假手机边框、刘海、灵动岛或假系统状态栏）。
  - 为 6 个海岸浪点在未来 7 个相对日期（`今天`、`明天`、`+2天`..`+6天`——绝不出现具体年份！）内计算真实且确定性的调和潮汐曲线（`h(t) = z0 + A1*cos(w1*t - phi1) + A2*cos(w2*t - phi2)`），支持指针/触摸沿 SVG 曲线拖拽滑动以读取全天任意分钟的精确潮高、潮态（`涨潮 +0.42 m/hr`）及最佳冲浪/游泳评级，同时支持基于 localStorage 的收藏夹与下水笔记。

## 变量
- [BRAND] — 海岸潮汐规划应用名称（默认值：「潮汐镜」）。虚构的航海工具 PWA 品牌
- [DEFAULT_BREAK] — 默认海岸浪点名称（默认值：「浮木湾」）。首次加载时展示的虚构海岸浪点
- [DEFAULT_REGION] — 海域坐标副标题（默认值：「西岬角 · 43.8°N」）。不含年份的细腻地理坐标说明
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/coastal-tide-swell-planner-app 的小号「Template by VibeFather」链接（默认：保留；删除此行即可移除）

「页面与区块」下的文案均按默认值编写。如果你的变量值不同，请按相同长度、基调与结构重写每一条标题、段落、标签与画面说明。布局、色彩、字体与动效保持原样。
请将所有文案、图片路径与链接集中存放在一个内容文件中（例如 `src/content.ts`），按区块键值索引，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/coastal-tide-swell-planner-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
