> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 弹性 KPI 机械滚轮动效工作室

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余设计、布局、动效与工程约束保持原样。

## 简介
面向 [BRAND] 打造的独立原子化 60fps 动效工作室，专注于呈现单一高质感机械 KPI 里程表数字滚轮与发光折线揭示动效。访问者进入页面后，即可在交互式影院舞台上以 60fps 观看 [METRIC_LABEL] 指标卡顺滑滚动锁定至 [METRIC_VALUE]，并可拖动确定性时间轴逐帧预览，在紧凑参数面板中实时编辑指标文案、折线走势、配色主题与弹簧物理参数，一键离线导出 60fps WebM 视频或 2x 透明背景 PNG 帧，并复制干净的多引擎动效代码。

- 目标受众：为产品发布视频、社交媒体短视频及投资人演示文稿制作核心数据亮点的创始人、产品营销人员、视频创作者与设计师。
- 核心目标：让任何用户在 30 秒内完成弹性 KPI 里程表揭示动效的自定义、确定性 60fps 实时预览、真实 WebM 或透明 PNG 导出，以及干净的生产级代码复制。
- 视觉与文案气质：精密暗房级动效仪器——聚焦纯粹、触感扎实、零营销废话，每一像素都服务于核心舞台与参数调校。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`@vitejs/plugin-react`、`@tailwindcss/vite` 及 `build: { sourcemap: false, minify: 'esbuild' }`，确保在静态 CDN 托管环境下所有资源均通过相对路径解析。
  - 在 `src/main.tsx` 中直接本地引入 `@fontsource/space-grotesk`（字重 500、600、700）、`@fontsource/plus-jakarta-sans`（字重 400、500、600）与 `@fontsource/jetbrains-mono`（字重 400、500、600），并在等待 `document.fonts.ready` 就绪后绘制最终锐利的 Canvas 数字。
  - 将项目拆分为不少于 16 个模块化 TypeScript 与 React 文件：`src/main.tsx`、`src/App.tsx`、`src/index.css`、`src/content.ts`、`src/types/motion.ts`、`src/engine/easings.ts`、`src/engine/odometerMath.ts`、`src/engine/sparklineRenderer.ts`、`src/engine/canvasRenderer.ts`、`src/engine/exporter.ts`、`src/engine/codeGenerator.ts`、`src/engine/soundEngine.ts`、`src/hooks/useMotionClock.ts`、`src/components/TopBar.tsx`、`src/components/CinemaStage.tsx`、`src/components/TimelineScrubber.tsx`、`src/components/ParameterSidebar.tsx` 以及 `src/components/CodeDrawer.tsx`。
  - 将全部默认文案、配色预设、折线数据预设与变量默认值集中管理在 `src/content.ts` 中，确保修改变量即可自动同步舞台默认展示、文档标题与生成的代码片段。
  - 在 `renderOdometerFrame(ctx, t, state, width, height, transparent)` 中实现纯确定性 Canvas2D 渲染（`t` 严格位于 `[0, 1]` 区间），使实时播放、时间轴拖拽、60fps WebM 录制与 2x 透明 PNG 截图共享完全一致的渲染管线。
  - 所有锚点交互一律使用 `href="#"` 配合 `onClick` `preventDefault`（严禁使用 `href="./"`），并确保 HTML、CSS、TypeScript 及导出的代码模板中均不包含任何外部 CDN URL。

## 变量
- [BRAND] — 工作室品牌名（默认值：「刻盘工坊」）。显示于极简顶部工具栏标识与 HTML 页面标题中
- [METRIC_LABEL] — KPI 主标题标签（默认值：「年度经常性收入」）。位于影院舞台动态数字上方的指标名称
- [METRIC_VALUE] — 目标 KPI 数值（默认值：「¥4,820,500」）。包含可选货币符号、千分位逗号、小数或单位后缀的目标数字
- [METRIC_DELTA] — 增长变化徽章（默认值：「+38.4% 增速」）。在主标题旁带弹性入场的紧凑变化指示器
- [SUBTITLE] — 底部说明文案（默认值：「企业级工作区净收入持续扩张」）。固定于 KPI 卡片折线下方的简短补充行
- [CREDIT] — 在页脚或代码抽屉底部保留小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/elastic-kpi-odometer-reveal-motion（默认值：保留；删除此行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。当你替换变量值时，请按相同长度、语气与信息结构重写每一处标题、标签与说明文字；布局、色彩、字体与动效规范保持不变。
请将所有文案、资源路径与链接集中存放在单个内容文件（如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

## 设计规范
### 色彩
- 黑曜深空 `#070B0E` — 主工作区背景与深邃影院舞台底色
- 精密机身 `#10171D` — 机械质感 KPI 滚轮卡片表面、顶部工具栏与参数检视面板底色
- 切削边线 `#1E2B34` — 1px 建筑级卡片描边、内嵌数字滚筒凹槽与控件分隔细线
- 荧光翠绿 `#00E5A0` — 主视觉核心发光色：折线描边与填充光晕、增长徽章高亮、时间轴播放进度与主导出按钮
- 熔金琥珀 `#FFB020` — 辅助视觉强调色：滚轮刻度标尺、折线前沿彗星光点与过冲高光闪耀
- 钛白高光 `#F2F7F9` — 高对比度机械滚轮数字、卡片主标题与激活态按钮文字
- 岩灰冷钢 `#8FA4B2` — 次级说明文案、时间轴帧数刻度与参数表单标签

### 字体排版
- 展示标题与滚轮数字：Space Grotesk (OFL)，字重 500/600/700
- 工作室界面正文：Plus Jakarta Sans (OFL)，字重 400/500/600
- 遥测读数与代码：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距体系：桌面端全视口工作室网格（`100dvh`，零冗余外框）：顶部 56px 工具栏，左侧弹性居中影院舞台配 24px 呼吸留白及下方 68px 时间轴控制坞，右侧固定 348px 参数检视栏；移动端（`< 1024px`）自然切换为垂直堆叠布局，影院舞台与时间轴置顶，下方承接全宽参数面板。
- 圆角体系：KPI 卡片外机身 20px，内嵌机械滚轮数字视窗 10px，工作室参数分组卡片 12px，分段切换开关与导出按钮 8px，增长徽章与时间轴滑块手柄采用全胶囊圆角（9999px）。
- 动效规范：由 `requestAnimationFrame` 驱动的确定性 `t in [0, 1]` 60fps 时钟，支持可调周期时长（1.6s 至 5.0s，默认 3.0s）与无缝循环。
- 动效规范：交错机械滚轮滚动（`t = 0.08` 至 `0.72`）：每个数字槽位在多圈 0–9 字符带中顺滑旋转，按从右向左 28ms 逐列交错触发，叠加与角速度成正比的细腻纵向动态模糊条纹，并在精准锁定目标数值前呈现可调弹性弹簧过冲（0% 至 55%）。
- 动效规范：同步三次贝塞尔发光折线揭示（`t = 0.24` 至 `0.80`）：平滑遥测曲线从左向右描边展开，下方铺展荧光翠绿发光渐变填充，曲线前沿跟随明亮的熔金琥珀彗星亮点。
- 动效规范：卡片入场与高光收尾（`t = 0.00` 至 `0.16` 及 `0.64` 至 `0.88`）：卡片轻盈上浮 20px，1px 对角金属光泽扫过边框，增长徽章弹性弹出，折线终点触发环形锁定脉冲。
- 动效规范：当系统开启 `prefers-reduced-motion: reduce` 时，自动循环暂停在稳定的核心展示帧（`t = 0.92`），确保所有数字与折线立即可读，同时保留手动时间轴拖拽与按需重播功能。
- 视觉画面：100% 纯 Canvas2D 程序化视觉工程——具备纵向圆柱高光阴影的内嵌机械滚轮槽、精密微刻度标尺、抗锯齿贝塞尔折线光带、径向环境光晕及锐利 Lucide 矢量界面图标；零外部位图照片或图片资源。

## 页面与区块
### [BRAND] — 弹性 KPI 机械滚轮动效工作室（`index.html`）
1. **紧凑顶部工作室工具栏** — 左侧：内联 SVG 绘制的极简几何表盘徽标，配 [BRAND] 品牌字标及克制的单色徽章「60FPS 原子舞台」。中右侧：快捷 Web Audio 音效开关（「静音」/「音效开」，搭配 Volume2/VolumeX 图标，严格在首次点击后初始化音频上下文）、「代码」抽屉呼出按钮（搭配 Code2 图标）、「PNG 2x」透明帧截取按钮，以及醒目的荧光翠绿「导出 WebM」主操作按钮（录制期间实时显示编码进度百分比）。
   布局：固定 56px 全宽顶栏，背景 `#10171D` 配 1px 底边线 `#1E2B34`，水平 flex 两端对齐，移动端左右内边距 16px、桌面端 24px。在 390px 视口下，次级图标按钮文案自动收起，确保零换行、零水平溢出。
   动效：操作按钮按压呈现干脆的 120ms 触觉回弹（`scale 0.97`），WebM 录制编码期间亮起柔和的翠绿脉冲指示点。
2. **居中原子影院舞台** — 唯一聚焦的实时 HTML5 Canvas2D 视口，呈现悬浮于暗场的 [METRIC_LABEL] 机械 KPI 滚轮卡片、滚动锁定至 [METRIC_VALUE] 的数字滚筒、弹性入场的 [METRIC_DELTA] 徽章、带熔金琥珀顶点信标的 8 点发光贝塞尔折线、微刻度标尺轨与 [SUBTITLE] 底部说明。舞台正上方悬浮紧凑的分段画幅切换器，提供四种实时比例模式：「16:9」（逻辑分辨率 1280×720）、「9:16」（720×1280）、「1:1」（1000×1000）以及「透明」（开启 Alpha 通道并在细腻暗色建筑棋盘格上预览）。
   布局：居中置于左侧主工作区列（`flex-1 min-w-0`），背衬黑曜深空 `#070B0E` 与极细径向点阵。Canvas 通过 CSS `aspect-ratio` 与 `devicePixelRatio`（上限 2）等比缩放，确保 16:9、9:16、1:1 在 1440×900 桌面端一屏完整呈现无滚动，在 390px 移动端宽度内同样完整贴合。
   动效：加载即以 60fps 从 `t = 0` 至 `t = 1` 自动无缝循环播放（开启 `prefers-reduced-motion` 时停留在定格英雄帧）。单击画布切换播放/暂停；双击立即归零重播。
3. **确定性时间轴拖拽控制坞** — 紧贴影院舞台下方：播放/暂停按钮、归零重播按钮、循环播放开关、映射归一化进度 `t in [0, 1]` 的自定义可拖拽横向时间轴（带「卡片」「滚轮」「折线」「锁定」四个阶段刻度标记）、等宽字体实时帧数读数（如 `108 / 180 · 60 FPS`）以及当前时长读数（`1.80s / 3.00s`）。
   布局：与舞台同宽的玻璃描边控制坞（底色 `#10171D`、1px `#1E2B34` 边框、12px 圆角），移动端按钮保持 `>= 44px` 触控热区，支持全指针与触屏平滑拖拽定位。
   动效：60fps 顺滑推进的荧光翠绿进度条，播放头经过各编排阶段节点时点亮熔金琥珀里程碑微点；拖拽时间轴可零延迟实时更新 `renderOdometerFrame`。
4. **实时参数检视侧边栏** — 划分为四个紧凑且即时生效的参数组，与舞台双向实时联动：（1）快捷预设条（4 组精选 KPI 预设：默认 [METRIC_LABEL] / [METRIC_VALUE]、「活跃席位 · 92,450」、「延迟骤降 · -64.8ms」与「日均事件 · 1.28B」——点击即刻填入并从 `t = 0` 重播）；（2）指标文案输入框，支持实时修改主标题（[METRIC_LABEL]）、目标数值（[METRIC_VALUE]）、增长徽章（[METRIC_DELTA]）与底部说明（[SUBTITLE]）；（3）视觉风格控制，内置 4 套主题色板（「翠绿遥测」「钴蓝脉冲」「红外跃迁」「象牙钟表」）、自定义主色与强调色 HEX 取色器、折线曲线形态选择（「突破拉升」「复利增长」「阶梯跃升」「触底反弹」）以及卡片光晕强度滑块；（4）运动物理参数，包含周期时长滑块（1.6s–5.0s）、缓动曲线选择（「弹性弹簧」「机械五次方」「锐利指数」「沉稳阻尼」）、过冲幅度滑块（0%–55%）以及滚轮旋转圈数切换（1x / 2x / 3x）。
   布局：桌面端（`>= 1024px`）固定 348px 可滚动右侧检视栏，以 1px `#1E2B34` 竖线分隔；移动端与平板端（`< 1024px`）顺滑折叠至时间轴控制坞下方成为全宽堆叠控制区，零水平溢出。
   动效：切换预设、色板或缓动曲线时提供细腻的激活描边反馈，音效开启状态下同步触发轻脆机械棘轮声。
5. **多引擎代码导出抽屉** — 点击顶部工具栏「代码」按钮滑出的代码工作台，提供三个可切换引擎标签页：「HTML + GSAP」、「Remotion TSX」与「React Motion」。每个标签页均按用户当前的指标标题、目标数值、变化徽章、说明文案、所选 HEX 色板、周期时长、缓动函数与过冲参数动态生成完整可直接落地的代码——仅使用本地 npm 导入（`import gsap from 'gsap'`、`import { useCurrentFrame, spring } from 'remotion'`、`import { motion } from 'motion/react'`），严禁出现任何外部 CDN 链接。配备一键「复制代码」按钮及勾选反馈，并在底部保留极简 [CREDIT] 署名链接位。
   布局：桌面端右侧滑出抽屉（最大宽度 620px），390px 移动端全屏覆层，底色 `#0B1116`，13px JetBrains Mono 等宽代码区带行号，横向滚动严格隔离在 `<pre>` 代码容器内，支持按 `Escape` 键关闭。
   动效：220ms `cubic-bezier(0.22, 1, 0.36, 1)` 顺滑滑入并叠加背景虚化暗场，复制成功后瞬时切换为「已复制」状态徽章。

## 素材
- font：本地安装 `@fontsource/space-grotesk`、`@fontsource/plus-jakarta-sans` 与 `@fontsource/jetbrains-mono`（OFL-1.1），在 `src/main.tsx` 中本地导入；严禁任何外部字体 CDN 请求。
- icon：使用 `lucide-react`（ISC 许可）呈现工作室工具栏、播放控制、导出按钮、音效开关与代码抽屉图标；[BRAND] 极简几何表盘徽标以纯内联 SVG 绘制。
- image：所有影院舞台视觉元素——机械 KPI 滚轮卡片、内嵌圆柱数字滚筒、立体高光渐变、三次贝塞尔折线、熔金琥珀彗星光点、径向环境光晕与透明棋盘格底纹——均通过 HTML5 Canvas2D 纯代码程序化绘制，零外部位图文件。

## 禁忌事项
- 严禁在 `index.html`、CSS、TypeScript 或生成的 HTML+GSAP / Remotion TSX / React Motion 代码片段中出现任何外部 CDN URL（禁止 `cdn.jsdelivr.net`、`unpkg.com`、`cdnjs.cloudflare.com`、`esm.sh`、`fonts.googleapis.com` 等）。
- 严禁使用 `href="./"` 或裸目录链接；所有工作室交互均使用 `href="#"` 配合 `preventDefault` 或原生 `<button>` 元素。
- 除可选页脚 [CREDIT] 署名槽外，界面内不得提及 VibeFather，严禁出现「Vibe Motion」字样，也不得提及任何第三方动效平台或竞品。
- 严禁在默认指标、预设项或界面外框中出现真实公司名、股票代码、高辨识度商用硬件边框、操作系统窗口外观或任何公历日期与年份。
- 严禁将其改写为多区块营销落地页；整个产品必须始终聚焦于原子化单动效 60fps 影院舞台与参数工作室。
- 严禁伪造 WebM 或 PNG 导出：必须通过 `canvas.captureStream(60)` 搭配 `MediaRecorder` 实现真实离线 60fps 单周期（`t = 0..1`）WebM 录制（兼容 vp9/vp8 编码回退），并通过离屏 2x Canvas2D `toBlob('image/png')` 实现真实透明 PNG 下载。
- 生产构建严禁输出 source map（`sourcemap: false`），且 `dist/` 总大小不得超过 20 MB。
- 严禁在用户首次点击交互前启动 Web Audio，严禁忽略 `prefers-reduced-motion` 系统偏好。
- 严禁在 390×844 移动端或 1440×900 桌面端出现水平溢出或按钮裁切，并保证控制台零报错。

---
— 提示词由 VibeFather 原创出品 · https://vibefather.ai/t/elastic-kpi-odometer-reveal-motion · CC BY-NC 4.0（非商业使用；商业用途需持有 VibeFather Pro 授权）· 下架申诉：https://vibefather.ai/takedown
