> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 全球边缘网络飞线动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血深午夜蓝画布（`#060A12`）60fps 确定性高管发布会级动效模块，展示精密程序化点阵世界地图与跨越五大虚构全球边缘节点（苏黎世 Zurich、东京 Tokyo、奥斯汀 Austin、新加坡 Singapore、斯德哥尔摩 Stockholm）的荧光翡翠（`#10B981`）与电光青色（`#22D3EE`）二次贝塞尔流量飞线。关键开场规范：整幅清晰点阵世界地图、全部五枚发光边缘节点信标、多条已处于飞行中段的荧光贝塞尔飞线与光子彗星包、节点扩散声呐涟漪，以及三张玻璃态区域 p99 延迟遥测卡片（[CARD_1]「ZURICH · 11ms」、[CARD_2]「TOKYO · 16ms」、[CARD_3]「AUSTIN · 21ms」）在 `t = 0.00s` 首帧即已 100% 清晰、均衡、璀璨呈现，并在由 `window.__vfSeek(t)` 驱动的 8.0 秒无缝循环中丝滑运转。配备手势触发的程序化 Web Audio 声呐叮咚音效（带静音开关）、实时网络自定义、离线 60fps WebM 与 2x PNG 导出及多引擎代码导出。首屏加载时仅展示占据 82% 以上视觉焦点的 60fps 全球基础设施舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：云基础设施创始人、DevRel 团队、金融科技网络架构师以及打造权威低延迟全球路由循环画面与发布视觉的发布会制作团队。
- 目标：从 `t = 0.00s` 首帧起即刻呈现极具高管发布会质感与清晰度的 60fps 全球边缘点阵地图与荧光贝塞尔飞线动效，支持 `window.__vfSeek(t)` 确定性逐帧定位、实时区域延迟与标题自定义、精选网络预设、带静音开关的手势触发 Web Audio 声呐音效、时间轴拖轨与倍速控制、真实离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码导出。
- 语气：干练高级、高管发布会质感、流光澄澈、精密工程且具权威感——深邃午夜幕布之上以锐利点阵制图、翡翠与电光青飞线及精确等宽延迟指标交织出全球基础设施力量感。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/space-grotesk/500.css`、`600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义展示字体、正文字体与等宽字体变量。在首次 Canvas 2D 绘制前显式等待 `document.fonts.ready`，确保第 0 帧 Space Grotesk 与 JetBrains Mono 清晰呈现。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/edgeNetwork.ts`、`src/engine/worldDotMatrix.ts`、`src/engine/flightArcs.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/auroraBackdropLayer.ts`、`src/engine/layers/dotMapLayer.ts`、`src/engine/layers/flightArcsLayer.ts`、`src/engine/layers/telemetryHudLayer.ts`、`src/audio/sonarPingSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/EdgeNetworkStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 在 `src/engine/worldDotMatrix.ts` 中内嵌清晰且具真实地理辨识度的程序化点阵世界地图（约 `96x46` 陆地行列点阵位图/多边形网格，完整涵盖北美、南美、欧洲、非洲、欧亚大陆、日本/东南亚群岛与澳洲），零外部 GeoJSON 或网络请求，并将经纬度坐标确定性映射至画布投影。
  - 实现纯确定性时间引擎 `renderEdgeNetworkFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 8.0)` 驱动（480 帧 = 8.0s 60fps 无缝循环，支持 0.5x–2.0x 变速），并在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 8.0` 与 `window.__vfPlay = () => void`，确保无头视频录制器、时间轴拖轨、实时播放、2x PNG 快照与离线 60fps WebM 导出逐像素完全一致。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[HEADLINE]、[CARD_1]、[CARD_2]、[CARD_3]）、五大全球边缘节点坐标（Zurich、Tokyo、Austin、Singapore、Stockholm）与路由对、3 套精选预设（「全球边缘网格」、「零信任骨干网」、「AI 推理加速网」）、4 套暗夜极光配色方案、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）及导出文件名辅助函数。

## 变量
- [BRAND] — 展示于左上角发布会主锁版中的虚构基础设施平台名称（默认：「星矢边缘云」）。以 Space Grotesk 呈现并用作导出 WebM/PNG 文件名前缀的简短虚构云网络品牌名。
- [HEADLINE] — 位于全球点阵地图上方的精炼大写舞台标题（默认：「GLOBAL EDGE NETWORK」）。简洁 2–4 个词的发布会标题，稳稳锚定在左上角眉栏区域。
- [CARD_1] — 第一张区域 p99 延迟遥测卡（区域 · 延迟）（默认：「ZURICH · 11ms」）。以等宽数字 JetBrains Mono 呈现在首张玻璃态底部遥测卡片内。
- [CARD_2] — 第二张区域 p99 延迟遥测卡（区域 · 延迟）（默认：「TOKYO · 16ms」）。以等宽数字 JetBrains Mono 呈现在第二张玻璃态底部遥测卡片内。
- [CARD_3] — 第三张区域 p99 延迟遥测卡（区域 · 延迟）（默认：「AUSTIN · 21ms」）。以等宽数字 JetBrains Mono 呈现在第三张玻璃态底部遥测卡片内。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/global-edge-network-flight-arc-motion（默认：保留；删除此行可移除；注意本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写标题、区域延迟卡片与预设文案，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/global-edge-network-flight-arc-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
