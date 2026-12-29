> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 股票 K 线暴涨暴跌动效工作室

请严格按照以下规范构建此网站。将 [VARIABLES] 替换为你自己的内容，其余设计、布局与动效保持不变。

## 简介
一个纯舞台式的 60fps 等轴测 3D 金融 K 线暴涨与闪崩动效工作室，基于确定性 Canvas 2D 体积渲染引擎构建，集成等宽遥测 HUD、Web Audio 合成紧张音效、本地 60fps WebM 与 2x PNG 透明通道导出，以及可一键复制的 Web、HyperFrames 和 Remotion 代码片段。

- 目标受众：需要高冲击力 3D 行情突破与暴跌视觉素材、希望直接在浏览器中自定义并导出的动态设计师、数据叙事作者、视频解说创作者及金融科技产品团队。
- 核心目标：打造占据视口 90% 以上、开屏即具高辨识度的广播级 3D 等轴测 K 线动效，支持实时参数编辑、确定性帧级拖动、透明通道视频/静帧导出与干净的代码交付。
- 风格语气：高精度机构级金融终端碰撞动能霓虹影像——利落、富有体积感、触感清晰且零冗余干扰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保所有静态资源通过相对路径干净解析且不生成 source maps。
  - 在 `src/main.tsx` 中导入 `@fontsource/space-grotesk` (500, 600, 700)、`@fontsource/inter` (400, 500, 600) 和 `@fontsource/jetbrains-mono` (400, 500, 700)，并在首次 Canvas 文本测量前等待 `document.fonts.ready`，确保导出的每一帧都准确使用自托管字体。
  - 将所有默认文案与变量绑定配置集中维护在 `src/content.ts` 中，替换 [BRAND]、[TICKER]、[MODE]、[PEAK_METRIC] 与 [EVENT_LABEL] 时同步更新实时动效画面及 Web、HyperFrames、Remotion 三个代码标签页。
  - 在 `src/engine/renderCandles.ts` 中将整套 60fps 等轴测 3D K 线引擎实现为纯确定性函数 `renderAt(t, config, ctx, width, height)`，其中 `t` 为 6.0 秒周期（60fps 共 360 帧）内的归一化进度 `[0, 1]`，保证实时播放、时间轴拖动、2x PNG 导出与 60fps WebM 录制呈现逐帧一致的画面。
  - 在 `src/audio/synthEngine.ts` 中实现零外部依赖的 Web Audio 音效合成器（K 线挤出节拍滴答声、滤波锯齿波紧张爬升音与高潮冲击和弦），仅在用户首次交互后激活，并通过静音开关利落控制。
  - 在 `src/export/exporter.ts` 中实现真实客户端本地导出：通过离屏 Canvas `toBlob('image/png')` 导出 3840x2160 分辨率 2x PNG，并通过 `MediaRecorder` 结合 `captureStream(60)` 步进驱动 `renderAt(t)` 完成全部 360 帧 1920x1080 60fps WebM 录制，同时反馈实时进度。

## 变量
- [BRAND] — 工作室或指数网络标识（默认：「星核行情遥测」）。显示在画布左上角作为克制的遥测标识抬头。
- [TICKER] — 虚构指数代码（默认：「$KRNX」）。完全虚构的指数代号（严禁使用任何真实上市股票代码）。
- [MODE] — 初始叙事模式（默认：「surge」）。可选 `surge`（翠绿突破暴涨）或 `crash`（绯红闪崩瀑布）。
- [PEAK_METRIC] — 高潮涨跌幅指标标签（默认：「+42.8%」）。显示在遥测 HUD 与高潮标注气泡中的核心幅度数值。
- [EVENT_LABEL] — 高潮事件标注文案（默认：「抛物线突破」）。锚定在暴涨或闪崩主 K 线顶端的简短醒目事件标签。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/3d-stock-candlestick-surge-crash-fx 的小号 "Template by VibeFather" 署名链接（默认：是；删除本行即可移除）

以下「页面与区块」中的示例文案均按默认值编写。如果你的变量值不同，请按相同长度、语气和结构重写每一处标题、段落、标签与画面文案；布局、配色、字体和动效规范保持不变。
请将所有文案、资源路径与链接统一存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续直接替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-stock-candlestick-surge-crash-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
