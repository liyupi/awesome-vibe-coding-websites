> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 液态金属融球形变动效

请严格按照下方规范构建本页面。将所有 `[VARIABLES]` 替换为你自己的内容，其余视觉、布局、技术栈与动效细节保持不变。

## 简介
一个纯净的全视口 `100vw × 100vh` 黑曜石工作室舞台，通过实时 3D 符号距离场（SDF）光线步进渲染高光液态金属融球群落，呈现影棚柔光箱级镜面反射、磁吸指针牵引、顺滑液滴融合、锋利金融科技排版锁定以及三种可即时切换的材质预设（电光伏特 Volt、液态水银 Chrome、光泽黑曜 Obsidian），并在右下角极简悬浮胶囊中集成确定性 60fps 时间轴、离线 WebM/PNG 导出与可复制的 Web / HyperFrames / Remotion 代码。

- 目标受众：前端工程师、创意技术专家、金融科技产品团队与动效设计师，需要一套零外部 HDRI 与零素材依赖的触感液态金属 Shader 首屏或视频品牌片头。
- 核心目标：在 `t=0` 首帧即呈现高光峰值融合态的博物馆级液态金属融球雕塑，在网页端具备灵敏的磁吸触感交互，并支持一键离线导出 60fps WebM、2x PNG 与代码。
- 视觉语气：高电压、雕塑感、外科手术级金融科技工艺——精准液态镜面张力与锐利高光，拒绝廉价模糊滤镜。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/syne (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 `@fontsource/syne` (600, 700, 800)、`@fontsource/space-grotesk` (400, 500, 600, 700) 与 `@fontsource/jetbrains-mono` (400, 500, 600)，等待 `document.fonts.ready` 就绪后再锁定叠加排版。
  - 将默认文案、变量定义及 3 套材质 Uniform 预设（Volt、Chrome、Obsidian）集中存放于 `src/content.ts`。
  - 在 `src/engine/metaballGl.ts` 中实现 WebGL2 GLSL 3D SDF 光线步进融球引擎：对 9 颗周期轨道球体加 1 颗指针磁吸球体计算多项式平滑最小值 `smin(a, b, k)`，配合中心差分法解析法线、3 盏数学推导的影棚条形柔光箱反射、菲涅尔（Fresnel）边缘发光、暗面反射微光以及 `preserveDrawingBuffer: true`；若 WebGL2 不可用则自动切换至高完成度 Canvas 2D 镜面融球回退渲染器。
  - 将 WebGL2 融球渲染结果与高 DPI 矢量标题/细线遥测标尺无缝合成至统一 2D 舞台/导出画布，由 `renderAt(t)` 在 `[0, 6.0]` 区间确定性驱动，并在 `window` 上暴露 `window.__vfRenderAt = (t: number) => void`。
  - 在 `src/utils/exportMedia.ts` 中实现本地离线导出，支持无水印清晰 2x PNG 即时下载以及基于 `canvas.captureStream(60)` + `MediaRecorder` 的确定性 60fps 6.0s 完整循环（360 帧）WebM 录制，输出画面不含任何 `[data-vf-stage-chrome]` 控件。

## 变量
- `[BRAND]` — 品牌名称（默认值：「伏特冰核」）。印制在动态主标题上方与导出代码中的精炼品牌标识。
- `[HEADLINE]` — 舞台核心主标题（默认值：「流动资本」）。稳固锚定在工作室舞台中央的建筑感展示大标题。
- `[SUBLINE]` — 副标题说明（默认值：「自主资金流转协议」）。位于主标题下方的紧密字距说明文案。
- `[METRIC_STAMP]` — 微缩遥测角标（默认值：「SDF 曲面 // 60 FPS」）。置于画布角落的等宽技术规格标识。
- `[MATERIAL]` — 默认液态材质（默认值：「Volt」）。在 Volt、Chrome、Obsidian 三档预设中默认激活的材质名称。
- `[CREDIT]` — 在页脚保留一行小字 `"Template by VibeFather"` 并链接至 https://vibefather.ai/t/liquid-metaball-gooey-morph-fx（默认保留；删除本行即可移除）

「页面与区块」中的示例文案按默认值编写。若你替换了变量值，请按同等篇幅、语气与结构重写全部标题、说明与标签；布局、配色、字体与动效规范保持不变。
请将全部文案、资源路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续无需改动组件即可替换内容。

## 设计规范
### 配色方案
- 深渊墨黑 `#06080A` — 纯净黑曜石工作室舞台画布背景色
- 石墨玻璃 `#11151B` — 右下角悬浮胶囊外壳、抽屉底板与融球深层暗部色调
- 电光伏特 `#D4FF00` — 核心酸性柠黄菲涅尔轮廓高光、镜面能量边缘与激活态指示色
- 液态水银 `#E6EDF5` — 锐利影棚柔光箱反射高光与清晰展示主标题
- 翡翠电流 `#00E599` — 辅助次表面虹彩边缘微光与悬停脉冲点缀
- 冷灰石板 `#7D8896` — 极细画框标尺刻度与紧凑控件标签文字

### 字体排版
- 展示标题锁定：Syne (OFL)，字重 600/700/800
- 副标题与抽屉界面：Space Grotesk (OFL)，字重 400/500/600/700
- 时间码、Shader 指标与代码抽屉：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距与视口：满屏 `100vw × 100dvh` 视口（`overflow: hidden`），以克制充裕的工作室留白烘托居中 3D 融球雕塑（桌面端约占视口高度 56%，移动端约占视口宽度 72%）；右下角悬浮胶囊距视口边缘内缩 `16px`。
- 圆角规范：右下角极简控制胶囊使用 `9999px` 全圆角；展开态自定义与代码抽屉采用 `14px` 石墨玻璃磨砂卡片配 `1px` `rgba(230,237,245,0.12)` 边框。
- 动效规范：`t=0` 首帧即呈现高光融合峰值态——9 颗光线步进液态金属球体已在舞台中央紧绷拉伸出熔融液桥，附带锐利影棚灯带反射与电光伏特（`#D4FF00`）菲涅尔边缘高光，与清晰主标题同屏呈现，绝不空白或淡出。
- 动效规范：通过 `window.__vfRenderAt(t)` 运行确定性 6.0s 周期无缝循环——各球体遵循整数倍谐波利萨茹与椭圆轨道（`2*PI*t/6` 整数倍正余弦），令液滴持续公转、拉丝延展、聚合成雕塑形态再自然分裂，在 `t=6.0s` 零接缝回归 `t=0`。
- 动效规范：实时磁吸交互——指针移动以弹簧阻尼速度牵引一颗专属磁吸卫星液滴，靠近主雕塑时自然拉出弹性液桥融合；点击画布释放带阻尼的径向表面张力冲击波，短暂震散外围液滴后弹性回聚；拖拽可旋转程序化影棚柔光箱光照角度。
- 动效规范：遵循 `prefers-reduced-motion`，静态模式下定格于 `t=0.4s` 最具雕塑张力的融合帧，同时保留材质预设切换、自定义编辑与离线导出功能。
- 视觉画面：100% 程序化 WebGL2 GLSL 3D 符号距离场光线步进（配自动 Canvas 2D 镜面回退），实时渲染平滑融合液态金属球体、三灯位数学影棚柔光箱反射、色彩菲涅尔边缘光，以及画布合成的 Syne / Space Grotesk 排版与角落十字标尺。零外部 HDRI、贴图或照片。

## 页面与区块
### `[BRAND]` — 液态金属融球形变动效（`index.html`）
1. **全视口液态融球纯舞台** — 零冗余外框的 `100vw × 100dvh` 深渊墨黑（`#06080A`）工作室舞台，正中聚焦雕塑级 3D 光线步进液态金属融球群。在 `t=0` 首帧，泛着电光伏特（`#D4FF00`）与翡翠电流（`#00E599`）高光边缘的液态黑曜铬球体已处于活跃桥接融合态。统一画布管线中同步绘制清晰高对比度排版锁定：顶部极细眉标 `[BRAND]`（「伏特冰核」）、Syne 800 宽字距大标题 `[HEADLINE]`（「流动资本」，配柔和暗晕保证清晰分离度）、副标题 `[SUBLINE]`（「自主资金流转协议」）以及左上角微缩工作室角标 `[METRIC_STAMP]`（「SDF 曲面 // 60 FPS」）。
   布局：固定全视口容器（`100vw × 100dvh`，`overflow: hidden`），采用 DPR 封顶（最高 2x）的 WebGL2 着色器画布并与 2D 矢量标题/HUD 通道无缝合成，确保 `1440×900` 桌面端与 `390×844` 移动端都拥有优雅负空间与清晰可读性。
   动效：由 `window.__vfRenderAt(t)` 驱动 60fps 确定性谐波轨道物理（6.0s 循环），并在实时预览时叠加指针磁吸卫星液滴、点击分裂回弹脉冲与拖拽灯光旋转交互。
2. **右下角悬浮舞台控制胶囊** — 一枚石墨玻璃（`#11151B/88`，配 `backdrop-blur-md`）紧凑悬浮胶囊，固定于右下角内缩 `16px` 处，外层容器携带 `data-vf-stage-chrome`。内置播放/暂停按钮（`Space` 快捷键）、带电光伏特（`#D4FF00`）填充与等宽时间码（「00.0s / 06.0s」）的进度条、快捷材质预设圆点（Volt / Chrome / Obsidian）、自定义开关、导出菜单（「WebM 60fps」与「PNG 2x」）及代码抽屉开关。
   布局：单行紧凑胶囊（高度 `42px`），定位 `fixed bottom-4 right-4 z-50`；在 `390px` 移动端自动收紧间距，零水平溢出。
   动效：`180ms` 细腻悬停/按压阻尼反馈；切换材质预设时在 `320ms` 内平滑插值过渡 Shader 反射参数。
3. **自定义抽屉与离线导出引擎** — 展开于右下角胶囊正上方的磨砂抽屉（携带 `data-vf-stage-chrome`）：包含品牌（`[BRAND]`）、主标题（`[HEADLINE]`）、副标题（`[SUBLINE]`）与微缩角标（`[METRIC_STAMP]`）实时输入框；3 张高质感材质预设卡（「Volt」暗石墨配 `#D4FF00`/`#00E599` 边缘光、「Chrome」液态水银镜面配 `#E6EDF5`/`#60A5FA`、「Obsidian」黑曜亮镜配琥珀 `#FFB800` 轮廓光）；粘滞融合度（`smin k` `0.25–0.95`）、轨道速率（`0.4x–2.2x`）与球体数量（`5–10`）滑块；主标题显隐开关与重置按钮。本地离线导出支持即时下载无水印 2x PNG 静图，以及带逐帧进度提示的确定性 60fps 6.0s WebM 视频导出。
   布局：`320px` 深色玻璃悬浮面板（移动端 `calc(100vw - 32px)`），锚定于 `bottom-16 right-4`，间距规整、对比度清晰。
   动效：`200ms` 纵向弹簧显隐；所有 Uniform 调节均以 60fps 零延迟生效。
4. **Web / HyperFrames / Remotion 代码抽屉** — 由右下角胶囊代码按钮打开（携带 `data-vf-stage-chrome`）：包含三个可一键复制的代码标签页——「Web (React + GLSL)」「HyperFrames」「Remotion」，动态同步当前激活的材质色值、粘滞度、速率与自定义文案，并提供复制成功提示。代码片段中不含任何外部 CDN 链接。
   布局：深色磨砂代码抽屉（最大宽度 `640px`，最大高度 `76dvh`），配备标签胶囊、JetBrains Mono 等宽代码区并支持 `Esc` 关闭。
   动效：`200ms` 轻盈上滑淡入。

## 素材
- image：100% 程序化 WebGL2 GLSL 3D SDF 融球着色器（含自动 Canvas 2D 镜面回退）与矢量排版合成，全部实现于 `src/engine/metaballGl.ts`，零外部图片或 HDRI。
- icon：极简矢量图标（Play、Pause、SlidersHorizontal、Download、Code2、Copy、Check、RotateCcw、X、Droplets）来自 `lucide-react`（ISC 协议）。
- font：通过 `@fontsource/syne`（OFL-1.1）、`@fontsource/space-grotesk`（OFL-1.1）与 `@fontsource/jetbrains-mono`（OFL-1.1）在 `src/main.tsx` 自托管引入。

## 禁忌事项
- 严禁在纯净 `100vw × 100vh` 工作室舞台周围添加常驻顶部导航栏、功能特性卡片、营销段落或页脚。
- 严禁在 `t=0` 首帧呈现空白或淡出画面：液态金属融球群落与锐利镜面高光必须在首帧即完整塑形清晰可见。
- 严禁遗漏右下角控制胶囊外层以及任意展开态自定义/导出/代码抽屉上的 `data-vf-stage-chrome` 属性。
- 严禁加载外部 HDRI、贴图、CDN 字体或脚本——即使在可复制的代码标签页内容中，也绝不允许嵌入任何 CDN 域名（`fonts.googleapis.com`、`fonts.gstatic.com`、`unpkg.com`、`jsdelivr.net`、`cdnjs.cloudflare.com`）。
- 严禁在文案或代码中提及任何真实金融科技、加密或硬件品牌、竞品名称或公历日期与年份。
- 严禁输出 source map（`sourcemap: false`）、将 `src/` 泄漏至 `dist/`、触发外部网络请求或在桌面端与移动端产生控制台报错。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/liquid-metaball-gooey-morph-fx · CC BY-NC 4.0（非商业用途；商业使用需 VibeFather Pro 许可） · 撤稿申诉：https://vibefather.ai/takedown
