> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 撕纸拼贴线索墙转场动效

请严格按照以下规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余设计、布局、动效与工程约束保持不变。

## 简介
为 [BRAND] 打造的纯舞台 60fps 混合媒介撕纸转场与图钉线索板动效工作室。画面通过程序化锯齿撕纸剥离动效揭开极具触感的调查拼贴板，以 [HEADLINE] 剪报为核心锚点，环绕三张钉在板面上的矢量证物卡片（[CLUE_ONE]、[CLUE_TWO]、[CLUE_THREE]）、黄铜图钉与带悬链下垂感的动态红线串联，并配以顺滑的编辑部推拉镜头、可选纸张基底、透明 Alpha 合成通道、Web Audio 合成撕纸拟音、真实的 60fps WebM 与 2x PNG 导出，以及可直接复制的 Web / HyperFrames / Remotion 确定性代码。

- 目标受众：需要在浏览器本地快速产出广播级混合媒介拼贴特效的调查类视频创作者、纪录片剪辑师、动态设计师与视觉叙事者。
- 核心目标：页面加载即以全视口呈现辨识度极强、肌理丰富的 60fps 撕纸拼贴主舞台，同时将所有自定义参数、导出与代码工具优雅收纳于底部极简悬浮坞中。
- 视觉语气：充满物理触感的档案新闻美学，结合利落的报刊铅字排版、温润手工纸张质感与克制紧凑的调查悬疑张力。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/playfair-display (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态产物可在任意相对目录运行且不生成 Source Map。
  - 在 `src/main.tsx` 中引入 `@fontsource/playfair-display/700.css`、`@fontsource/playfair-display/900.css`、`@fontsource/inter/400.css`、`@fontsource/inter/500.css`、`@fontsource/inter/600.css`、`@fontsource/ibm-plex-mono/400.css`、`@fontsource/ibm-plex-mono/500.css` 与 `@fontsource/ibm-plex-mono/700.css`，并将其映射至 Tailwind 的 `font-serif`、`font-sans` 与 `font-mono`。
  - 将全部默认变量、档案预设、撕纸边缘确定性种子、证物卡矢量图解与剪报文案集中维护在 `src/content.ts` 中，替换变量即可同步更新整套拼贴舞台与代码片段。
  - 在 `src/engine/collageRenderer.ts` 中将 60fps 确定性 Canvas 2D 渲染器实现为纯函数 `renderCollageFrame(ctx, width, height, dpr, timeSec, config)`，并预烘焙离屏纸纤维与半调网点纹理缓存，保证实时播放、时间轴拖拽、2x PNG 快照与 60fps WebM 录制逐帧完全一致。
  - 暴露 `window.__vfRenderAt = (t: number) => void` 用于确定性帧校验，并尊重 `prefers-reduced-motion`：开启减少动效时将自动播放停驻在 4.80s 全景线索板标志性构图帧，同时保持手动拖拽、自定义与导出功能完整可用。

## 变量
- [BRAND] — 编辑部或出版机构名称（默认值：「纪实档案局」）。印制于中央剪报报头上的虚构调查栏目名。
- [HEADLINE] — 中央剪报主标题（默认值：「失踪的港务总账」）。印在中央撕纸剪报上的粗体报刊大标题。
- [CLUE_ONE] — 第一证物节点标签（默认值：「19 号码头舱单」）。第一张拍立得式相框证物卡下方的简短标注。
- [CLUE_TWO] — 第二证物节点标签（默认值：「4B 号信号塔记录」）。第二张相框证物卡下方的简短标注。
- [CLUE_THREE] — 第三证物节点标签（默认值：「海关印鉴档案」）。第三张相框证物卡下方的简短标注。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/paper-rip-collage-evidence-board-fx 的小号 "Template by VibeFather" 署名链接（默认：yes；删除此行可移除）。

以下「页面与区块」中的示例文案按默认值撰写。若你替换了变量值，请同步重写所有标题、段落、标签与画面信息——保持相同的篇幅、语气与结构；布局、配色、字体与动效规范维持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/paper-rip-collage-evidence-board-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
