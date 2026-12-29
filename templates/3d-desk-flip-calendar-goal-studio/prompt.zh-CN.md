> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 桌面手撕台历与专注目标工作室

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的值，其余设计与功能细节保持不变。

## 简介
面向 [BRAND]（[STUDIO_TITLE] · [EDITION_LABEL]）打造的旗舰级 Three.js 3D 暖阳桌面手撕翻页台历与每日新年专注工作台。配备精密机加工拉丝黄铜台架、厚磅纯棉纸日历叠层与实时卷纸撕页/回翻物理动效，结合 Web Audio 纯代码合成的纯棉撕纸拟音与柔美黄铜番茄钟铃声（带静音开关）、常青「Day 01 / 365」凸版印刷每日灵感格言、持久化到 `localStorage` 的每日 3 项必胜目标（Must-Win）、集成式番茄专注计时器、3 种工作室光影氛围、真实可用的 Markdown 与 JSON 导出，以及一键全屏氛围桌面时钟模式。

- 目标受众：希望在远离嘈杂 SaaS 信息流的宁静空间中，建立具象、温暖的每日专注仪式与桌面氛围时钟的设计师、写作者、独立开发者、研究者与自律创作者。
- 产品目标：交付一款高质感触觉生产力 Web 应用，让撕下 3D 纯棉日历纸页的动态与声音触手可及，并将每日格言即刻衔接至 3 项核心必胜目标与沉浸式番茄专注时段。
- 表达基调：温暖工业手作感、暖阳编辑部般的宁静、真实物理触觉精度——宛如安静木质工作室书桌上的精装纸品与车削黄铜器物，严禁任何硬编码的公历年份或具体日期。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态构建包在任意子路径下稳定加载且不输出 source maps。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（500、600、700）、`@fontsource/dm-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600），并在 `tailwind.config.ts` 中配置对应字体家族。
  - 将品牌变量、30 条以上独特每日斯多葛/创作专注格言（确定性映射至 Day 01 到 Day 365，并配常青季度与周期周标签）、预置的第 01–03 天示例必胜目标以及默认番茄钟预设统一收纳在单个 `src/content.ts` 模块中。
  - 在独立组件 `src/components/DeskCalendarScene.tsx` 中使用 Three.js（`PCFSoftShadowMap`、`ACESFilmicToneMapping`、`ResizeObserver`、限制 `DPR <= 2`、卸载时完整释放几何体与纹理）构建 3D 场景：包含程序化拉丝黄铜台架、纯棉日历厚纸块、高 DPI `CanvasTexture` 凸版印刷页面、顶点形变卷纸撕页/回翻物理动画、暖阳百叶窗光影投影，以及仅在 WebGL 不可用时启用的优雅 2.5D CSS 回退视图。
  - 在 `src/lib/audio.ts` 中实现纯代码 Web Audio 拟音引擎，合成纯棉纸撕裂噪声包络、回翻轻拂声、黄铜机械棘轮点击、目标达成轻响与多泛音温暖颂钵番茄铃声，在首次用户手势时惰性解锁并持久化保存静音状态。
  - 将当前天数序号、已撕页记录、每日 3 项必胜目标、每日专注复盘笔记、番茄钟完成次数、工作室光影预设与静音状态统一持久化至基于 `[BRAND_SLUG]` 派生的 `localStorage` 键中，并在 `src/lib/export.ts` 中提供真实的 Markdown（`.md`）与 JSON（`.json`）Blob 文件导出。

## 变量
- [BRAND] — 桌面工作室应用名称（默认：「日叶桌历」）。压印在日历顶部与工作室顶栏上的虚构品牌名。
- [BRAND_SLUG] — URL 与文件标识（默认：「riye-desk」）。小写连字符标识，用于 `localStorage` 存储键与导出的 `.md` / `.json` 文件名。
- [STUDIO_TITLE] — 个人工作区副标题（默认：「暖阳创作者工作台」）。显示在顶栏与氛围模式徽章中的工作空间名称。
- [EDITION_LABEL] — 常青版本印记（默认：「新年典藏版」）。印于日历虚线撕口条旁的常青版次标签，不含任何公历年份。
- [PROMPT_THEME] — 每日格言主题集（默认：「斯多葛与手作创作」）。365 天手撕格言合集的编辑主题名称。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/3d-desk-flip-calendar-goal-studio 的轻量署名链接「Template by VibeFather」（默认：是；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。若你修改了变量值，请将所有标题、正文、标签与数据同步改写为对应语境，保持同等篇幅、语气与结构；布局、配色、字体与动效规范严格保持不变。
请将所有文案、素材路径与链接集中在单一内容文件（例如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-desk-flip-calendar-goal-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
