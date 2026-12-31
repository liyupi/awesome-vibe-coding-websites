> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 浏览器播客声波视频制作工作室

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的值；其余设计、布局与动效保持不变。

## 简介
为 [BRAND] 构建一款创作者钟爱、零后端的浏览器播客声波视频（Audiogram）与动态逐词卡拉 OK 字幕制作工作室，默认载入 [SHOW_TITLE]——由 [HOST_NAME] 主讲的「[EPISODE_HEADLINE]」。创作者既可导入任意本地 MP3/WAV/M4A/OGG 音频片段，也能立即试玩 3 条内置的高质感程序化 Web Audio 播客语音节奏与氛围合成示范音轨（附带逐词同步字幕文稿）。用户可一键切换 5 种响应频谱的波形可视化器（环形光晕、精密均衡柱、丝绸丝带、双向镜像波、脉冲点阵），实时编辑逐词高亮的动态卡拉 OK 字幕，自定义节目封面艺术板（4 套程序化编辑部封面或上传本地图片），在 16:9 横屏、9:16 竖屏短视频与 1:1 方形画幅间瞬间切换，调校自定义电台品牌配色，在交互式波形时间轴上精准裁切片段，并在浏览器本地离线导出无水印的 60fps MediaRecorder WebM 视频（播放音频时自动混流实时音频轨道）与清晰的 2x 高 DPI PNG 节目封面卡片。

- 目标受众：将精彩音频节选转化为高传播社交短视频的播客主播、独立音频制作人、Newsletter 创作者、短视频剪辑师与创意内容工作室。
- 核心目标：打开页面即置身于鲜活律动的深色编辑部播音舞台——响应声波自然跳动、逐词卡拉 OK 字幕即时流转，访客数秒内即可微调风格、用 Web Audio 试听原声，并离线导出 WebM 视频或 2x PNG 静帧。
- 整体调性：深邃电影感编辑部广播美学——杂志级衬线字体优雅气质结合精密音频调音台仪表感，暖朱红与琥珀金舞台打光，视觉零冗余。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保任意子路径静态托管正常且不生成 source map。
  - 在 Tailwind CSS 中配置主题色令牌：深黑胶炭黑 (`#09080C`)、暖播音室曜石黑 (`#131118`)、烟熏天鹅绒表层 (`#1C1924`)、象牙编辑部纸白 (`#F6F1EA`)、暖石微雾灰 (`#9C94A8`)、信号朱红 (`#FF5436`)、演播室琥珀金 (`#F5A623`) 与声学青绿 (`#2DD4BF`)。
  - 在 `src/main.tsx` 中直接导入 `@fontsource/fraunces`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500），零外部字体 CDN 请求。
  - 将全部工作室文案、变量默认值（[BRAND]、[SHOW_TITLE]、[EPISODE_HEADLINE]、[HOST_NAME]、[EXPORT_PREFIX]）、3 条内置程序化播客示范音轨元数据与逐词卡拉 OK 文稿、5 种波形可视化器定义、5 套广播配色主题、4 种程序化封面艺术样式、画幅导出像素规格、4 套一键起步配方以及键盘快捷键集中存放在单一 `src/content.ts` 模块中。
  - 将声波视频与音频工作室清晰拆分为模块化 TypeScript 引擎：`src/studio/demoAudioEngine.ts`（零外部音频文件的 Web Audio 合成器，用纯代码生成 3 段质感逼真的 AudioBuffer——融合温暖播客氛围和弦铺底与共振峰滤波人声语流包络，严格贴合各音轨逐词时间戳——并内置本地音频 `decodeAudioData` 解码器、波形峰值提取器、`AnalyserNode` FFT 频谱读取器以及供 WebM 导出混流的 `MediaStreamAudioDestinationNode` 节点）、`src/studio/visualizers.ts`（5 套演播室级 Canvas2D 响应波形渲染器：环形光晕、带峰值保持帽的精密均衡柱、多谐波丝绸丝带、双向镜像广播波峰与量化 LED 脉冲点阵）、`src/studio/coverArtworks.ts`（4 套高清晰 2x 程序化编辑部封面艺术绘制器：黑胶纹路、包豪斯旭日、声学等高线、夜曲单字母徽章，以及安全的同源 FileReader 本地封面等比裁切加载器）、`src/studio/captionEngine.ts`（逐词时间戳对齐器、用户修改文稿后的等比自动重排引擎，以及 4 种动态卡拉 OK 渲染样式：朱红胶囊、琥珀流光、编辑部下划线与极简渐明）、`src/studio/compositor.ts`（确定性 60fps HTML5 Canvas 声波视频合成器，自适应 16:9、9:16 与 1:1 画幅构图，整合胶片颗粒质感、环境径向光晕、封面艺术板、节目标头、进度条、实时可视化波形与逐词高亮卡拉 OK 字幕）以及 `src/studio/exporter.ts`（离线 60fps MediaRecorder WebM 录制器，将 `canvas.captureStream(60)` 与未静音播放时的实时音频 MediaStreamTrack 合成输出并自动协商 MIME 编码，同时提供 2x 高 DPI PNG 静帧导出）。
  - 首屏鲜活度与音频策略铁律：严禁在用户手势交互前自动播放有声 Web Audio。页面挂载瞬间应启动流畅的 60fps 静音视觉预览时钟，沿音轨 1 推进并结合确定性语音语流合成频谱驱动波形与卡拉 OK 逐词高亮，令画布第一秒即栩栩如生。点击「播放音频」（或按下 Space 键）后干净初始化/恢复 AudioContext，解锁经由 AnalyserNode 的有声播放，并在顶栏提供清晰的音量/静音开关。
  - 确保用户上传的自定义音频与封面图片完全通过浏览器内存中的 `ArrayBuffer` / `FileReader` data URL 载入，保证 Canvas2D 的 2x PNG 与 60fps WebM 导出绝不触发画布污染或 CORS 报错。
  - 在项目根目录创建 `ASSETS.md`，完整记录所有自托管 Fontsource 字体包、Lucide 图标与 100% 程序化生成的 Canvas2D / Web Audio 资产。

## 变量
- [BRAND] — 工作室品牌名（默认：「声帧工坊」）。展示在顶栏、浏览器标题与页脚的虚构播客声波视频工作室名称。
- [SHOW_TITLE] — 默认播客节目名（默认：「信号电台」）。展示在声波视频画布徽标与封面艺术板上的虚构播客节目名称。
- [EPISODE_HEADLINE] — 默认单集标题（默认：「设计会随声音呼吸的界面」）。渲染在声波视频主画面中且支持实时编辑的编辑部单集标题。
- [HOST_NAME] — 默认主播或嘉宾姓名（默认：「林予澄」）。展示在单集徽标与字幕文稿抬头旁的虚构主播署名。
- [EXPORT_PREFIX] — 导出文件名前缀（默认：「wavereel-audiogram」）。保存 60fps WebM 视频与 2x PNG 单集封面卡时使用的小写文件名前缀。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/browser-podcast-audiogram-video-maker（默认：保留；删除本行即可移除）

以下「页面与区块」中的文案按默认值撰写。若你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与画面内容；布局、配色、字体与动效严格保持不变。
请将所有文案、图片路径与链接集中存放在同一份内容文件（例如 `src/content.ts`）中并按区块索引，方便日后直接替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/browser-podcast-audiogram-video-maker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
