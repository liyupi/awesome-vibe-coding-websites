> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 动感闪切宣传视频工作室

严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND] 构建一款燃爆视听、极度精致的发布会闪切动感宣传视频工作室，预载「[CAMPAIGN_NAME]」（「[DEFAULT_BPM]」、「[ASPECT_LABEL]」）。视觉采用凌厉的瑞士影院剪辑台美学（`#0E0F12` 暗色调色控制台、`#17191E` 时间轴甲板，画布舞台内迸发极致反差的 `#FFFFFF` / `#0A0A0C` / `#FF3B1F` 朱红频闪画格），驱动真正的 60fps HTML5 Canvas2D 动态图形渲染器并耦合程序化 Web Audio 节拍合成器：(1) **12 场景卡点闪切导演系统** — 预载 5 套完整商业发布脚本（旗舰钛金属硬件、AI 智能体系统发布、极简金融科技金属卡、工业设计工具、纯电性能轿跑），每个场景（0.8s–2.2s，严格对齐 1/2/4 音乐节拍整数倍！）渲染极致锐利的动态字体排版、几何图形母题（动态圆形计数器、光学网格扫掠、极简设备轮廓、高速光束划痕，以及巨幅粗体动感金句 `别眨眼 / 纯粹钛金属 / 0.4ms 极速延迟 / 为速度而生`），搭配凌厉方向性动态模糊与弹簧过冲曲线；(2) **8 种标志性高速转场**（`甩镜横扫`、`频闪反色`、`虹膜圆环擦除`、`对开门帘`、`弹簧猛击缩放`、`快门切片`、`斜向扫掠`、`动态字体变形`）；(3) **程序化 Web Audio 节拍与重击引擎** — 生成利落的极简发布会打击乐（紧致闷音鼓边敲击、清脆响指、重拍扎实底鼓、滤波白噪转场呼啸、张力递进低音铺垫），按采样级精度锁定 BPM（`100–156 BPM`）与视觉切点标记，附实时波形柱与静音开关；(4) **交互式多轨场景与节拍时间轴** — 在 `00:00.00 → 00:18.00` 间丝滑拖拽定位，点击任意场景块即可编辑主标题、副标签、视觉母题、明暗极性（`纯粹极白 / 极夜纯黑 / 朱红冲击 / 钴蓝闪击`）、节拍时长（`1–4 拍`）与转场风格，支持重排/复制/新增/删除场景与 50 步撤销/重做；(5) **多画幅比例瞬间重排**（`16:9 发布会`、`9:16 竖屏短视频`、`1:1 信息流`）自动重构每一帧动态排版且绝不裁切文字；(6) **纯离线真实视频与素材导出** — 基于 `canvas.captureStream(60)` + Web Audio `MediaStreamDestination` 的 **`MediaRecorder` `.webm` 视频导出器**，带实时编码进度弹窗（同时录制 60fps 画面与卡点打击乐音频为可直接播放的 `.webm` 下载文件！），另支持 2x 高清关键帧 `.png`、分镜联络表 `.png` 与 JSON 工程存取。

- 目标受众：创业公司创始人、产品市场人员、动态设计师、独立开发者与打造爆款发布片的创意代理商。
- 核心目标：打造即点即燃的广播级动感闪切视频工作室，让访客按下播放便能感受凌厉的卡点视觉冲击，改写自家产品名并在数秒内导出真实 WebM 发布广告片。
- 风格基调：经典极简发布会电影质感：极致冷峻的排版纪律、疾风骤雨般的节奏感、黑白与朱红的高反差视觉重击。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置与架构要求：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中本地打包纯拉丁字体 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500），并在 Canvas 渲染前等待 `document.fonts.ready`。
  - 设计 14+ 个模块化 TypeScript 文件，分布于 `src/engine/`（`flashTypes.ts`；`easing.ts` 弹簧/五次方/过冲缓动曲线；`sceneRenderer.ts` 锐利高 DPI Canvas2D 动态排版与几何母题渲染器，内置 8 种视觉母题——巨字猛击、分屏指标计数、同心圆脉冲、极简硬件剪影、高频词流瀑、网格频闪矩阵、动感胶囊堆叠、极简落版标志；`transitions.ts` 实现全部 8 种基于像素/裁剪/变换的 GPU 级顺滑 Canvas2D 转场；`beatAudio.ts` 程序化 Web Audio 打击乐/呼啸/爬升音效引擎，同时支持实时播放与 `MediaStreamDestination` 录制；`videoExporter.ts` 真实 `MediaRecorder` `.webm` 渲染器，含实时进度条与优雅降级）、`src/presets/`（`campaigns.ts` 含 5 套完整 10–12 场景发布脚本，零真实品牌名与零日历日期）、`src/store/`（`studioStore.ts` 含 50 步撤销/重做与 localStorage）、`src/components/`（`TopBar.tsx`、`CinemaStage.tsx`、`BeatTimeline.tsx`、`SceneInspector.tsx`、`ExportModal.tsx`）以及 `src/exporters/`（`exportAssets.ts`）。
  - 首屏预定位在一帧极具戏剧张力的主画面上（例如第 3 场景「0.4ms · 纯粹钛金属」，高反差极简巨字叠加几何圆环动势线），同时平滑自动预览或随时待播，确保首屏视觉宛如经典发布会定格大片！
  - 确保 `AudioContext` 在用户手势前绝不抛错；点击播放时平滑启动音频，并在时间轴上同步脉动节拍波形柱。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端与 `prefers-reduced-motion` 全面验证全部 5 套发布战役、16:9/9:16/1:1 画幅切换、场景文案/转场编辑、播放/拖拽播控以及导出弹窗，确保零控制台报错。

## 变量
- [BRAND] — 视频工作室名称（默认值：「闪帧工坊」）。虚构的动态视频创作工具名称
- [CAMPAIGN_NAME] — 默认发布短片（默认值：「光岚壹号 — 18 秒发布会闪切」）。初始加载的闪切商业脚本
- [DEFAULT_BPM] — 节拍速度徽章（默认值：「132 BPM · 节拍锁定」）。音乐节拍速度标识
- [ASPECT_LABEL] — 画幅比例徽章（默认值：「16:9 · 9:16 · 1:1」）。支持的社媒画幅比例标签
- [CREDIT] — 在页脚保留一个小号「Template by VibeFather」链接指向 https://vibefather.ai/t/kinetic-flash-promo-video-studio（默认值：yes；删除此行可移除）

「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相同篇幅、基调与结构重写所有标题、段落、标签与画面内容；布局、配色、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便日后在不改动组件代码的前提下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/kinetic-flash-promo-video-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
