> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 功能发布更新日志视频实验室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 打造一个极致锐利、高转化率的特性发布更新日志视频实验室，预载 '[RELEASE_NAME]'（'[INSTALL_CMD]'、'[SCENE_STACK]'）。采用标志性深色模式开发者工具发布影片那种 unmistakable 的精准风格（`#090A0E` 深黑曜石玻璃、`#13151D` 精密面板、清晰微妙的径向聚光灯辉光、祖母绿 `#10B981` 终端成功强调色与电紫/青色高光）：(1) **6 个模块化编排发布场景（00:00 → 00:18）** 在高 DPI Canvas2D 上以 60fps 清晰渲染——`Scene 1: Kinetic Release Teaser`（版本胶囊 `RELEASE v4.2`、扫掠渐变光束、有力标题 'COLD STARTS. SOLVED.'）、`Scene 2: Live CLI Terminal Typing`（macOS 风格流畅深色终端窗口逐字符输入 `[INSTALL_CMD]`，配有清晰闪烁块状光标、进度旋转指示器跳动，以及绿色 `✓ Deployed to 42 edge regions in 180ms` 日志行）、`Scene 3: Head-to-Head Speed Benchmark Race`（动画水平毫秒竞速，对比 `Legacy Worker (1,840ms)` 与 `Nova v4.2 (140ms)`，并伴随戏剧性的 `13.1× FASTER` 徽章爆发！）、`Scene 4: 3D-Tilted Product UI Spotlight`（流畅深色玻璃实时仪表盘窗口在透视中平滑倾斜，自动化发光聚光灯光标检视实时延迟图表与部署节点）、`Scene 5: 3-Column Kinetic Metric Counter Burst`（`0.4ms Cold Start`、`99.99% Uptime`、`42 Global PoPs` 以弹簧缩放与径向网格脉冲弹入）、以及 `Scene 6: Brand Lock-Up & Copyable Install Command Closer`；(2) **4 个完整可编辑技术发布套件（零真实品牌，零日历日期！）**——`Nova Edge Runtime v4.2`、`Strata Vector DB v3.0`、`Prism Token Compiler v2.4` 和 `Orbit Realtime Video API v5.1`；(3) **实时场景文案、CLI 与基准编辑器**——点击 6 个场景中的任意一个即可编辑标题、版本标签、CLI 命令与输出行、基准标签/毫秒值、指标、品牌强调色（`Electric Emerald`、`Cobalt Ice`、`Solar Amber`、`Hyper Violet`）以及画布主题（`Obsidian Glow`、`Clean Swiss Light`、`Terminal Matrix`），并可切换/重排场景；(4) **触感开发者音效设计（Web Audio）**——清晰逼真的机械键盘敲击声动态同步到每一个输入的 CLI 字符、基准竞速期间升起的微妙合成器嗡鸣、完成时明亮共振的成功提示音，以及流畅的转场呼啸声（带静音开关）；(5) **即时 `16:9 Launch Video` / `9:16 Reels` / `1:1 X & LinkedIn Feed` 重排**；以及 (6) **真实离线导出**——真正的 `MediaRecorder` `.webm` 发布视频（视觉 + 机械音效！）、2x 更新日志社交横幅 `.png`，以及 JSON 发布视频脚本导出！

- 受众：DevTool 创始人、AI 初创公司、开发者关系倡导者、SaaS 产品营销人员和独立黑客。
- 目标：交付一个立即可用、转化磁铁般的发布预告片工作室，让开发团队粘贴发布说明和安装命令，并在不到一分钟内导出清晰的 WebM 发布视频。
- 基调：标志性旗舰开发者发布影片：黑曜石般的精准、清晰的等宽遥测、触感按键节奏、零废话。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react（ISC）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建（Build）：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 设置（Setup）：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/plus-jakarta-sans（500、600、700、800）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/launch/ 下架构 14+ 个模块化 TypeScript 文件（types.ts、scenes.ts 全部 6 个高 DPI Canvas2D 发布场景——Teaser、Live CLI Typing、Benchmark Race、3D UI Spotlight、Metric Burst、Outro Install Card，launchDirector.ts 18s 60fps 时间轴与 16:9/9:16/1:1 响应式合成器）、src/audio/（devAudio.ts 程序化机械键盘点击声，与字符节奏同步，benchmark whoosh 与成功提示音，使用 MediaStreamDestination）、src/presets/（releaseKits.ts 4 个完整 SaaS/AI/DevTool 发布套件）、src/exporters/（webmExporter.ts）和 src/components/（TopBar.tsx、LaunchStage.tsx、SceneSidebar.tsx、ReleaseInspector.tsx、LaunchTimeline.tsx、ExportModal.tsx）。
  - 打开时预先定位到一个极其锐利的英雄时刻（例如 Scene 2 CLI Terminal 输出中途，或 Scene 3 Speed Benchmark Race 高潮，在黑曜石径向光照和清晰等宽条形图上显示 '13.1× FASTER'），让初始 QA 截图看起来像病毒式传播的 DevTool 发布视频！
  - 在 Playwright 中于 1440x900、1920x1080 和 390x844 移动端验证全部 6 个场景、全部 4 个发布套件、全部 3 个主题、16:9/9:16/1:1 比例、实时 CLI 与 benchmark 数字编辑、机械按键音频以及 Export 模态框。

## 变量
- [STUDIO_NAME] — 视频实验室名称（默认："ShipCut"）。虚构的发布视频工具名称
- [RELEASE_NAME] — 默认产品发布版本（默认："Nova Edge Runtime · v4.2"）。初始功能发布标题
- [INSTALL_CMD] — 默认 CLI 命令（默认："npx create-nova-edge@latest"）。在 CLI 场景中实时输入的命令
- [SCENE_STACK] — 场景模块徽章（默认："CLI · Benchmark · UI · Metrics"）。支持的发布场景模块
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接指向 https://vibefather.ai/t/feature-release-changelog-video-lab（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/feature-release-changelog-video-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
