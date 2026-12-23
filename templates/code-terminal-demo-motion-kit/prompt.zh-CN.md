> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 代码与终端演示动效套件

严格按照下方规范构建此网站。请使用你的实际内容替换所有 [VARIABLES]，其余设计与技术细节保持不变。

## 简介
打造一款极致锐利的 **10 模块开发者 CLI 与代码演示动效工作室**，核心呈现部署命令「[CLI_COMMAND]」、SDK 包「[PKG_NAME]」与基准延迟「[LATENCY_MS]」。采用三栏式开发者视频工作台布局，内置 **10 组确定性 60fps Canvas 演示模块**：（1）**交互式 CLI 安装与进度条**（逐字符键入、旋转加载帧、翠绿完成勾选）；（2）**红绿代码 Diff 动态演进**（旧代码行添加删除线并淡出，新代码行伴随语法高亮平滑滑入）；（3）**焦点行聚光灯放大**（压暗周围上下文代码行并放大当前核心函数）；（4）**API 请求 → 流式 JSON 瀑布响应**（HTTP 200 状态徽章 + `[LATENCY_MS]` 延迟胶囊 + 语法着色 JSON 结构树）；（5）**架构节点数据流拓扑图**（发光数据包脉冲沿 Client → Edge → Cache → DB 链路穿行）；（6）**分屏终端 + 实时输出预览**；（7）**基准性能速度柱状竞速图**（冷启动耗时对比）；（8）**多标签 SDK 语言切换器**（`TypeScript / Python / Go / cURL`）；（9）**版本更新日志发布卡片**；（10）**一行命令安装片尾落版**（`[CLI_COMMAND]`）。同时提供实时命令/代码片段编辑器、语法主题预设（`曜石薄荷 / 北欧石板 / 东京午夜 / 日光纸白`）、窗口外观切换（`经典三色圆点 / 极简细线 / 无边框`）、`16:9 / 9:16` 画幅切换、可选 Web Audio 机械键盘敲击音效、**导出 60fps WebM 与 2x PNG**，以及一键复制 **HTML+GSAP / Remotion TSX / AI Prompt**。

- 受众：开发者工具创始人、DevRel 开发者关系工程师、编程讲师与技术内容创作者。
- 目标：无需忍受录屏模糊或繁琐的后期动效制作，直接产出刀锋般锐利的终端与代码发布宣传片段。
- 语气：外科手术般的开发者工艺：锐利清晰的 JetBrains Mono 语法高亮、深邃曜石玻璃终端窗口与逐帧确定性精度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入并自托管所有 `@fontsource` 字体包；零外部字体或 CDN 请求。
  - 规划 18+ 个模块化文件，分布于 `src/motion/`（`syntaxTokenizer.ts` 零依赖纯净 TS/JSON/bash 语法高亮分词器、`devBlocks.ts` 包含 10 组确定性 `renderDevBlockAt(ctx, w, h, t, cfg)` Canvas 渲染器、`codeExport.ts` 负责 GSAP/Remotion 代码生成）、`src/audio/`（`keyTicks.ts` 细腻机械击键音效）、`src/export/`（`demoExporter.ts`）以及 `src/components/`（`BlockList.tsx`、`TerminalStage.tsx`、`DevInspector.tsx`）。
  - 将播放头初始位置设为 `t = 0.72`，确保首帧即清晰展示语法高亮代码、Diff 变更行或 CLI 完成勾选状态。
  - 在任何可复制代码片段（HTML+GSAP / Remotion TSX / CSS）中，始终使用规范的 ESM 包导入语句（例如 `import gsap from 'gsap'` 或 `import { useCurrentFrame, interpolate } from 'remotion'`），严禁写入任何外部 CDN URL（源码中不得出现 jsdelivr、unpkg、cdnjs 或 fonts.googleapis 字符串）。
  - 零控制台报错、零公历年份、零真实注册商标名称、零 `<a href='./'>` 链接。确保在 1440x900 桌面端与 390x844 移动端视口下均具备清晰利落的响应式布局。

## 变量
- [CLI_COMMAND] — 演示 CLI 命令（默认："npx kestrel deploy --prod"）。在终端动画中逐字实时键入的命令
- [PKG_NAME] — 演示 SDK 包名（默认："@kestrel/edge"）。展示在 import 语句与代码 Diff 模块中的包名
- [LATENCY_MS] — 演示边缘延迟（默认："14ms"）。展示在 API 响应瀑布流中的延迟徽章数值
- [CREDIT] — 在页脚保留一处小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/code-terminal-demo-motion-kit（默认：是；删除本行即可移除）

「页面与区块」中的示例文案均基于默认值编写。若你替换了自定义变量值，请同步改写所有标题、段落、标签与配图，保持相同的篇幅、语气与结构；布局、配色、字体与动效规范维持不变。
请将所有文案、图片路径与链接集中存放于单一内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需修改组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/code-terminal-demo-motion-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
