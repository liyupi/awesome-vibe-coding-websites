> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# SaaS 产品演示视频制作器

严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND] 构建一款超高转化率、丝滑流畅的 SaaS 产品演示与智能缩放视频工作室，预载「[DEMO_TITLE]」以展示「[PRODUCT_NAME]」（「[EXPORT_SPEC]」）。界面采用利落的深色创作者工作室岩灰风格（`#0F1117` 剪辑台、`#171B24` 时间轴/检视器），衬托通透的高 DPI Canvas2D 商业演示舞台，完整复现令 SaaS 发布视频刷屏出圈的视觉质感：(1) **丝滑弹簧物理光标与智能 2.2× 缩放平移镜头引擎** — 真实模拟弹簧阻尼光标速度（`stiffness`、`damping`）、带柔和投影的锐利高 DPI 箭头/指针光标、扩散式同心点击涟漪环，以及平滑流畅的 `1.0× → 2.3×` 光学镜头缩放平移，丝滑追踪被点击的 UI 目标，并配细腻景深背景虚化与悬浮应用窗口周边的轻度 3D 倾斜透视（`0°–12°`）与柔光投影；(2) **4 个实时动态 SaaS UI 演示场景 + 自定义截图上传** — 每个内置场景都在 Canvas 上渲染真正清晰的多状态产品界面，当自动光标点击元素时界面会**真实响应**（`1. AI 指令栏与一键工作流生成`、`2. SaaS 营收与留存分析筛选`、`3. 多步定价与结账转化`、`4. 零停机云端部署流水线`），此外还配备即时**上传你的产品截图**按钮，创始人可上传任意本地 PNG/JPG 并直接在画布上点击落点，设置自定义光标与缩放平移焦点！；(3) **精选工作室背景与窗口装裱** — 内置 8 款精美程序化工作室背景（暖纸亚麻、北欧晨曦渐变网格、黑曜陶瓷、钴蓝地平线、赤陶影棚、翡翠岩板、极简纯白、柔和建筑网格），并支持自定义窗口内边距、圆角半径（`0–24px`）、投影强度、浏览器外框（`极简圆点 / 无边框极简 / 地址栏`），以及与各章节同步的动态底部功能字幕胶囊！；(4) **同步程序化 Web Audio 拟音音效** — 每个点击关键点触发清脆机械鼠标点击声、缩放进出时伴随柔和空气呼啸声，外加可选轻柔极简和弦铺底（支持静音切换，并直接录制进导出的 WebM 视频！）；(5) **交互式多轨缩放与光标时间轴** — 在 `00:00 → 00:16` 间点击/拖拽缩放块（`1.0x–2.5x`）、光标点击关键帧与功能字幕片段，支持 `16:9` / `9:16` / `1:1` 画幅切换及 50 步撤销/重做；(6) **纯离线真实导出** — 基于 `MediaRecorder` 的 **60fps `.webm` 视频录制**（带实时编码进度弹窗），外加 2x 高清宣传静帧 `.png` 与 JSON 工程存取。

- 目标受众：独立开发者、SaaS 创始人、产品市场人员、开发者布道师与产品发布代理机构。
- 核心目标：打造极致的浏览器端 SaaS 演示视频制作器，第一帧即呈现丝滑的智能缩放光标编排，让创始人一键导出爆款 WebM 发布短片。
- 风格基调：利落摩登的创作者工作室：极致洁净的视觉工艺、富有触感的动效打磨、零冗余臃肿。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置与架构要求：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中本地打包纯拉丁字体 `@fontsource/plus-jakarta-sans`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 设计 13+ 个模块化 TypeScript 文件，分布于 `src/engine/`（`demoTypes.ts`；`springCamera.ts` 针对光标 XY、镜头缩放比例与平移中心的真实临界阻尼弹簧插值、点击涟漪发射器与动态模糊拖尾；`mockUiCanvas.ts` 为全部 4 个动态交互式 SaaS 应用提供锐利矢量 Canvas2D 渲染器，虚拟光标点击时界面状态流畅演变——例如指令面板展开、提示词逐字输入、工作流卡片动效浮现、营收柱状图跃升！；`backdropRenderer.ts` 8 款细腻程序化影棚背景与真实多层窗口投影；`foleyAudio.ts` Web Audio 清脆点击/敲击/呼啸音效合成器；`webmRecorder.ts` `MediaRecorder` 60fps 画布与音频同步捕获）、`src/presets/`（`demos.ts` 含 4 套完整的 16 秒发布演示流程）、`src/store/`（`demoStore.ts` 支持 50 步撤销/重做）、`src/components/`（`TopBar.tsx`、`DemoCinemaStage.tsx`、`ZoomTimeline.tsx`、`StyleKeyframeInspector.tsx`、`ExportModal.tsx`）以及 `src/exporters/`（`exportDemo.ts`）。
  - 首屏预定位在一个极具张力的缩放特写瞬间（`t = 5.4s`，`1.65x` 顺滑镜头聚焦于日光装裱悬浮 SaaS 窗口内展开的 AI 指令栏，锐利光标正处点击涟漪瞬间，底部浮现精致字幕胶囊「一键生成智能指令工作流」），确保第一帧即散发商业级发布质感！
  - 支持在舞台上直接点击，为任意内置演示界面或上传截图添加/微调「光标 + 缩放焦点」关键帧。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 `prefers-reduced-motion` 全面验证全部 4 套 SaaS 演示、背景切换、缩放关键帧编辑、播放/拖拽播控、16:9/9:16 画幅切换与导出弹窗，确保零控制台报错。

## 变量
- [BRAND] — 演示视频工作室名称（默认值：「滑镜工坊」）。虚构的 SaaS 视频制作工具名称
- [DEMO_TITLE] — 默认演示预设（默认值：「AI 指令工作流 — 16 秒演示」）。初始加载的 SaaS 演示标题
- [PRODUCT_NAME] — 展示中的 SaaS 应用名（默认值：「脉流工作台」）。显示在动态 SaaS 界面中的应用名称
- [EXPORT_SPEC] — 视频导出规格徽章（默认值：「60fps · 智能缩放 WebM」）。输出格式标识
- [CREDIT] — 在页脚保留一个小号「Template by VibeFather」链接指向 https://vibefather.ai/t/saas-product-walkthrough-video-maker（默认值：yes；删除此行可移除）

「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相同篇幅、基调与结构重写所有标题、段落、标签与画面内容；布局、配色、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便日后在不改动组件代码的前提下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/saas-product-walkthrough-video-maker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
