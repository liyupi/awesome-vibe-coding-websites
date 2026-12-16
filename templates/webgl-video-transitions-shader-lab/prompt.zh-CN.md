> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# WebGL 视频转场着色器实验室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 构建一个大师级 WebGL 视频转场着色器实验室（'[LAB_SUBTITLE]'、'[SHADER_ENGINE]'、'[EXPORT_SPEC]'）。风格仿照权威的瑞士光学工程与调色控制台（`#0C0D11` 哑光暗房石板色、`#15171F` 着色器面板、清晰的琥珀金 `#F59E0B` 与光学青 `#06B6D4` 均匀曲线）：(1) **实时双程序化电影画面源（`Clip A` 与 `Clip B`）**——两个持续动画的高 DPI Canvas2D 纹理每帧平滑上传至 WebGL2，可从 6 个视觉丰富的运动世界中选择（`Obsidian Architectural Grid`、`Swiss Editorial Poster`、`Sunset Coastal Horizon`、`Chromatic Fluid Silk`、`Kinetic Studio Hardware`、`Vermilion Typography Flash`），使每个转场都显得格外清晰、辨识度极高；(2) **16 个真正的实时 WebGL2 GLSL 转场**，分为 4 个类别（`Optical & Camera`：Anamorphic Whip Pan、Hyper Zoom Tunnel、Circular Iris Aperture、3D Perspective Cube；`Distortion & Fluid`：Liquid Displacement Wave、Frosted Glass Refraction、Ink Bleed Mask、Page Curl Fold；`Analog & Film`：Analog Film Burn、Horizontal Slit-Scan、VHS Signal Glitch、Halftone Dot Morph；`Geometric & Split`：Chromatic RGB Split、Venetian Shutter Blinds、Radial Clock Sweep、Pixel Mosaic Dissolve）——配备实时 WebGL2 uniform 管线（以及 WebGL 不可用时的简洁 Canvas2D 回退方案）；(3) **可交互拖拽的三次贝塞尔缓动图与 Uniform 检查器**——直接在 SVG 曲线图上拖动 P1/P2 控制手柄（另有预设 `Expo Snap`、`Elastic Overshoot`、`Cinematic Quint`、`Linear`），精确拖动 `Progress (0.00 → 1.00)`，并调节 `Duration (0.3s–2.0s)`、`Intensity`、`Angle` 和 `Chromatic Aberration`；(4) **多转场演示卷轴序列器与程序化呼啸音效**——可循环播放单个当前转场，或点击 `Play 6-Cut Showreel` 在所有 6 个运动世界中连续串联 6 个精选转场，并与程序化 Web Audio 转场音效（`Air Whip Whoosh`、`Analog Film Crackle Burn`、`Digital Glitch Zap`、`Liquid Sweep`）同步；以及 (5) **真正的离线导出**——真实的 `MediaRecorder` `.webm` 演示卷轴视频（带呼啸音效！）、2x 转场中途静帧 `.png`，以及一个实时 **Copy / Download GLSL Fragment Shader & CSS Easing Code Modal**，反映用户当前激活的转场与贝塞尔曲线！

- 受众：动态设计师、WebGL 创意开发者、视频剪辑师和互动机构团队。
- 目标：打造权威的浏览器视频转场着色器工作台，让访客以 60fps 测试 16 种令人着迷的光学擦除效果、拖动缓动曲线、听到呼啸峰值，并导出 WebM 卷轴和干净的 GLSL 代码。
- 基调：精准的运动工程实验室：校准的贝塞尔样条、清晰的光学伪影、即时的触觉响应。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建（Build）：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置（Setup）：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/webgl/（clipSources.ts 6 个丰富的动画 Canvas2D 电影级素材源、transitionShaders.ts 为全部 16 种过渡提供完整的参数化 GLSL ES 3.0 片段着色器 + 代码导出字符串构建器、transitionEngine.ts WebGL2 双纹理 ping-pong 渲染器 + Canvas2D 回退、bezier.ts 精确的三次贝塞尔求解器）、src/audio/（whooshSynth.ts 使用 Web Audio 实现过渡 whoosh/burn/glitch/liquid 音效，与过渡中点同步，并使用 MediaStreamDestination）、src/exporters/（webmExporter.ts）和 src/components/（TopBar.tsx、TransitionCatalog.tsx、ShaderViewport.tsx、BezierEditor.tsx、UniformInspector.tsx、ReelTimeline.tsx、CodeAndExportModal.tsx）中构建 14+ 个模块化 TypeScript 文件。
  - 打开时预先定位到视觉上最吸引人的过渡中点高潮（在粗体建筑与朱红色排版素材之间，Liquid Displacement Wave 或 Anamorphic Whip Pan 的 progress = 0.48），以便第一张 QA 截图就能展示出 unmistakable 的光学畸变效果！
  - 验证全部 16 种着色器过渡均能干净编译，且 WebGL 着色器错误为零；在 Playwright 中跨 1440x900、1920x1080 和 390x844 移动端测试 Clip A/B 切换、Bezier 手柄拖拽、6-Cut Showreel 播放、GLSL 代码模态框和 WebM 导出。

## 变量
- [STUDIO_NAME] — 着色器实验室名称（默认："WipeForge"）。虚构的转场实验室名称
- [LAB_SUBTITLE] — 实验室描述语（默认："16 WebGL2 Optical Video Transitions"）。目录主标题
- [SHADER_ENGINE] — 渲染器规格徽章（默认："GLSL ES 3.0 · 60fps A↔B"）。技术徽章
- [EXPORT_SPEC] — 导出能力（默认："WebM Reel + GLSL Shader Code"）。输出格式徽章
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/webgl-video-transitions-shader-lab（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/webgl-video-transitions-shader-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
