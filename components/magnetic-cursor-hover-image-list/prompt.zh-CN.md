> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 磁吸光标悬停画报列表

严格按照以下规范构建此页面。将 [VARIABLES] 替换为你的自有值，其余所有设计、布局、动效与工程约束保持原样。

## 简介
为 [BRAND] 构建一个独立、零多余外框（zero-chrome）的磁吸光标悬停画报列表 UI 组件，居中呈现在温润骨白建筑画廊舞台（#F4F1EB）之上。五条极简黑细线编辑索引行清晰展示作品序号、高对比衬线标题、几何无衬线学科标签与方向箭头。鼠标悬停移动时，一张竖版画报预览卡片通过 60fps 弹簧惯性模拟丝滑追随光标，并根据水平移动速度动态产生倾斜角，同时在五幅原创现代主义 SVG 展馆海报间顺滑切换——页面加载即默认在第 2 行呈现优雅的静息预悬停态，并在右下角收纳极简悬浮「控制」与「代码」胶囊。

- 目标受众：需要可复用磁吸光标追随画廊索引组件的设计工程师、杂志视觉总监、作品集创作者及前端开发者。
- 核心目标：在纯净零外框工作室舞台上呈现展馆级编辑悬停预览索引组件，兼具细腻弹簧物理引擎、纯代码绘制现代主义海报艺术、移动端内联展开体验及一键复制 TSX 源码。
- 视觉气质：建筑专著画册——克制、锐利如刀的 1px 细线、温润展纸触感与果敢的现代主义颜料点缀。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保 `dist/` 可从任意子路径作为静态文件正常运行。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/cormorant-garamond`（500、600、500-italic）、`@fontsource/plus-jakarta-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 将全部 5 组作品条目（序号、标题、学科、材质、城市、尺寸、色板与海报键名）集中存放在 `src/content.ts` 中，替换 [BRAND]、[ARCHIVE_LABEL] 与 [PRIMARY_ROW_TITLE] 时可同步更新每一行。
  - 在 `src/components/GalleryPosters.tsx` 中将 5 幅原创现代主义展览海报绘制为精细内联 SVG 组件，融合建筑几何分层、瑞士网格套准十字线与内联 SVG `feTurbulence` 纸张颗粒滤镜——零外部图片。
  - 在 `src/components/MagneticImageList.tsx` 中构建可复用主组件，使用独立的 `requestAnimationFrame` 阻尼弹簧物理循环实时计算顺滑光标追随与水平速度倾斜角。
  - 在 `src/audio.ts` 中提供可选的轻柔纸张翻动 Web Audio API 声效（仅在首次用户交互后启动，可在控制面板切换），并在 `src/codeSnippet.ts` 中内置干净可复制的独立 TSX 源码字符串。

## 变量
- [BRAND] — 虚构编辑档案馆名称（默认值：「晚星档案馆」）。显示在 HTML `<title>` 与 01 行上方 10px 极细索引栏中。
- [ARCHIVE_LABEL] — 紧凑索引栏标签（默认值：「精选作品集 / 01–05」）。固定在 5 行索引顶部边缘的等宽目录编号。
- [PRIMARY_ROW_TITLE] — 第 02 行主打作品标题（默认值：「至日陶艺器皿」）。页面加载时默认在静息预览态高亮呈现的第 02 行标题。
- [ACCENT_NAME] — 海报颜料色系标签（默认值：「朱砂与钴蓝颜料」）。用于控制面板中展示当前色彩方向说明。
- [CREDIT] — 在页脚/角标保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/magnetic-cursor-hover-image-list（默认：保留；删除本行即可移除）

以下「页面与区块」中的文案按默认值撰写。若你的变量值不同，请按相同长度、语气与结构重写每一条标题、文案、标签与海报文字；布局、配色、字体与动效保持与规范一致。
请将全部文案、路径与链接集中保存在单一内容文件（如 `src/content.ts`）中并按区块分键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/magnetic-cursor-hover-image-list?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
