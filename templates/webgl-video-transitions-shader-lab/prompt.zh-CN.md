> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# WebGL 视频转场 Shader Lab

严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余所有规范保持不变。

## 简介
为 [STUDIO_NAME]（'[LAB_SUBTITLE]'、'[SHADER_ENGINE]'、'[EXPORT_SPEC]'）打造一座大师级 WebGL 视频转场着色器实验室。整体采用瑞士光学工程与调色控制台风格（`#0C0D11` 哑光暗房石板黑、`#15171F` 着色器台面、利落琥珀金 `#F59E0B` 与光学青 `#06B6D4` uniform 曲线）：(1) **实时双路程序化影院画面源（`Clip A` 与 `Clip B`）**——两路持续动画化的高 DPI Canvas2D 纹理每帧流畅上传至 WebGL2，可在 6 个视觉截然不同的动态世界中自由切换（`黑曜建筑网格`、`瑞士编辑海报`、`日落海岸地平线`、`虹彩流体丝绸`、`动态工作室硬件`、`朱红字体闪切`），确保每一种转场都极其锐利、一目了然；(2) **16 种真正实时运行的 WebGL2 GLSL 转场**，划分为 4 大类别（`光学与镜头`：变形宽银幕甩镜、超速缩放隧道、圆形虹膜光圈、3D 透视立方体；`畸变与流体`：液态置换波纹、磨砂玻璃折射、墨水晕染遮罩、书页卷曲翻折；`模拟与胶片`：模拟胶片灼烧、水平狭缝扫描、VHS 信号故障、半调网点变形；`几何与分屏`：色散 RGB 分离、百叶窗快门、径向时钟扫掠、像素马赛克溶解）——配备完整的实时 WebGL2 uniform 管线（并在不支持 WebGL 时优雅降级至 Canvas2D）；(3) **交互式可拖拽三次贝塞尔缓动曲线图与 Uniform 检查器**——直接在 SVG 曲线图上拖拽 P1/P2 控制柄（另提供 `指数急停`、`弹性过冲`、`电影五次方`、`线性匀速` 预设），精准拖曳 `Progress (0.00 → 1.00)`，并实时调节 `Duration (0.3s–2.0s)`、`Intensity`、`Angle` 与 `Chromatic Aberration`；(4) **多转场样片串烧序列器与程序化 Whoosh 音效**——既可单曲循环当前转场，也可点击 `播放 6 镜头样片串烧`，串联 6 个精选转场横跨全部 6 个动态世界，并同步触发 Web Audio 程序化转场音效（`空气甩镜呼啸`、`模拟胶片灼烧爆裂`、`数字故障电流`、`流体扫频`）；(5) **真实离线导出**——支持真正的 `MediaRecorder` `.webm` 样片视频导出（含同步转场音效！）、2x 转场中段静态帧 `.png` 截图，以及实时反映用户当前激活转场与贝塞尔曲线的 **复制 / 下载 GLSL 片元着色器与 CSS 缓动代码弹窗**！

- 目标受众：动态图形设计师、WebGL 创意开发者、视频剪辑师与互动数字代理团队。
- 目标：打造浏览器端终极视频转场着色器工作台，让访客以 60fps 体验 16 种令人着迷的光学划像、亲手拖拽缓动曲线、聆听中段音效峰值，并一键导出 WebM 样片与整洁的 GLSL 代码。
- 语气与格调：精密外科手术般的动态工程实验室——经过校准的贝塞尔样条曲线、锐利真实的光学伪影、零延迟的触控响应。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 输出静态文件。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中本地打包导入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 规划 14 个以上模块化 TypeScript 文件，覆盖 `src/webgl/`（`clipSources.ts` 实现 6 路丰富动画 Canvas2D 影院画面源、`transitionShaders.ts` 包含全部 16 种转场的参数化 GLSL ES 3.0 片元着色器与代码导出生成器、`transitionEngine.ts` 实现 WebGL2 双纹理乒乓渲染器与 Canvas2D 降级方案、`bezier.ts` 实现高精度三次贝塞尔求解器）、`src/audio/`（`whooshSynth.ts` 基于 Web Audio 实现与转场中点同步的呼啸/灼烧/故障/流体音效，并接入 `MediaStreamDestination`）、`src/exporters/`（`webmExporter.ts`），以及 `src/components/`（`TopBar.tsx`、`TransitionCatalog.tsx`、`ShaderViewport.tsx`、`BezierEditor.tsx`、`UniformInspector.tsx`、`ReelTimeline.tsx`、`CodeAndExportModal.tsx`）。
  - 首屏加载时预置在视觉冲击力最强的转场中段高潮（例如在建筑网格与朱红字体画面之间将液态置换波纹或变形宽银幕甩镜定格于 `progress = 0.48`），确保首张质检截图即刻展现无可错认的光学畸变效果！
  - 在 Playwright 中跨 1440x900、1920x1080 与 390x844 移动端全面验证全部 16 个着色器转场均零 WebGL 编译错误，测试 Clip A/B 切换、贝塞尔控制柄拖拽、6 镜头样片串烧播放、GLSL 代码弹窗与 WebM 导出功能。

## 变量
- [STUDIO_NAME] — 着色器实验室名称（默认：「划影工坊」）。虚构的视频转场实验室名称
- [LAB_SUBTITLE] — 实验室副标题（默认：「16 款 WebGL2 光学视频转场」）。目录主标题
- [SHADER_ENGINE] — 渲染引擎规格徽章（默认：「GLSL ES 3.0 · 60fps A↔B」）。技术规格徽章
- [EXPORT_SPEC] — 导出能力标识（默认：「WebM 样片 + GLSL 着色器代码」）。输出格式徽章
- [CREDIT] — 在页脚保留一处小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/webgl-video-transitions-shader-lab（默认：是；删除此行即可移除）

「页面与区块」下的文案按上述默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相近长度、语气与结构；布局、色彩、字体与动效严格按规范保留。
将所有文案、图片路径与链接集中存放在同一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/webgl-video-transitions-shader-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
