> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 竖屏短视频钩子动效套件

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余规范保持不变。

## 简介
为「[STUDIO_NAME]」构建一个节奏明快的 **14 模块 9:16 竖屏短视频开头钩子与字幕工作室**，默认展示爆款钩子文案「[HOOK_TEXT]」及创作者标识「[CREATOR_HANDLE]」。中央舞台呈现清晰的 **9:16 竖屏手机监视器**（同时支持 `16:9` 切换，以及可开关的 **Reels/Shorts 安全区参考线叠层**，直观标示平台按钮占用的遮挡区域，确保文字永不被遮盖）。左侧预设栏列出 **14 款确定性 60fps 竖屏动态钩子**：(1) **卡拉 OK 逐词弹跳字幕（Karaoke Word-Pop Captions）**（当前激活词放大并配合弹簧张力高亮）；(2) **分屏前后对比擦除（Split-Screen Before / After Wipe）**（动态分割条对比旧方案与新方案）；(3) **3 秒吸睛钩子印章（3-Second Attention Hook Stamp）**（以 `[HOOK_TEXT]` 打造高对比度冲击卡片）；(4) **三点速览清单弹出（3-Point Rapid Checklist Pop）**（错落勾选动效与提示音）；(5) **编辑风金句与声波卡片（Editorial Quote & Waveform Card）**；(6) **震撼数据计数器（Stat Shock Counter）**（`0 → 10,000+` 竖屏强力数字冲刺）；(7) **并列 A/B 结论对比卡（Side-by-Side A/B Verdict Card）**；(8) **悬浮通知钩子堆叠（Floating Notification Hook Stack）**（3 条快速弹出的消息提示）；(9) **倒计时片头（`3 · 2 · 1 · GO`）**；(10) **误区 vs 真相翻转分屏（Myth vs Reality Flip Split）**；(11) **分步进度条叠层（Step-by-Step Progress Bar Overlay）**；(12) **荧光马克笔底划显影（Highlight Marker Underline Reveal）**；(13) **极简产品卖点胶囊（Clean Product Callout Pill）**；(14) **创作者关注与外链落版卡（Creator Follow & Link End-Card）**（展示 `[CREATOR_HANDLE]`）。右侧检查器支持钩子/字幕文案实时编辑、配色主题预设（`霓虹薄荷 / 动感琥珀 / 编辑暖纸 / 赛博钴蓝`）、可选 Web Audio 弹出音效、**导出 9:16 60fps WebM**、**导出 2x PNG**，以及 **HTML+GSAP / Remotion TSX / AI 提示词** 代码复制。

- 受众：短视频创作者、公开构建分享的独立开发者，以及社交媒体增长营销人员。
- 目标：借助安全区参考线与确定性代码导出，在数秒内产出让人停下滑屏的 9:16 竖屏视频开头钩子与字幕。
- 语气：高能动态编辑冲击力——粗犷高对比度排印、零视觉杂乱、严格遵循平台安全区。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL)、@fontsource/space-grotesk (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入并自托管全部 `@fontsource` 字体包；零外部字体或 CDN 请求。
  - 架构拆分为 18 个以上模块化文件，覆盖 `src/motion/`（`reelHooks.ts` 14 个确定性 `renderReelAt(ctx, w, h, t, cfg)` 竖屏 Canvas 渲染器；`codeExport.ts` GSAP/Remotion 代码生成器）、`src/audio/`（`popSfx.ts`）、`src/export/`（`reelExport.ts` 1080x1920 比例 WebM 与 PNG 导出）以及 `src/components/`（`HookSidebar.tsx`、`VerticalStage.tsx`、`ReelInspector.tsx`）。
  - 确保 9:16 竖屏舞台在 1440x900 桌面视口中尺寸舒展、零裁切，且安全区参考线叠层可自由开关。
  - 在任何可复制代码片段（HTML+GSAP / Remotion TSX / CSS）中，始终使用干净的 ESM 包导入语句（例如 `import gsap from 'gsap'` 或 `import { useCurrentFrame, interpolate } from 'remotion'`），绝不在源码任何位置写入外部 CDN URL（禁止出现 jsdelivr、unpkg、cdnjs 或 fonts.googleapis 字符串）。
  - 零控制台报错、零公历年份、零受保护商标品牌名、零 `<a href='./'>` 链接。确保在 1440x900 桌面端与 390x844 移动端视口下均具备利落的响应式布局。

## 变量
- [STUDIO_NAME] — 工作室品牌名称（默认：「瞬钩工坊」）。工作室字标名称
- [HOOK_TEXT] — 默认爆款开头金句（默认：「15 秒掌握 3 个 UI 技巧」）。竖屏画布中央展示的主钩子文案
- [CREATOR_HANDLE] — 创作者账号标识（默认：「@设计流工坊」）。展示于创作者徽标与片尾落版
- [CREDIT] — 在页脚保留一个轻量的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/social-reels-hooks-motion-kit（默认：是；删除此行即可移除）

「页面与区块」中的示例文案均基于默认值编写。如你替换了变量值，请按同等篇幅、语气与结构重写所有标题、段落、标签与画面内容；布局、配色、字体与动效保持原规范不变。
请将全部文案、素材路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/social-reels-hooks-motion-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
