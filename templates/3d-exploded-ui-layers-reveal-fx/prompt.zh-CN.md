> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 爆炸拆解界面图层动效

请严格按照下方规范构建本作品。将 [VARIABLES] 替换为你自己的值；其余设计、布局、动效与工程约束保持完全一致。

## 简介
为 [BRAND] 构建一套全视口 100vw x 100vh 等轴测 3D 爆炸拆解磨砂玻璃界面图层动效舞台：基于 Three.js WebGL 结合同步高 DPI 2D 建筑级 HUD 叠加层（并内置优雅的 2D 等轴测降级方案），呈现 4 层纯代码纹理绘制的磨砂玻璃 UI 平面沿垂直 Z 轴丝滑拆解与收合，配备悬浮毫米级高度刻度标尺、垂直数据光束脉冲、锐利引导线功能标注针、细腻 Web Audio 玻璃轻鸣音效，并在右下角内置携带 [data-vf-stage-chrome] 属性的极简悬浮控制胶囊，收纳播放/拖拽、图层文案与配色自定义、离线 60fps WebM 与 2x PNG 导出及可复制的 Web / HyperFrames / Remotion 代码面板。

- 目标受众：需要在产品发布视频、技术发布会演示或官网首屏中直观展现分层软件架构、AI 工作流管线或模块化平台底座的产品设计师、开发者工具创始人、创意工程师与视频导演。
- 核心目标：打造令人惊叹的博物馆级晨光磨砂 3D 爆炸拆解视觉动效，在 t=0 直接呈现极具张力的完全拆解等轴测主构图，通过 window.__vfRenderAt(t) 确定性 60fps 循环播放，支持实时编辑四层标题、强调色板、拆解间距、播放速度与画幅比例，并可离线导出无水印 60fps WebM 视频、2x PNG 静帧与框架代码。
- 视觉调性：建筑级晨光磨砂通透感——洁净明亮的日间无影棚背景、半透明磨砂玻璃折射边、精准分级的钴蓝-青蓝-靛蓝层级色序、工程制图级刻度线与克制沉稳的物理惯性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保静态产物在任意相对路径下稳定运行且不输出 Source Map。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)，等待 document.fonts.ready 完成后再生成程序化 CanvasTexture 表面纹理。
  - 将源自 [BRAND]、[TOP_LAYER]、[LOGIC_LAYER]、[DATA_LAYER] 与 [BASE_LAYER] 的默认品牌及四层架构标题、副说明与指标集中保存于 src/content.ts。
  - 在 src/engine/scene3d.ts 中构建确定性 Three.js WebGLRenderer（antialias: true, alpha: true, preserveDrawingBuffer: true），为 4 块圆角磨砂玻璃 UI 平面绘制 1024x640 高分辨率程序化 Canvas 2D 表面纹理；同时在 src/engine/hudOverlay.ts 中构建同步高 DPI 2D 叠加层，将 3D 锚点精准投影至屏幕空间以绘制锐利高度标尺、刻度与折线功能标注针。
  - 在 src/engine/fallback2d.ts 中内置确定性 Canvas 2D 等轴测降级渲染器，仅在 WebGL 上下文初始化异常时自动接管，确保在任何环境下都绝不黑屏或白屏。
  - 在 window 上挂载 window.__vfRenderAt = (t: number) => void 与 window.__vfDuration = 6.0，并在导出离线 2x PNG 与 60fps WebM 时将 WebGL 画布与 2D HUD 叠加层无缝合成至单一离屏导出画布，经由 MediaRecorder（优先 vp9，自动降级至 vp8/webm）录制无水印成片。
  - 在 src/engine/audio.ts 中利用 Web Audio API 合成细腻的晶莹玻璃泛音轻拨与柔和带通滤波液压气动滑行音，默认静音，仅在用户主动交互后开启。

## 变量
- [BRAND] — 平台品牌名称（默认：「穹网架构」）。印刻于顶层玻璃界面与左侧架构标尺上的虚构平台名。
- [TOP_LAYER] — 第 04 层标题（顶层交互面）（默认：「交互界面层」）。最上方用户交互平面的精炼名称（2-3 词 / 4-6 字）。
- [LOGIC_LAYER] — 第 03 层标题（逻辑编排面）（默认：「智能编排层」）。工作流与节点路由平面的精炼名称。
- [DATA_LAYER] — 第 02 层标题（数据指标面）（默认：「实时遥测层」）。分析指标与性能监控平面的精炼名称。
- [BASE_LAYER] — 第 01 层标题（底层底座面）（默认：「运行时底座」）。最下方基础设施平面的精炼名称。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/3d-exploded-ui-layers-reveal-fx（默认：是；删除本行即可移除）

「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请保持同等字数、语气与结构改写全部标题、说明、标签与画面文案；布局、配色、字体与动效规范保持不变。
请将全部文案、素材配置与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-exploded-ui-layers-reveal-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
