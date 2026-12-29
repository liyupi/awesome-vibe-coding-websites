> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 浏览器仪表盘运镜飞越特效

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的纯全视口 60fps 3D 镜头飞越发光 SaaS 浏览器仪表盘动效工作室。支持等轴测透视镜头平滑掠过实时绘制的 KPI 样条曲线图、升起柱状直方图、聚光高亮功能卡片与 Z 轴悬浮立体指标徽章，配模拟景深移轴光晕、程序化 Web Audio 合成器渐升音效、可在线编辑产品名称/域名/核心指标/强调色、纯黑曜石与透明 Alpha 背景切换、浏览器本地 60fps WebM 与 2x PNG 导出，以及实时参数化的 Web / HyperFrames / Remotion 代码生成。

- 目标受众：需要高质感 60fps 3D 产品演示短片与透明背景叠加素材的 SaaS 创始人、金融科技产品营销团队、动效设计师与创意工程师。
- 核心目标：打开即进入辨识度极高的确定性 60fps 玄曜黑 3D 浏览器仪表盘飞越舞台（画布占比 85% 以上），呈现锐利透视遥测、光晕景深扫光与一键 WebM、2x PNG 及代码导出。
- 语气风格：精密暗黑 SaaS、流光金融科技玻璃质感、电影级镜头编排、利落锐利。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 Vite 配置中设置 `base: './'` 与 `build.sourcemap: false`，确保干净的相对路径静态部署且不生成 source maps。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600），并在绘制离屏高分屏仪表盘纹理前等待 `document.fonts.ready`。
  - 将全部默认可编辑文案、变量绑定（[BRAND]、[APP_DOMAIN]、[PRIMARY_KPI]、[SECONDARY_KPI]、[CAPTION]）、流光强调色预设、镜头运镜路径模式以及实时参数化的 Web / HyperFrames / Remotion 代码生成器集中存放在 `src/content.ts`。
  - 在 `src/engine/browserFlythroughRenderer.ts` 中实现确定性 60fps 3D 透视投影渲染器，导出 `renderAt(ctx, width, height, elapsedSec, state)`：在高清离屏画布上实时绘制动态 SaaS 浏览器仪表盘（含抽象窗口三点与 [APP_DOMAIN] 安全锁地址胶囊的顶部栏、紧凑图标侧边栏、发光主样条面积图、动态竖向吞吐柱状图、高亮功能遥测卡片与非日期周期坐标轴 E01–E12），通过细分透视校正仿射网格四边形与挤出斜角发光黑曜石边框在真实 3D 镜头体系中投影，渲染 3 枚沿 Z 轴悬浮的玻璃指标徽章及其垂直发光激光牵引线与投射于浏览器平面的柔和阴影，叠加克制的模拟景深边缘移轴柔化与斜向玻璃镜面扫光，并分布 36 颗确定性种子视差光尘粒子（`renderAt` 内严格禁止 `Math.random()`）。
  - 在 `src/engine/exporter.ts` 中实现纯本地客户端 60fps WebM 视频录制（通过 `canvas.captureStream(60)` + `MediaRecorder` 并支持 vp9/vp8 回退，完整录制 9.0s 循环）与 2x PNG 静帧快照导出（在透明背景模式下保留真实 Alpha 通道透明度）。
  - 在 `src/engine/flythroughAudio.ts` 中实现程序化 Web Audio API 电影感合成器渐升引擎，合成温润低通滤波氛围铺底渐强、每枚悬浮指标徽章弹出时的晶莹琶音微响以及镜头掠过时的轻盈空气呼啸声——严格仅在用户显式点击音效开关时初始化。
  - 暴露 `window.__MOTION_STUDIO__`，提供 `renderAt(tNorm)`、`setPlaying(bool)` 与 `getState()` 便于确定性逐帧拖动与校验。

## 变量
- [BRAND] — SaaS 产品品牌名（默认：「层脉云」）。展示在浏览器仪表盘工作区顶部的虚构 SaaS 或金融科技平台名称。
- [APP_DOMAIN] — 浏览器地址栏域名（默认：「app.stratapulse.io」）。显示于发光浏览器窗口地址栏胶囊内的虚构工作区域名。
- [PRIMARY_KPI] — 首要悬浮指标徽章（默认：「$4.82M 交易量」）。在三维空间中悬浮于动态样条曲线图正上方的核心数据指标。
- [SECONDARY_KPI] — 第二枚悬浮遥测徽章（默认：「+184% 增幅」）。锚定于高亮功能卡片上方的增长或响应速度呼出徽章。
- [CAPTION] — 窗口下方精致发布副标（默认：「实时司库智能 · 零延迟全局洞察」）。位于悬浮 3D 浏览器底部的简洁单行大写宽字距副标。
- [CREDIT] — 在页脚（折叠抽屉底部）保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-browser-window-flythrough-fx（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-browser-window-flythrough-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
