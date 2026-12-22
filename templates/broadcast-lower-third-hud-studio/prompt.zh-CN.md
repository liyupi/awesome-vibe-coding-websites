> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 直播字幕条 HUD 工作室

严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余所有规范保持不变。

## 简介
为 [STUDIO_NAME] 打造一座锐利纯粹、媲美专业演播室的直播字幕条（Lower-Third）HUD 工作室，预加载「[PACKAGE_NAME]」（「[OVERLAY_COUNT]」、「[EXPORT_SPEC]」）。整体视觉复刻真实电视导播切换台与字幕机控台（`#0C0E13` 导播室深石墨黑、`#161922` 切换台按键阵列、绯红 `#EF4444` ON-AIR 播出提示灯、祖母绿 `#10B981` 预监母线点缀）：(1) **6 路独立动态播出图文叠加层（Canvas2D 60fps 状态机）**——每路均以 `IN → HOLD → OUT` 裁剪遮罩揭示、滑动色条与利落错峰文字动效平滑出入画：`[1] 演讲者下三分之一字幕条`（姓名、头衔、直播标签胶囊与竖向色条扫掠）、`[2] 滚动快讯字幕带`（流畅跑马灯快讯标题配分类徽标）、`[3] 全屏冲击章节转场板`（居中几何擦除章节编号与标题）、`[4] 双栏指标对比卡片`（双列动态数据对决卡片）、`[5] 角落社媒账号与话题角标`（紧凑型右上角动态提示角标），以及 `[6] 片尾下期预告与订阅卡片`（双画框片尾引导卡）；(2) **4 套统一风格的广电包装主题包**（`瑞士编辑新闻`、`极简纪录片`、`电竞霓虹 HUD`、`金融行情演播室`），一键同步切换全部 6 路叠加层的排版布局、色条造型、倒角语言与动效节奏；(3) **4 种实时合成预览背景模式**——`模拟演播室实景画面`（柔和柔焦的暖调建筑演播室虚化画布，让图文叠加层开屏即呈现真实播出质感！）、`抠像绿幕 (#00B140)`、`抠像蓝幕 (#0047BB)` 以及用于核验透明通道的 `Alpha 棋盘格`；(4) **实时导播触发台与 16 秒自动编排演示序列**——点击任意切换台按键（或按下快捷键 `1–6`）即可实时推入/撤出对应图文层，同步点亮红色 `ON AIR` 播出指示灯；也可点击「播放 16 秒编排演示」流畅走完覆盖全部叠加层的精编演播流程，并搭配细腻的 Web Audio 程序化导播提示音与呼啸转场音效；(5) **实时文案与品牌色自定义**——即时修改演讲者姓名、头衔、滚动快讯文案、章节标题、社媒账号、品牌主色、缩放比例，并可切换安全框参考线（`字幕安全区 / 画面安全区` 开关）；(6) **真实离线导出**——支持真正的 `MediaRecorder` `.webm` 视频录制（勾选绿幕时自动以标准色度键绿幕录制，可直接拖入 Premiere/Resolve/Final Cut 抠像使用！）、2x 透明底 PNG 图文快照，以及 **单文件独立 HTML 叠加层导出**（单个 `.html` 文件，可直接拖入直播推流软件浏览器源使用！）。

- 目标受众：视频剪辑师、视频内容创作者、游戏/知识主播、播客制作人与企业线上发布会团队。
- 目标：交付一台专业可信、即开即用的广电动态图文工作台，让用户一键触发丝滑字幕条，并直接导出真实的绿幕 WebM 片段或独立 HTML 透明图文层。
- 语气与格调：权威严谨的广电导播室——精准的播出指示灯、丝滑的遮罩文字擦除、杜绝一切业余杂乱感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 输出静态文件。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中本地打包导入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 规划 14 个以上模块化 TypeScript 文件，覆盖 `src/broadcast/`（`types.ts`、`easing.ts` 广电级遮罩滑动/裁剪缓动曲线、`backdrops.ts` 模拟演播室虚化画面 + 绿幕/蓝幕 + Alpha 棋盘格 + 安全框参考线、`packages.ts` 4 套截然不同的视觉包装系统、`overlays.ts` 全部 6 路 IN/HOLD/OUT 动态叠加层 60fps Canvas2D 渲染器、`switcherEngine.ts` 实时多通道叠加状态机 + 16 秒自动编排时间轴）、`src/audio/`（`stingerAudio.ts` 基于 Web Audio 实现利落的导播呼啸与提示音，并接入 `MediaStreamDestination`）、`src/exporters/`（`webmExporter.ts` + `standaloneHtmlExporter.ts` 生成可直接运行的单文件透明 HTML 字幕条），以及 `src/components/`（`TopBar.tsx`、`ProgramMonitor.tsx`、`SwitcherDeck.tsx`、`CopyInspector.tsx`、`ExportModal.tsx`）。
  - 首次加载即处于模拟暖调建筑演播室柔焦画面下，且叠加层 `[1]` 演讲者字幕条 + `[2]` 实时滚动快讯 + `[5]` 角落话题角标已整齐推入 ON AIR 状态，确保首屏质检截图宛如高预算电视演播室主监画面！
  - 在 Playwright 中跨 1440x900、1920x1080 与 390x844 移动端全面验证全部 6 路叠加层、快捷键 1–6、全部 4 套包装主题、4 种抠像/演播室背景、安全框开关、16 秒自动编排演示，以及 WebM/PNG/HTML 导出功能。

## 变量
- [STUDIO_NAME] — 广电图文工具名称（默认：「导播台 OS」）。虚构的广电图文包装工具名
- [PACKAGE_NAME] — 默认包装主题名称（默认：「瑞士编辑风 · 实时图文包」）。当前激活的广电包装风格标签
- [OVERLAY_COUNT] — 图文通道数量徽章（默认：「6 路播出图文 · 快捷键 1–6」）。通道数量摘要
- [EXPORT_SPEC] — 导出格式徽章（默认：「绿幕 WebM + 独立 HTML」）。输出格式摘要
- [CREDIT] — 在页脚保留一处小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/broadcast-lower-third-hud-studio（默认：是；删除此行即可移除）

「页面与区块」下的文案按上述默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相近长度、语气与结构；布局、色彩、字体与动效严格按规范保留。
将所有文案、图片路径与链接集中存放在同一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/broadcast-lower-third-hud-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
