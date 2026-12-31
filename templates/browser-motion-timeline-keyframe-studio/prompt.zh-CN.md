> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 浏览器关键帧动效时间轴工作室

请严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的内容，其余布局、色彩、字体与交互细节保持不变。

## 简介
为 [BRAND] 构建一款旗舰级零后端浏览器动态图形关键帧时间轴与动画编辑 SaaS 工作室。应用完全基于客户端 TypeScript 与 HTML5 Canvas 实现真实可用的专业动效工作站：带交互式变换操控器（在画布上直接拖拽平移、缩放与旋转图层）的 60fps 实时合成舞台、支持在 X / Y / Scale / Rotation / Opacity 轨道上自由拖拽贝塞尔菱形关键帧的多轨时间轴擦洗器、带可拖拽控制柄与速度预览的交互式 SVG 三次贝塞尔缓动曲线编辑器、支持发光几何图形 / 动力学排版 / 径向光晕球 / 动态数据计数器与渐变玻璃徽章的多类型图层栈、4 套一键切换的预置专业起步动效预设（Logo 演绎、SaaS 首屏、社媒字幕条、动态数据卡），以及真正本地离线运行的 60fps `MediaRecorder` WebM 视频导出、2x 高清 PNG 静帧抓拍与完整 JSON 工程导入导出。

- 目标受众：需要直接在浏览器内编排、调速并导出高质量产品发布短片、品牌片头、字幕条与动态数据卡片的动效设计师、独立开发者、开发者营销人员、社媒创作者与前端创意团队。
- 核心目标：提供一个打开即可播放、响应极其敏锐的专业级关键帧动画工作台——首屏即呈现富有冲击力的动态合成作品，支持 60fps 流畅拖拽关键帧与缓动控制柄、一键切换 4 套精良起步预设，并在本地渲染真实的离线 WebM 视频。
- 视觉与文案语气：高精度暗色磨砂玻璃创意 IDE 风格——克制利落、充满未来感、专业硬核却上手直观，在深邃曜石玻璃底色上以电光青与等离子紫光学高光点亮核心操作，零营销废话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'`、`build.sourcemap: false` 与标准 React 插件，确保构建产物可在任意静态子路径下正常运行。
  - 在 `src/main.tsx` 中自托管引入 Fontsource 字体：`@fontsource/space-grotesk`（400、500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）；并在 `tailwind.config.ts` 中分别注册为 `font-display`、`font-sans` 与 `font-mono`。
  - 将全部品牌标识、默认合成名称、4 套起步动效预设（Logo 演绎、SaaS 首屏、社媒字幕条、动态数据卡）的完整图层与关键帧定义、缓动曲线预设与界面文案集中收口至单一 `src/content.ts` 文件。
  - 在 `src/engine/interpolate.ts` 中构建确定性的纯 TypeScript 关键帧插值引擎：对任意时间戳 `t ∈ [0, duration]` 逐属性（x、y、scale、rotation、opacity）二分查找相邻关键帧，通过牛顿迭代 / 二分法精确求解 `cubicBezier(t, x1, y1, x2, y2)` 三次贝塞尔缓动，并暴露清晰的插入、移动、删除与重设缓动曲线方法。
  - 在 `src/engine/renderStage.ts` 中构建高 DPI 60fps HTML5 2D Canvas 渲染器，清晰绘制径向氛围光背景、可选安全构图网格及所有图层类型（带清晰描边、渐变与 `shadowBlur` 的发光几何图形、支持字距与裁切显现的多行动效文字、带圆点图标的磨砂玻璃徽章胶囊、发光等离子光晕球以及平滑插值的动态数据计数器）。严禁依赖 WebGL 或外部图片，确保在所有浏览器中画布渲染与 `MediaRecorder` 录制始终 100% 锐利可靠。
  - 确保工作室打开时立即加载「Logo 演绎」起步预设并定位至视觉张力饱满的峰值画面（约 `t = 1.45s`）且平滑循环播放（遵循 `prefers-reduced-motion` 时优雅停留在 `t = 1.45s` 标志性峰值帧），让首帧即鲜明震撼。
  - 在 `src/engine/exporter.ts` 中基于 `canvas.captureStream(60)` 与 `MediaRecorder` 实现真正本地离线的 60fps WebM 视频导出，支持渐进式 MIME 兜底（`video/webm;codecs=vp9` → `video/webm;codecs=vp8` → `video/webm`），从 `t=0` 完整步进录制至合成总时长，实时刷新玻璃渲染进度弹窗并在完成后自动触发 `.webm` 下载；同时提供即刻 2x PNG 静帧抓拍导出与完整 JSON 工程下载/导入。
  - 将当前合成编辑自动安全持久化至 `localStorage`，并提供一键「重置预设」按钮与最多 30 步快照的撤销/重做历史栈。

## 变量
- [BRAND] — 动效工作室品牌名（默认：「瞬帧工坊」）。展示于工作室顶栏与默认导出文件中的虚构浏览器动态图形编辑器品牌名
- [DEFAULT_PROJECT] — 默认合成工程标题（默认：「日冕品牌片头」）。首次打开时在顶部工作区栏中显示的可编辑工程名称
- [STUDIO_BADGE] — 顶部状态胶囊标签（默认：「60FPS 动效引擎」）。显示在品牌徽标旁的简短等宽技术标识
- [HERO_KINETIC_TITLE] — 默认起步画布主标题（默认：「帧率之上，设计律动」）。渲染在默认 Logo 演绎预设画布上的核心动力学排版文字
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接并指向 https://vibefather.ai/t/browser-motion-timeline-keyframe-studio（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案按默认值编写。如果你的变量值不同，请按相同的篇幅、语气与结构重写每一处标题、段落、标签与画面细节；布局、配色、字体与动效保持原规范不变。
将全部文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续不改组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/browser-motion-timeline-keyframe-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
