> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 纪录片纪元横向标尺时间轴动效

请严格按照下方规范构建本网站。只需将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互细节保持不变。

## 简介
纯工作室舞台 60fps 纪录片横向纪元时间轴生成器：配备四级瑞士精密刻度标尺、惯性减速滑动曲线、磁吸式里程碑锁定与档案衬线数据卡、Canvas 矢量原理图示、纯代码合成 Web Audio 机械棘轮音效、里程碑与配色实时编辑、浏览器本地 60fps WebM 与 2x PNG 导出，以及可直接复制的 Web、HyperFrames 与 Remotion 代码。

- 目标受众：需要制作分阶段或编年式视觉拆解的纪录片导演、视频论文作者、科普创作者、编辑部动效团队与教育工作者。
- 核心目标：提供一座零干扰、博物馆级的浏览器动效工作室，让创作者无需依赖外部插件即可设计、拖拽、试听并导出透明底或曜石黑底色的 60fps 纪录片时间轴叠层。
- 视觉气质：瑞士档案纪录片权威感——深邃哑光曜石黑、抛光黄铜精密仪表刻度、锐利朱红准星遥测线与端庄优雅的编辑部衬线层级。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript + Canvas 2D
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/newsreader (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)、@fontsource/inter (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/` 在任意静态子路径独立运行且不生成 source map。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/newsreader`（400、500、600、400-italic）、`@fontsource/ibm-plex-mono`（400、500、600）与 `@fontsource/inter`（400、500、600），在首次绘制或导出 Canvas 前等待 `document.fonts.ready`。
  - 将全部默认变量、六段默认序数纪元里程碑（采用 ERA 01 至 ERA 06，不含任何公历年份）、配色预设、速度曲线参数及代码导出模板统一集中在 `src/content.ts` 中。
  - 将整套 60fps 动效实现为 `src/engine/renderTimeline.ts` 中的纯确定性函数 `renderAt(ctx, timeSec, config, width, height)`，覆盖 12.00 秒无缝循环（60fps 共 720 帧），包含离线缓存程序化胶片微颗粒纹理、平滑速度曲线缓动（五次惯性、指数减速、弹簧微过冲）、横向刻度标尺绘制与六枚定制 Canvas 矢量原理图徽标。
  - 在 `src/audio/ratchetFoley.ts` 中实现纯 Web Audio API 机械拟音合成：每当标尺掠过 0.1 次刻度时触发随速度调制音高的黄铜擒纵微滴答声，磁吸锁定到每个纪元节点时触发温润低频机械定位顿挫声，严格仅在用户首次手势后解锁音频上下文。
  - 在 `src/engine/exporter.ts` 中实现浏览器离线 3840x2160 2x PNG 导出（Alpha 背景模式下完整保留透明通道）与 1920x1080 60fps WebM 导出（通过 `canvas.captureStream(60)` + `MediaRecorder`，优先 VP9 并附安全编码回退与实时帧进度显示）。

## 变量
- `[BRAND]` — 纪录片出版品牌名（默认值：「子午线印社」）。以克制的档案索引栏形式呈现在画布顶部铭牌中。
- `[SERIES_TITLE]` — 时间轴专题标题（默认值：「人类信号网络演进录」）。显示于画布上方档案铭牌的编辑部衬线大标题。
- `[ERA_PREFIX]` — 纪元序数前缀（默认值：「ERA」）。与两位序数里程碑编号组合使用（如 ERA 01、EPOCH 01、PHASE 01），绝不使用公历年份。
- `[ACCENT_HEX]` — 主黄铜强调色 HEX（默认值：「#D6A954」）。驱动主标尺刻度、档案卡细边框、核心指标数字与进度轨填充。
- `[RETICLE_HEX]` — 中心准星指示色 HEX（默认值：「#E04632」）。高对比瑞士指针红，标示滑动标尺当前的锁定中心点。
- `[CREDIT]` — 在页脚保留细小的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/scrolling-history-era-timeline-fx（默认保留；删除此行即可移除）

下方「页面与区块」中的示例文案均按默认变量值撰写。如果你的变量值不同，请按同等长度、语气与结构重写每一处标题、段落、标签与画面文字；布局、配色、字体与动效保持不变。
请将全部文案、素材路径与链接集中维护在一个内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/scrolling-history-era-timeline-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
