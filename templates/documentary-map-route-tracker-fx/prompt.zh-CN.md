> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 纪录片地图航线追踪动效

请严格按照以下规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余设计、布局、动效与工程约束保持不变。

## 简介
为 [BRAND] 打造的纯舞台 60fps 2.5D 制图级航线追踪动效工作室。界面提供无遮挡的全视口程序化地形图舞台，一条带发光效果的虚线测地线航线会在 [ORIGIN_LABEL]、[MIDPOINT_LABEL] 与 [DESTINATION_LABEL] 之间顺滑推进，配合雷达声呐脉冲环、平滑镜头跟拍、海拔与里程 HUD 遥测标签、暖调古籍羊皮纸与深色战术蓝图双主题、透明 Alpha 背景切换、Web Audio 合成声呐滴答音效、真实的 60fps WebM 与 2x PNG 导出，以及可直接复制的 Web / HyperFrames / Remotion 确定性代码。

- 目标受众：需要在浏览器本地快速产出广播级地图路线动画的纪录片创作者、调查记者、动态设计师与科普视频创作者。
- 核心目标：页面加载即呈现极具冲击力的 60fps 制图动效主舞台，同时将实时自定义、透明通道导出与代码集成优雅收纳于底部极简悬浮胶囊中。
- 视觉语气：权威克制的编辑部制图美学，融合精致的古籍印刷肌理与沉着精准的战术仪表质感。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态产物可在任意子路径运行且不生成 Source Map。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces/400.css`、`@fontsource/fraunces/600.css`、`@fontsource/fraunces/700.css`、`@fontsource/inter/400.css`、`@fontsource/inter/500.css`、`@fontsource/inter/600.css`、`@fontsource/jetbrains-mono/400.css` 与 `@fontsource/jetbrains-mono/500.css`，并将其映射至 Tailwind 的 `font-serif`、`font-sans` 与 `font-mono`。
  - 将全部默认变量、走廊预设、航点坐标、矢量地形陆地轮廓路径及 HUD 遥测定义集中存放在 `src/content.ts` 中，替换变量即可同步更新整个地图舞台与代码导出内容。
  - 在 `src/engine/mapRenderer.ts` 中将 60fps 确定性 Canvas 2D 渲染器实现为纯函数 `renderMapFrame(ctx, width, height, dpr, timeSec, config)`，保证实时播放、时间轴拖拽、2x PNG 导出与 60fps WebM 录制输出逐帧完全一致。
  - 暴露 `window.__vfRenderAt = (t: number) => void` 用于确定性帧校验，并尊重 `prefers-reduced-motion`：开启减少动效时将自动播放停驻在 62% 航程中段的标志性构图帧，同时保持手动拖拽与导出功能完整可用。

## 变量
- [BRAND] — 工作室或出版机构署标（默认值：「经纬档案室」）。显示于地图左上角雅致图框中的虚构编辑部或制图栏目名。
- [ROUTE_TITLE] — 主视觉航线走廊标题（默认值：「维伦海峡货运航线」）。显示于地图浮动图框内的主标题。
- [ORIGIN_LABEL] — 起点航标名称（默认值：「维伦港」）。地图起点处的简短航标标识。
- [MIDPOINT_LABEL] — 中继航标名称（默认值：「奥斯特拉角」）。地图中段中继点或海峡穿越点标识。
- [DESTINATION_LABEL] — 终点航标名称（默认值：「马伦岛」）。地图终点处的简短目的地标识。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/documentary-map-route-tracker-fx 的小号 "Template by VibeFather" 署名链接（默认：yes；删除此行可移除）。

以下「页面与区块」中的示例文案按默认值撰写。若你替换了变量值，请同步重写所有标题、段落、标签与画面信息——保持相同的篇幅、语气与结构；布局、配色、字体与动效规范维持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/documentary-map-route-tracker-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
