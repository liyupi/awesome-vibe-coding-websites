> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 光学放大镜微距标注动效

请严格按照以下规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余设计、布局、动效与工程约束保持不变。

## 简介
为 [BRAND] 打造的纯舞台 60fps 光学放大镜微距缩放与技术引线标注动效工作室。一枚精密玻璃折射圆镜会在标题为 [DOC_TITLE] 的高清程序化档案文档上顺滑滑行，锁定 [TARGET_FIGURE] 并呈现真实的 2x 离屏光学放大、边缘色散色差与曲面高光弧，同时从镜框边缘延伸出一条动态技术折线引线，揭晓 [CALLOUT_TITLE] 与 [ANNOTATION_COPY]——支持古籍财报纸与深色终端规格双主题、透明 Alpha 叠加模式、Web Audio 合成机械光圈快门音效、真实的 60fps WebM 与 2x PNG 导出，以及可直接复制的 Web / HyperFrames / Remotion 确定性代码。

- 目标受众：需要在浏览器本地制作利落文档局部放大标注的财经视频创作者、调查记者、硬件科普拆解作者与动态设计师。
- 核心目标：页面打开即满屏呈现展馆级、无遮挡的 60fps 光学透镜标注动画，同时将实时参数编辑、透明导出与代码集成优雅折叠进底部极简悬浮胶囊条。
- 视觉语气：精密光学仪器工艺、克制的编辑部极简主义、锐利等宽数据排版与沉着权威的分析质感。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/newsreader (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态产物可在任意子路径运行且不输出 Source Map。
  - 在 `src/main.tsx` 中引入 `@fontsource/newsreader/400.css`、`@fontsource/newsreader/600.css`、`@fontsource/newsreader/700.css`、`@fontsource/inter/400.css`、`@fontsource/inter/500.css`、`@fontsource/inter/600.css`、`@fontsource/jetbrains-mono/400.css`、`@fontsource/jetbrains-mono/500.css` 与 `@fontsource/jetbrains-mono/600.css`，并将其映射至 Tailwind 的 `font-serif`、`font-sans` 与 `font-mono`。
  - 将全部默认变量、文档预设（「财务利润率审计」「硬件热功耗规格」「海运关税清单」）、账目表格行及标注默认文案集中维护在 `src/content.ts` 中，替换变量即可同步更新离屏档案、镜内焦距目标与生成的代码片段。
  - 在 `src/engine/loupeRenderer.ts` 中实现 60fps 确定性 Canvas 2D 光学引擎，搭配 2x 高分文档离屏渲染模块 `src/engine/documentSheet.ts` 与纯函数 `renderLoupeFrame(ctx, width, height, dpr, timeSec, config)`，确保实时播放、时间轴拖拽、2x PNG 导出与 60fps WebM 录制输出逐帧一致。
  - 暴露 `window.__vfRenderAt = (t: number) => void` 用于确定性帧校验，并尊重 `prefers-reduced-motion`：开启减少动效时将自动播放停驻在 4.60s 镜体锁定叠加引线完全展开的标志性构图帧，同时保持手动拖拽与导出功能完整可用。

## 变量
- [BRAND] — 机构或审计部门名称（默认值：「维里迪安控股」）。印在档案报表抬头的虚构公司或工程实验室名称。
- [DOC_TITLE] — 文档主抬头标题（默认值：「合并营业利润率明细表 — 第四期」）。印于文档顶部的报表或技术规格标题（不含公历年份）。
- [TARGET_FIGURE] — 镜头聚焦的关键数值（默认值：「41.8%」）。放大镜中央特写锁定并同步展示于引线标注卡的核心数字。
- [CALLOUT_TITLE] — 洞察标注主标题（默认值：「创纪录营业利润率」）。引线标注卡内显示的简短大写结论标题。
- [ANNOTATION_COPY] — 洞察标注说明（默认值：「依托沿海自动化码头放量且固定开支持平，利润率同比扩张 +640 bps。」）。阐释该放大指标核心意义的精炼单句编辑洞察。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/magnifying-lens-macro-callout-fx 的小号 "Template by VibeFather" 署名链接（默认：yes；删除此行可移除）。

以下「页面与区块」中的示例文案按默认值撰写。若你替换了变量值，请同步重写所有标题、段落、标签与画面信息——保持相同的篇幅、语气与结构；布局、配色、字体与动效规范维持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/magnifying-lens-macro-callout-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
