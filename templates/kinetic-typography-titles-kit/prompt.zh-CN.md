> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 动态排版标题动效套件

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余规范保持不变。

## 简介
为「[STUDIO_NAME]」构建一个交互式 **16 模块确定性动态排版动效工作室**，默认在画布中预览主标题「[HEADLINE_TEXT]」及眉标「[KICKER_TEXT]」。工作室布局包含：利落的左侧模块库（共 `16` 款动态片头，按 `遮罩显影 / 瑞士网格 / 编辑衬线 / 科技解码` 四类分组）；居中的 **60fps 确定性 Canvas 舞台**（支持 `16:9` / `9:16` / `1:1` 画幅比例切换、`深色 / 浅色 / 透明 Alpha 棋盘格` 背景切换，以及帧级精准可拖拽时间轴 `0.00s – 3.50s`，配备播放/暂停/循环与帧计数器 `000–210`）；右侧属性检查器面板支持主标题/眉标实时编辑、强调色预设、速度/缓动调参、**导出 60fps WebM 视频**（基于画布 `MediaRecorder`）、**导出 2x PNG 单帧**，以及 **三标签代码导出器（`HTML + GSAP / HyperFrames` · `Remotion TSX` · `AI 动效提示词`）**。全部 16 款标题模块均通过纯确定性函数 `renderTitleAt(ctx, width, height, progress, params)` 干净渲染（零 `Date.now()`、零无种子随机数）：分行拉幕升起（Split-Line Curtain Rise）、编辑衬线字距绽放（Editorial Serif Tracking Bloom）、瑞士十字准星擦除（Swiss Crosshair Wipe）、等宽字形乱码解码（Monospace Glyph Scramble Decode）、错落词组印章落位（Staggered Word Stamp）、弹性缎带拉伸（Elastic Ribbon Stretch）、动态遮罩框滑入（Kinetic Mask Box Slide）、双轴镜像翻转（Dual-Axis Mirror Flip）、胶片帧计数片头（Film-Frame Counter Opener）、横向跑马灯锁定（Horizontal Ticker Lockup）、透视倾斜重击落位（Perspective Tilt Slam）、墨迹笔刷遮罩显影（Ink-Reveal Brush Mask）、粗野主义色块盖印（Brutalist Block Stamp）、极简细线底划线（Minimal Hairline Underline）、色差偏移闪现（Chromatic Offset Flash）以及章节数字分裂切入（Chapter Numeral Split）。

- 受众：视频创作者、动效设计师、SaaS 营销人员，以及使用 HyperFrames 或 Remotion 的 AI 视频制作者。
- 目标：让任何人都能即时预览、定制并导出 60fps 视频，或一键复制 16 款动态标题片头的确定性 GSAP/Remotion 代码。
- 语气：广电级动效设计工作站质感——曜黑监视器机身、锐利展示排版与帧级精准时码。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/syne (OFL)、@fontsource/space-grotesk (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入并自托管全部 `@fontsource` 字体包；零外部字体或 CDN 请求。
  - 架构拆分为 18 个以上模块化文件，覆盖 `src/motion/`（`easings.ts` 三次贝塞尔/弹簧数学、`seededRng.ts` 确定性伪随机数、`titleBlocks.ts` 16 个纯函数 `renderAt(ctx, w, h, t, params)` 渲染器、`codeGenerators.ts` 动态 HTML+GSAP / Remotion TSX / AI 提示词生成器）、`src/export/`（`videoRecorder.ts` 60fps Canvas MediaRecorder WebM 与 2x PNG 快照）以及 `src/components/`（`BlockSidebar.tsx`、`StageCanvas.tsx`、`TimelineBar.tsx`、`InspectorPanel.tsx`）。
  - 播放头初始位置设为 `progress=0.58`（入场中段最佳展示帧）并平滑播放，确保首屏截图即刻呈现饱满锐利的动态排版。
  - 在任何可复制代码片段（HTML+GSAP / Remotion TSX / CSS）中，始终使用干净的 ESM 包导入语句（例如 `import gsap from 'gsap'` 或 `import { useCurrentFrame, interpolate } from 'remotion'`），绝不在源码任何位置写入外部 CDN URL（禁止出现 jsdelivr、unpkg、cdnjs 或 fonts.googleapis 字符串）。
  - 零控制台报错、零公历年份、零受保护商标品牌名、零 `<a href='./'>` 链接。确保在 1440x900 桌面端与 390x844 移动端视口下均具备利落的响应式布局。

## 变量
- [STUDIO_NAME] — 动效工作室名称（默认：「字动工坊」）。工作室字标名称
- [HEADLINE_TEXT] — 默认主视觉标题（默认：「交付不设边界」）。渲染于画布中央的主动态标题
- [KICKER_TEXT] — 默认眉标文案（默认：「系列 04 · 动效规范」）。上方小型眉标文字
- [CREDIT] — 在页脚保留一个轻量的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/kinetic-typography-titles-kit（默认：是；删除此行即可移除）

「页面与区块」中的示例文案均基于默认值编写。如你替换了变量值，请按同等篇幅、语气与结构重写所有标题、段落、标签与画面内容；布局、配色、字体与动效保持原规范不变。
请将全部文案、素材路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名索引，便于后续无需修改组件即可替换内容。

## 设计规范
### 色彩
- 监视器曜黑 `#080B11` — 工作站外框与深色舞台背景
- 机架面板灰 `#111622` — 侧边栏与属性检查器面板表面
- 影棚粉笔白 `#F8FAFC` — 主动态展示标题字形
- 时码薄荷绿 `#34D399` — 激活态播放头时间轴与主导出 CTA
- 信号琥珀黄 `#F59E0B` — 高亮强调与动态分割线

### 字体排版
- 展示标题：Syne (OFL)，字重 700/800
- 正文内容：Space Grotesk (OFL)，字重 400/500/600
- 等宽数据：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：紧凑三栏式非线性编辑（NLE）工作站：左侧 260px 预设栏、居中自适应舞台、右侧 300px 属性检查器。
- 圆角：监视器画布圆角 14px，预设卡片与检查器输入框圆角 10px。
- 动效：纯确定性 60fps Canvas `renderAt(t)` 逐帧渲染，零时间漂移
- 动效：支持在 0–210 帧区间内实时拖拽预览
- 视觉与图像：基于 HTML5 Canvas 的纯程序化矢量排版与利落编辑构图；零外部图片。

## 页面与区块
### 动态排版标题动效套件（`index.html`）
1. **16 款动态标题预设库** — 可筛选的左侧边栏，列出全部 16 款动态标题动效，并配以动态缩略预览与分类胶囊标签。
   布局：左侧 260px 可滚动预设栏
2. **60fps 确定性舞台与时间轴** — 居中的 16:9/9:16/透明 Alpha 预览监视器，支持播放/暂停、帧级精准播放头与时码读数。
   布局：居中自适应监视器 + 底部时间轴拖拽条
3. **实时编辑、WebM 导出与代码面板** — 支持主标题/眉标/配色实时调控、WebM 与 PNG 导出按钮，以及三标签确定性代码导出器。
   布局：右侧 300px 工作室属性检查器

## 素材
- 字体：通过 Vite 本地打包自托管的 `@fontsource` OFL 开源字体。
- 图标：锐利的 `lucide-react` ISC 矢量图标，搭配纯程序化 Canvas/WebGL/SVG 动效渲染。

## 禁忌事项
- 严禁包含任何外部 CDN URL（jsdelivr、unpkg、cdnjs、fonts.googleapis），即使在可复制的代码字符串内亦不可出现。
- 严禁使用真实注册商标公司/产品名称或公历年份。
- 严禁在帧渲染逻辑中使用无种子的 `Math.random()`；所有动效模块必须是关于时间 `t` 的纯确定性函数。
- 严禁在代码导出器中写入 CDN `<script>` 标签；始终使用干净的 ES 模块导入。

---
— 提示词由 VibeFather 原创 · https://vibefather.ai/t/kinetic-typography-titles-kit · CC BY-NC 4.0（非商业免费使用；商业用途需 VibeFather Pro 授权）· 版权移除申请：https://vibefather.ai/takedown
