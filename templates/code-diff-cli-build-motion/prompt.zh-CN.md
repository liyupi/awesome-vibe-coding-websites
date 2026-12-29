> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 代码差异与命令行构建动效

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互细节保持不变。

## 简介
面向 [BRAND] 的独立原子级 60fps 开发者动效工作台，专注于呈现 [CLI_TOOL] 命令行执行与 [TARGET_FILE] 红绿代码差异（Code Diff）同步演进，并最终引爆实时构建流与翠绿测试通过光爆。用户可实时编辑终端命令、补丁代码行、布局模式、明暗荧光终端主题、键击节奏与光爆强度，拖拽确定性时间轴逐帧检视，离线导出真实 60fps WebM 视频或 2x 透明 PNG 静帧，并一键复制 HTML+GSAP、Remotion TSX 或 React Motion 代码。

- 目标受众：需要制作更新日志预告片、文档演示循环动画与产品发布片的开发者工具创始人、开源项目维护者、开发者关系工程师及技术视频创作者。
- 核心目标：页面加载即自动渲染锐利流畅的 60fps 代码差异与命令行构建动效，同时在零后端条件下提供顺手的补丁编辑、明暗主题切换、离线 WebM/PNG 抓拍与多引擎代码导出。
- 气质基调：高质感荧光终端清晰度、瑞士平面式代码差异精度、富有机芯韵律的键击节奏、杜绝冗余营销修饰。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/sora (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 vite.config.ts 中配置 base: './'、plugins: [react(), tailwindcss()] 以及 build: { sourcemap: false, outDir: 'dist' }。
  - 在 src/main.tsx 中引入 @fontsource/sora (500, 600, 700)、@fontsource/dm-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600, 700)，并在执行 Canvas 2D 等宽字形排布前等待 document.fonts.ready。
  - 将项目组织为 18 个清晰模块化的 TypeScript 与 React 文件：src/content.ts、src/types.ts、src/engine/keystrokeTiming.ts、src/engine/syntaxTokenizer.ts、src/engine/burstParticles.ts、src/engine/diffRenderer.ts、src/engine/presets.ts、src/engine/audioSynth.ts、src/engine/exporter.ts、src/engine/codeSnippets.ts、src/components/StudioHeader.tsx、src/components/CinemaStage.tsx、src/components/TransportBar.tsx、src/components/DiffPatchEditor.tsx、src/components/InspectorPanel.tsx、src/components/CodePanel.tsx、src/components/StatusToast.tsx 以及 src/components/StudioFooter.tsx。
  - 实现严格受归一化进度 t 属于 [0, 1] 驱动的纯确定性 Canvas 2D 合成器 renderCodeDiffCliFrame(ctx, width, height, t, state)，计算带随机种子的变速键击字符偏移、语法高亮红绿差异行展开、实时模块编译进度条与径向几何测试通过光爆粒子——确保丝滑 60fps 播放、Alpha 模式下纯净 alpha=0 透明合成，以及实时预览、2x PNG 抓拍与 60fps WebM 导出完全一致。
  - 将全部默认变量、代码补丁区块、CLI 步骤日志、主题色票与文件名前缀集中维护在 src/content.ts 中，使替换 [BRAND]、[CLI_TOOL]、[TARGET_FILE]、[BUILD_COMMAND] 或 [PASS_SUMMARY] 时画布、控件与复制代码保持整体同步。

## 变量
- [BRAND] — 开发者动效工作台品牌名（默认：「补丁脉动」）。展示在顶栏并作为导出文件名前缀的简短虚构品牌名。
- [CLI_TOOL] — 虚构命令行工具名（默认：「kestrel」）。用于提示符终端、构建日志与代码片段的虚构 CLI 可执行命令名。
- [TARGET_FILE] — 补丁目标源文件路径（默认：「src/runtime/lockfree-queue.ts」）。展示在代码差异面板顶部的相对文件路径。
- [BUILD_COMMAND] — 终端键入构建命令（默认：「kestrel test --diff --strict」）。序列开场时按拟真变速键击节奏逐字敲出的命令。
- [PASS_SUMMARY] — 最终测试套件通过摘要（默认：「48 项通过 · 0 项失败 · 99.4% 覆盖率」）。在翠绿测试通过光爆阶段点亮的验证横幅文案。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/code-diff-cli-build-motion（默认保留；删除此行即可移除）

以下「页面与区块」中的文案按默认值撰写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与画面文案，保持布局、配色、字体与动效不变。
将所有文案、图片路径与链接集中在同一份内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续替换内容而不必修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/code-diff-cli-build-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
