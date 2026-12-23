> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# Vibe 动效转场套件

请严格按照以下规范构建本网站。用你自己的内容替换方括号中的 [VARIABLES] 变量，其余视觉、交互与工程细节保持不变。

## 简介
构建一座凌厉、影院级的**确定性动效原语与视频转场工作台**（「[KIT_BRAND]」），展示 **24 款逐帧精准的 60fps 动效模块**，默认主标题为「[HERO_HEADLINE]」，副标题为「[SUB_TAGLINE]」，徽章标签为「[ACCENT_LABEL]」。配色遵循专业调色师暗室规范（`#090A0E` 非编工作台主底色、`#12141C` 机身深岩灰检视面板、`#1E2230` 时间轴轨道线、`#F4F5F8` 演播室雪白界面文字、`#F59E0B` 播放头琥珀黄与导出主按钮、`#38BDF8` 关键帧遥测天青）。按 24 个以上模块化 TypeScript 文件搭建架构：（1）**确定性纯时间 Canvas2D 引擎（`renderPreset(ctx, presetId, t, params)`）**——严格采用带种子的 PRNG 与归一化时间 `t ∈ [0, 1]` 的纯数学函数，确保时间轴前后擦洗或逐帧导出时每一帧画面 100% 完全一致！完整实现全部 **24 款风格迥异的预设**：8 款转场（`液态透镜划像`、`色散径向分裂`、`折纸翻折切镜`、`动态帷幕`、`RGB 故障切片`、`径向光圈绽放`、`35mm 胶片烧灼`、`玻璃棱镜碎裂`）、8 款动态标题（`弹弓分词飞入`、`编辑部遮罩升起`、`粗野派重击定格`、`折射玻璃大字`、`终端打字解码`、`透视丝带字`、`描边转填充冲击`、`节拍同步闪切`）以及 8 款数据与信息叠加层（`KPI 计数器网格`、`动态柱状图竞赛`、`极简字幕条`、`音频波形字幕栏`、`代码 Diff 浮现`、`空间悬浮轻提示`、`广电级 HUD 画框`、`镜面高光 Logo 演绎`）；（2）**左侧目录栏 + 中央影院舞台 + 右侧参数与代码面板**——支持画幅实时切换（`16:9` / `9:16` / `1:1`）、`透明通道棋盘格`开关、**单预设模式**与**3 片段序列拼接器**切换（任选片头 + 转场 + 数据卡片无缝连播！）、播放/暂停、带节拍标记的逐帧时间轴擦洗条，以及可实时编辑的主标题、强调色与速度控件；（3）**程序化动效音效 Web Audio 引擎**——在转场波峰精准触发同步合成的气流呼啸、低频重击、玻璃微光与数字脉冲音效；（4）**60fps WebM 视频导出器 + 多引擎代码/提示词一键复制**——一键从画布直接录制导出真实 60fps `.webm` 视频片段；多标签代码面板实时输出可直接复制的 `HTML + 可擦洗 GSAP`、`Remotion useCurrentFrame() TSX` 与 `AI 视频动效提示词`！

- 目标受众：使用 Web 或程序化视频引擎制作发布片与产品短片的视频创作者、动效设计师、产品营销人员与 AI 开发者。
- 核心目标：让用户即刻试玩 24 款利落动效模块，拼接一段 3 幕产品预告片，瞬间导出 WebM 视频，并一键复制适用于任意引擎的确定性代码或 AI 提示词。
- 视觉语气：专业广电级非编（NLE）精密质感：锐利深色界面、琥珀色播放头、丝滑 60fps 画布清晰度与即开即用的高效工具感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出纯静态文件至 `dist/`。无后端、无服务端代码、无外部 API 调用。
- 工程配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入 @fontsource/space-grotesk (600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 规划 24 个以上模块化文件，分布于 src/engine/（deterministicRng.ts 带种子 PRNG 与 cubic-bezier/弹簧缓动函数、transitionsRenderer.ts 8 款转场渲染器、titlesRenderer.ts 8 款动态标题渲染器、overlaysRenderer.ts 8 款数据/HUD 叠加层渲染器、sequenceComposer.ts 3 片段序列拼接器）、src/audio/（motionSfx.ts Web Audio 呼啸/重击/高光音效合成器 + MediaStreamDestination）、src/exporters/（exportWebm.ts 60fps Canvas+Audio MediaRecorder 导出器、codeGenerators.ts 为每款预设输出 HTML+GSAP 时间线、Remotion TSX 与 AI 动效提示词）、src/data/（motionCatalog.ts 全部 24 款预设及迷你预览元数据）以及 src/components/（StudioTopBar.tsx、PresetCatalogRail.tsx、CinemaStage.tsx、TimelineScrubber.tsx、InspectorCodePanel.tsx）。
  - 打开页面即刻在中央大尺寸 16:9 舞台上以 60fps 自动播放「液态透镜划像」或「弹弓分词飞入」，左侧为 24 款预设浏览器、下方为时间轴擦洗条、右侧为实时参数与代码检视器——零空白闲置区域。
  - 零控制台报错、零公历年份、零真实品牌名、零 <a href='./'> 链接。

## 变量
- [KIT_BRAND] — 动效工作室名称（默认：「动律工坊」）。虚构的动效原语工作室品牌名
- [HERO_HEADLINE] — 演示主标题文案（默认：「纯粹动态美学」）。在动态标题与转场动画中演绎的主视觉大字
- [SUB_TAGLINE] — 演示副标题文案（默认：「24 款可逐帧定位的 60fps 动效原语」）。用于动态标题与字幕条的次级文案
- [ACCENT_LABEL] — 眉标 / 徽章文案（默认：「动效规范」）。叠加层内部展示的简短徽章标签
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/vibe-motion-transitions-kit（默认：保留；删除本行即可移除）

下方「页面与区块」中的文案均按默认值撰写。如果你替换了自定义值，请按同等篇幅、语气与结构同步改写每一处标题、段落、标签与画面文案；布局、色彩、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续直接替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/vibe-motion-transitions-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
