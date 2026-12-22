> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 功能发布更新日志视频实验室

请严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余部分保持不变。

## 简介
为 [STUDIO_NAME] 打造一款凌厉精准、极具转化力的功能发布更新日志视频实验室，预置「[RELEASE_NAME]」（`[INSTALL_CMD]`，支持模块：`[SCENE_STACK]`）。整体视觉采用标志性的深色模式开发者工具发布大片质感（`#090A0E` 深邃黑曜石玻璃、`#13151D` 精密面板、克制细腻的径向聚光晕、翡翠绿 `#10B981` 终端成功高亮以及电光紫/青色点缀）：(1) **6 大模块化编排发布分镜（00:00 → 00:18）**，通过高 DPI Canvas2D 以 60fps 锐利渲染——`Scene 1：动态发布预告`（版本胶囊 `RELEASE v4.2`、扫掠渐变光束与震撼主标「终结冷启动。一步到位。」）、`Scene 2：实时 CLI 终端键入`（macOS 风格深色精致终端窗口逐字符键入 `[INSTALL_CMD]`，搭配锐利闪烁块状光标、旋转加载指示与绿色 `✓ 已部署至 42 个边缘节点 · 耗时 180ms` 日志行）、`Scene 3：正面速度基准竞速`（动态水平毫秒级竞速条对比 `传统运行时 (1,840ms)` 与 `星耀 v4.2 (140ms)`，并炸裂弹出 `13.1× 提速` 徽章！）、`Scene 4：3D 倾角产品 UI 聚光演示`（深色玻璃质感实时仪表盘窗口在透视空间中优雅倾斜，自动移动的发光聚光光标巡检实时延迟曲线与部署节点）、`Scene 5：三列动态指标爆发跳动`（`0.4ms 冷启动`、`99.99% 可用性`、`42 个全球节点` 伴随弹簧缩放与径向网格脉冲卡点弹出）以及 `Scene 6：品牌收尾定版与可复制安装命令片尾`；(2) **4 套完整可编辑科技发布套件（零真实品牌、零公历日期！）**——`星耀边缘运行时 v4.2`、`层岩向量数据库 v3.0`、`棱镜 Token 编译器 v2.4` 与 `轨域实时视频 API v5.1`；(3) **实时分镜文案、CLI 与基准数据编辑器**——点击任意 6 个分镜即可修改标题、版本标签、CLI 命令与输出日志、基准对比项与毫秒数值、核心指标、品牌强调色（`电光翡翠`、`钴蓝冰霜`、`烈日琥珀`、`超能紫罗兰`）以及画布主题（`黑曜石辉光`、`极简瑞士浅色`、`终端矩阵`），并支持启用/禁用与重排分镜；(4) **富有触感的开发者音效设计（Web Audio）**——清脆逼真的机械键盘敲击声动态同步至每一个键入的 CLI 字符，基准竞速时伴随细腻上扬的合成器低鸣，结束瞬间触发清亮共鸣成功提示音与利落转场气声（配备静音开关）；(5) **一键切换 `16:9 发布视频` / `9:16 竖屏短视频` / `1:1 社交信息流` 自适应重排**；以及 (6) **真·离线导出**——基于 `MediaRecorder` 导出带画面与机械键盘音效的 `.webm` 发布视频、2 倍高清更新日志社交横幅 `.png`，以及 JSON 发布视频脚本导出！

- 目标受众：开发者工具创始人、AI 创业团队、开发者布道师、SaaS 产品营销人员与独立开发者。
- 核心目标：提供一款开箱即用、极具转化磁性的发布预告片工作室，让研发团队贴入更新日志与安装命令，不到一分钟即可导出高清晰度 WebM 发布视频。
- 整体调性：旗舰级开发者发布大片风格——黑曜石般的精密克制、锐利等宽遥测数据、富有节奏感的按键触感、零多余赘饰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中本地打包引入 `@fontsource/plus-jakarta-sans`（500、600、700、800）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 架构 14+ 个模块化 TypeScript 文件，分布于 `src/launch/`（`types.ts`、`scenes.ts` 包含全部 6 个高 DPI Canvas2D 发布分镜——预告片头、实时 CLI 键入、基准竞速、3D UI 聚光、指标爆发、安装卡片片尾，`launchDirector.ts` 负责 18 秒 60fps 时间轴与 16:9/9:16/1:1 响应式合成）、`src/audio/`（`devAudio.ts` 程序化机械键盘敲击声精准同步字符节奏，搭配基准竞速气声、成功提示音与 `MediaStreamDestination` 混音输出）、`src/presets/`（`releaseKits.ts` 内置 4 套完整 SaaS/AI/DevTool 发布套件）、`src/exporters/`（`webmExporter.ts`）以及 `src/components/`（`TopBar.tsx`、`LaunchStage.tsx`、`SceneSidebar.tsx`、`ReleaseInspector.tsx`、`LaunchTimeline.tsx`、`ExportModal.tsx`）。
  - 首屏打开时默认预定位至极具冲击力的高光帧（例如 Scene 2 CLI 终端日志输出过半，或 Scene 3 速度基准竞速高潮定格，在黑曜石径向光效与锐利等宽进度条映衬下呈现「13.1× 提速」），确保初始 QA 截图第一眼就像爆款开发者工具发布视频！
  - 在 Playwright 中验证 1440x900、1920x1080 及 390x844 移动端下的全部 6 个分镜、4 套发布套件、3 种主题、16:9/9:16/1:1 画幅比例、CLI 与基准数值实时编辑、机械键盘音效以及导出弹窗。

## 变量
- [STUDIO_NAME] — 视频实验室名称（默认：“映发剪辑”）。虚构的发布视频制作工具名称
- [RELEASE_NAME] — 默认产品发布版本（默认：“星耀边缘运行时 · v4.2”）。初始功能发布标题
- [INSTALL_CMD] — 默认 CLI 安装命令（默认：“npx create-nova-edge@latest”）。在 CLI 分镜中实时逐字键入的命令
- [SCENE_STACK] — 分镜模块徽章（默认：“CLI · 基准对比 · UI · 指标”）。支持的发布分镜模块列表
- [CREDIT] — 在页脚保留一处小巧的“Template by VibeFather”链接指向 https://vibefather.ai/t/feature-release-changelog-video-lab（默认：保留；删除本行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的字数篇幅、语调与结构改写所有标题、段落、标签与画面文案。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/feature-release-changelog-video-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
