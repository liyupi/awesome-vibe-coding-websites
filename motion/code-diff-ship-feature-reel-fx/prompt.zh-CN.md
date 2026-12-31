> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 代码 Diff 一键合并上线功能发布短片特效

严格按照以下规范构建此网站。将 [VARIABLES] 替换为你自己的值；保留其余所有内容。

## 简介
面向 [BRAND] 的纯净无冗余曜石舞台 60fps 确定性开发者更新日志与发布短片动效，用于展示「[FEATURE_TITLE]」（差异文件路径「[FILE_PATH]」、磁吸主按钮「[CTA_LABEL]」、主上线强调色 [ACCENT_COLOR]），由导出的 renderAt(ctx, width, height, tSeconds, config) Canvas 2D 引擎与 window.__VF_RENDER_AT__(t) 驱动。逐行流式呈现超清晰语法高亮的红色删行/绿色增行代码 Diff 并实时统计精确的 +N / -M 行数，随后优雅指针光标滑向磁吸「[CTA_LABEL]」按钮并触发发光翡翠径向光波横扫，将已合并的代码窗口干净蜕变为一张精致的实时上线功能预览卡片，内含数学一致的延迟趋势折线图、降耗百分比与合并 Diff 溯源胶囊。竖屏移动端自动默认 9:16、横屏桌面端默认 16:9，并将可编辑 Diff 代码片段、标题、配色预设、无水印 60fps WebM 与 2x PNG 导出，以及 Web / HyperFrames / Remotion 代码全部收纳于右下角单个带 data-vf-stage-chrome 属性的悬浮胶囊与折叠式工作台抽屉中。

- 目标受众：需要制作利落 60fps 更新日志与功能发布短片的开发者工具创始人、AI 工程团队、开源项目维护者、产品营销与技术视频创作者。
- 核心目标：交付确定性 60fps Canvas 2D 代码 Diff 至功能上线动效工作台，使完整流式呈现的语法高亮 Diff 峰值帧（t = 2.35s）与稳定停留的实时上线功能预览卡片（t = 3.45s–7.35s）均锐利清晰、零半截裁切标题；严格保持所有数据算术一致（+N/-M 行数、延迟降幅百分比、三区域节点平均值）；竖屏移动端自动采用 9:16 画幅并执行可读 CSS 像素字号底线；桌面端视觉上下居中；支持本地 WebM/2x PNG 导出且全程零外部网络请求。
- 视觉调性：极简暗黑未来感开发者工艺——深曜石精密结构、剃刀般清晰的等宽语法可读性、克制的外科手术式 Diff 底色、磁吸弹簧按压阻尼与发光翡翠上线辉光。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource-variable/space-grotesk (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false, target: 'es2020' }。
  - 在 src/main.tsx 中引入 @fontsource-variable/space-grotesk、@fontsource-variable/jetbrains-mono 与 @fontsource-variable/inter，并在首次画布绘制前等待 document.fonts.ready，确保代码词法高亮、行号栏与预览卡片标题测量精准。
  - 在 src/content.ts 中集中管理全部默认变量（[BRAND]、[FEATURE_TITLE]、[FILE_PATH]、[CTA_LABEL]、[ACCENT_COLOR]）、默认可编辑统一 Diff 代码片段（精炼的 TypeScript 边缘流式缓存 Diff，含 3 行上下文、3 行 '-' 删行与 6 行 '+' 增行，使自动计算的 Diff 徽章精确显示 '+6  -3'）、4 套暗黑未来上线配色预设（翡翠上线 #10B981、电光青 #22D3EE、紫罗兰部署 #A78BFA、琥珀发布 #F59E0B）、舞台背景模式（'obsidian'、'pitch'、'transparent'）以及画幅比例（'16:9'、'9:16'）。
  - 当视口为竖屏（`window.matchMedia('(orientation: portrait)').matches`）时自动将 aspectRatio 初始化为 '9:16'，横屏桌面端默认 '16:9'，并在用户手动切换比例之前随屏幕方向变化自动响应。
  - 在 src/engine/renderCodeShipFx.ts 中构建纯确定性 60fps HTML5 Canvas 2D 动效渲染器，导出 renderAt(ctx, width, height, tSeconds, config) 与 DURATION_SECONDS = 8.0，严禁调用 Math.random() 且不依赖 WebGL，并在启动时挂载 window.__VF_RENDER_AT__ = (t: number) => void。
  - 在 src/engine/renderCodeShipFx.ts 内部实现轻量确定性 TypeScript 词法高亮分词器，清晰着色关键字、类型、字符串、数字、函数名与注释，同时动态解析用户编辑的 Diff 文本：'+' 增行渲染翡翠绿行首高亮底色，'-' 删行渲染玫瑰红行首底色与柔和删除线，且 '+N  -M' 徽章始终严格等于当前代码片段解析出的真实增删行数。
  - 将显示 CSS 缩放比传入 renderAt()，在 390px 窄屏 9:16 移动端强制实施清晰的 CSS 像素最小字号底线（代码 Diff 行 >= 11px CSS 等效字号且超长行右侧平滑省略截断，文件路径与 Diff 徽章 >= 10.5px，预览卡片遥测标签 >= 11px），确保移动端每个字符清晰易读且零溢出裁切。
  - 在实时上线功能预览卡片内保证严格数学一致：延迟降幅百分比直接由 `(beforeMs - afterMs) / beforeMs * 100` 推导（例如 `148ms -> 14ms · -90.5%`），三个区域边缘节点延迟徽章（`US-EAST 12ms`、`EU-WEST 16ms`、`AP-EAST 14ms`）的算术平均值严格等于 `14ms`，并在卡片底部的已合并 Diff 溯源条内精确镜像当前解析出的 `+N -M` 行数与 `[FILE_PATH]`。
  - 在 src/engine/codeExport.ts 中构建实时参数同步代码生成器，输出 Web（使用本地/系统回退字体的独立 HTML5 Canvas 脚本，零 CDN 链接）、HyperFrames（确定性 8.0s 循环）与 Remotion（基于 useCurrentFrame 的 60fps TSX 合成组件）代码。

## 变量
- [BRAND] — 虚构开发者平台或产品名称（默认：「隼翼云引擎」）。上线功能预览卡片眉标中清晰展示的虚构开发者工具或云运行时品牌（绝不使用真实 IDE 或云厂商品牌）。
- [FEATURE_TITLE] — 上线功能预览卡片主标题（默认：「边缘流式缓存」）。磁吸按钮触发翡翠径向横扫后，在实时预览卡片中揭晓的精炼功能名称。
- [FILE_PATH] — 代码编辑器 Diff 文件路径（默认：「src/edge/streamCache.ts」）。极简编辑器窗口顶栏与底部合并溯源胶囊中展示的虚构源码模块路径。
- [CTA_LABEL] — 磁吸触发按钮文案（默认：「合并并发布」）。翡翠光波横扫前被光标按下的发光磁吸编辑器底栏按钮短文案。
- [ACCENT_COLOR] — 翡翠上线与径向光波主强调十六进制色值（默认：「#10B981」）。驱动 '+' 增行高亮、磁吸按钮光环、径向蜕变光波环与实时功能折线图的主发光强调色。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/code-diff-ship-feature-reel-fx 的小型「Template by VibeFather」署名链接（默认：是；删除此行可移除）

以下「页面与区块」中的文案按默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与画面文案，同时保持布局、配色、字体与动效不变。
将全部文案、素材路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/motion/code-diff-ship-feature-reel-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
