> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# UI 光标点击与教程快捷键高亮动效

请严格按照下方规范构建本站点。将 [VARIABLES] 替换为你自己的内容，其余视觉、布局、动效与工程细节保持一致。

## 简介
一套纯粹舞台呈现的 60fps 软件教程光标点击涟漪、光学聚光环与磨砂玻璃快捷键 HUD 叠加动效工作室，支持浅色宁静工作台、黑曜深色舞台与透明 Alpha 三种画布背景、Web Audio 机械按键与鼠标轻击拟音、本地无水印 60fps WebM 与 2x PNG 导出，以及参数同步的 Web / HyperFrames / Remotion 代码导出。

- 目标受众：产品营销人员、开发者布道师、技术讲师与制作软件演示视频和发布宣传片的独立开发者。
- 核心目标：以占据 85%+ 视口空间的单一高辨识度 60fps 光标点击与快捷键 HUD 动效为核心舞台，零干扰呈现并支持实时文案自定义、透明通道 WebM/PNG 本地导出与代码复用。
- 语气与气质：克制、光学感、极简、瑞士平面级软件教程质感，以电光钴蓝点缀与细腻磨砂玻璃景深构成清晰视觉焦点。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化与架构要求：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态资源相对路径加载且不输出 Source Map。
  - 在 `src/main.tsx` 本地引入 `@fontsource/plus-jakarta-sans`（字重 500、600、700）、`@fontsource/inter`（字重 400、500、600）与 `@fontsource/jetbrains-mono`（字重 500、600），并在首次 Canvas 绘制前等待 `document.fonts.ready`。
  - 将默认工作台文案、3 拍快捷键编排步骤、主题配置与光标强调色样本统一维护在单一 `src/content.ts` 文件中。
  - 在 `src/engine/renderCursorFx.ts` 中实现纯确定性 Canvas 渲染器，暴露 `renderAt(ctx, width, height, tSeconds, config)`，确保 60fps 实时播放、时间轴拖动、透明 2x PNG 快照与 60fps WebM `MediaRecorder` 导出像素级一致。
  - 在 `src/engine/sound.ts` 中通过 Web Audio API 合成轻脆机械键帽按压与光学鼠标点击拟音，严格仅在用户点击交互后解锁音频上下文。
  - 在 `src/engine/codeExport.ts` 中实现参数实时同步的 Web (Canvas/JS)、HyperFrames 与 Remotion 代码片段生成器。

## 变量
- [BRAND] — 工作台示例标题（默认：「苍隼笔记」）。显示在可选极简教程 UI 预览层中的虚构协作工具名称。
- [SHORTCUT_1] — 第一组快捷键（默认：「Cmd + K」）。第 1 拍显示的键帽组合，使用 `+` 分隔（如 Cmd + K）。
- [ACTION_1] — 第一拍操作提示文案（默认：「打开命令面板」）。伴随第 1 拍点击涟漪弹出的简短操作说明。
- [SHORTCUT_2] — 第二组快捷键（默认：「Shift + P」）。第 2 拍显示的键帽组合，使用 `+` 分隔。
- [ACTION_2] — 第二拍操作提示文案（默认：「发布工作空间」）。伴随第 2 拍点击涟漪弹出的简短操作说明。
- [SHORTCUT_3] — 第三组快捷键（默认：「Alt + E」）。第 3 拍显示的键帽组合，使用 `+` 分隔。
- [ACTION_3] — 第三拍操作提示文案（默认：「导出矢量资源包」）。伴随第 3 拍点击涟漪弹出的简短操作说明。
- [CREDIT] — 在展开的抽屉底部保留小号「Template by VibeFather」链接，指向 https://vibefather.ai/t/ui-cursor-click-tutorial-highlight-fx（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值编写。当你的变量值不同时，请按相同长度、语气和结构重写全部标签与提示文案，同时保持布局、色彩、排版与动效规范不变。
将全部文案、资源路径与链接集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

## 设计规范
### 色彩
- 宁静雪白舞台 `#F3F5F8` — 默认日光工作台画布底色，保持清澈光学中性感
- 光学玻璃纯白 `#FFFFFF` — 工作台示例卡片表面与磨砂立体键帽顶面
- 电光钴蓝 `#2563EB` — 主强调色，用于同心点击冲击波、光标聚光环与当前目标高亮描边
- 光学青雾 `#06B6D4` — 辅助强调色，用于贝塞尔速度尾迹与玻璃边缘镜面高光
- 石墨深墨 `#111827` — 高对比度光标核心填充、键帽字符与主要界面标签
- 板岩冷灰 `#64748B` — 次级工作台元信息、精细坐标刻度与未激活控件标签
- 黑曜暗夜舞台 `#0D1117` — 深色模式预设画布底色，便于录制暗色软件教程叠加层

### 字体
- 提示标签与预览展示体：Plus Jakarta Sans (OFL)，字重 500/600/700
- 工作台界面无衬线：Inter (OFL)，字重 400/500/600
- 键帽与时间码等宽体：JetBrains Mono (OFL)，字重 500/600

### 布局与动效
- 间距：全视口 `100vw x 100dvh` 零滚动工作室画布；动效画幅清爽占据 85%+ 视口空间（默认 16:9 宽屏，可选切换 1:1 与 9:16），桌面端安全内边距 >= 24px、移动端 >= 12px，确保在 1440x900 与 390x844 下零裁切。
- 圆角：外层工作台卡片 22px、交互预览磁贴 14px、立体雕刻键帽 12px、磨砂快捷键 HUD 胶囊 18px、聚光环与底部控制胶囊 9999px、可折叠抽屉 16px。
- 动效：基于 9.0s 无缝 3 拍编排循环的 60fps 确定性 `renderAt(t)` 时间轴（开启 `prefers-reduced-motion` 时静帧定格在 `t = 1.45s` 的第 1 拍点击涟漪与按下键帽标志瞬间）。
- 动效：弹性精密光标沿三次贝塞尔样条曲线在 3 个交互目标间滑行，随速度平滑倾斜至多 +/-12 deg，身后拖曳渐细的钴蓝至光学青速度丝带。
- 动效：每次拍点点击时，光标在 260ms 内完成弹性按压回弹（缩放 `1.0 -> 0.82 -> 1.04 -> 1.0`），同时向外扩散 3 圈错峰电光钴蓝冲击波涟漪与柔和的圆形光学聚光晕。
- 动效：磨砂玻璃快捷键 HUD 解析 `[SHORTCUT_1..3]` 绘制立体倒角键帽，并在对应拍点真实下压 3px 同时点亮电光钴蓝底光。
- 动效：在画布任意位置手动点击可额外触发一次瞬时涟漪波纹，同时不破坏主时间轴的确定性。
- 图像与视觉：100% 代码绘制的高清 DPR HTML5 Canvas 光学工作室视觉：利落矢量光标与微阴影、带顶部镜面高光线的半透明立体键帽、平滑抗锯齿贝塞尔尾迹丝带以及极简工作台预览控件，零外部图片。

## 页面与区块
### [BRAND] — UI 光标点击与教程快捷键高亮动效（`index.html`）
1. **全视口确定性光标与键帽 Canvas 舞台** — 铺满 `100vw x 100dvh` 统一工作室底色（默认宁静雪白 `#F3F5F8`、深色黑曜舞台 `#0D1117`，或在透明 Alpha 模式下呈现建筑棋盘格预览，实际导出的 WebM 与 PNG 完整保留真实 Alpha 透明通道）。居中并占据 85%+ 视口的是高 DPR HTML5 Canvas 动态舞台。当「UI 预览层」开启时（默认开启），画面呈现原创极简 [BRAND] 协作工作台卡片，内含命令搜索栏、发布按钮与矢量导出芯片三处交互目标（零真实操作系统红黄绿窗口按钮、零公历日期/年份、零真实品牌 Logo），在光标抵达时产生微抬升悬停与按压阻尼反馈。关闭「UI 预览层」（或切换透明叠加模式）后，仅在纯透明画布上渲染精密光标、速度尾迹、聚光晕、同心电光钴蓝点击涟漪、浮动操作提示胶囊（`[ACTION_1..3]`）与磨砂玻璃快捷键 HUD（`[SHORTCUT_1..3]`），可直接叠加至任意录屏视频。页面加载即处于 `t = 1.2s` 附近的高识别动态瞬间，首屏立现钴蓝点击波纹、聚光环与立体「Cmd + K」键帽胶囊。点击舞台任意位置还可即时触发交互波纹。
   布局：固定全视口居中弹性舞台（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 sm:p-6`）。Canvas 按 16:9（默认）、1:1 或 9:16 比例在视口安全区内动态适配，全 `devicePixelRatio` 渲染，在 1440x900 与 390x844 下绝不裁切或横向溢出。
   动效：60fps `requestAnimationFrame` 循环推进 `t = (t + dt * speed) % 9.0`，在音效开启时于每一拍精准触发 Web Audio 机械按键与光学点击拟音。
2. **右下角悬浮控制胶囊与可折叠工作室抽屉** — 外层容器固定在右下角且必须带有 `data-vf-stage-chrome` 属性。默认收起为一枚通透悬浮玻璃胶囊，内置：播放/暂停开关、紧凑时间轴拖动条与实时等宽时间码（如 `01.4s / 09.0s`）、Web Audio 拟音静音/开启按钮、画布背景循环按钮（日光 / 黑曜 / 透明 Alpha）以及「Studio」抽屉开关。展开后抽屉从右下角向上平滑弹出（针对 390x844 移动端限制最大高度并支持内部滚动），分 3 个标签页：(1) 自定义（Customize）——编辑工作台名称（[BRAND]）、3 组快捷键（`[SHORTCUT_1..3]`）与 3 条操作标签（`[ACTION_1..3]`）、UI 预览层开关、聚光环开关、画幅切换（16:9 / 1:1 / 9:16）、背景预设（日光 / 黑曜 / 透明）、尾迹与涟漪色板（`#2563EB` 电光钴蓝、`#7C3AED` 棱镜紫、`#059669` 祖母绿、`#EA580C` 信号橙）、倍速（0.75x / 1x / 1.25x）与恢复默认；(2) 导出（Export）——「导出 60fps WebM」（通过 `canvas.captureStream(60)` + `MediaRecorder` 确定性录制完整 9.0s 无水印循环，透明模式下保留真实透明通道并展示进度条）与「导出 2x PNG」（保留透明通道的 2 倍高清帧快照）；(3) 代码（Code）——实时同步当前参数的 Web (Canvas/JS)、HyperFrames 与 Remotion (TSX) 代码片段与一键复制按钮。克制的 [CREDIT] 署名链接（`Template by VibeFather` -> https://vibefather.ai）严格置于展开抽屉的页脚区域。
   布局：桌面端固定 `fixed bottom-4 right-4 z-30`，390px 窄屏采用 `fixed bottom-3 right-3 left-3 sm:left-auto z-30`，保持精致玻璃边框与零裁切。
   动效：220ms `cubic-bezier(0.22, 1, 0.36, 1)` 平滑抽屉展开收起与 0.96 轻触按压回弹。

## 素材
- font：通过 `@fontsource/plus-jakarta-sans`、`@fontsource/inter` 与 `@fontsource/jetbrains-mono` 本地自托管（OFL）。
- icon：精简工作室控制图标引自 `lucide-react`（ISC）。
- image：所有光标矢量图形、贝塞尔速度尾迹、聚光晕、点击冲击波、工作台预览卡片与立体磨砂键帽全部通过 HTML5 Canvas 2D API 代码绘制，零外部资源。

## 禁忌事项
- 禁止引入任何后端、外部 API 请求、CDN 字体、CDN 脚本或外部音频/图片资源。
- 禁止引用或展示真实操作系统品牌名、真实软件 Logo 或高辨识度商用笔记本/窗口硬件边框。
- 禁止在界面或示例工作台中显示任何公历日期、年份或带年份的时间戳。
- 禁止在工作室舞台周围放置常驻侧边栏、营销顶栏、长篇说明或页面页脚。
- 禁止遗漏右下角控制区外层容器的 `data-vf-stage-chrome` 属性。
- 禁止将 VibeFather 署名直接放在开放画布舞台上；[CREDIT] 仅可置于展开的 Studio 抽屉底部。
- 禁止输出 Source Map（`build.sourcemap: false`）或破坏相对路径配置（`base: './'`）。
- 禁止在 390x844 移动端或 1440x900 桌面端出现横向溢出、画布边缘被裁切或控件被遮挡。
- 禁止在用户手势交互前自动启动 Web Audio；默认保持静音并提供直观的静音/开启按钮。

---
— 提示词由 VibeFather 出品 · https://vibefather.ai/t/ui-cursor-click-tutorial-highlight-fx · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 授权）· 下架申诉：https://vibefather.ai/takedown
