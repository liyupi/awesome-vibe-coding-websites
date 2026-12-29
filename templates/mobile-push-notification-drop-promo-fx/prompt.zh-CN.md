> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端磨砂推送通知连弹宣传动效

请严格按照下方规范构建本站点。将 [VARIABLES] 替换为你自己的内容，其余视觉、布局、动效与工程细节保持一致。

## 简介
一套纯粹舞台呈现的 60fps 磨砂日光玻璃推送通知级联掉落宣传动效工作室，包含 3 张带弹性过冲的里程碑通知横幅、锐利棱镜水平光束分隔线、累计营收里程表计数器、Web Audio 清脆晶莹提示音、磨砂日光 / 暮夜暗玻 / 透明 Alpha 三种画布模式、本地无水印 60fps WebM 与 2x PNG 导出，以及参数同步的 Web / HyperFrames / Remotion 代码导出。

- 目标受众：展示营收里程碑与会员增长战绩的 SaaS 创始人、独立电商主理人、增长营销人员与产品宣传视频创作者。
- 核心目标：以占据 85%+ 视口空间的单一通透易读磨砂玻璃通知连弹动效为核心舞台，支持实时文案自定义、确定性时间轴拖动，以及无水印 WebM/PNG 与代码一键导出。
- 语气与气质：通透轻盈、日光磨砂极简主义，兼具光学玻璃景深、锐利排版层次与庆祝里程碑的推进节奏。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化与架构要求：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态资源相对路径解析且不输出 Source Map。
  - 在 `src/main.tsx` 本地引入 `@fontsource/plus-jakarta-sans`（字重 500、600、700）、`@fontsource/inter`（字重 400、500、600）与 `@fontsource/jetbrains-mono`（字重 500、600），并在首次 Canvas 绘制前等待 `document.fonts.ready`。
  - 将默认发送方信息、3 条里程碑通知、背景主题与发送方图标色板统一维护在单一 `src/content.ts` 文件中。
  - 在 `src/engine/renderPushFx.ts` 中实现纯确定性 Canvas 渲染器，暴露 `renderAt(ctx, width, height, tSeconds, config)`，使 60fps 实时动画、时间轴拖动、透明 2x PNG 快照与 60fps WebM `MediaRecorder` 导出共用同一套渲染管线。
  - 在 `src/engine/sound.ts` 中通过 Web Audio API 合成柔和渐升的晶莹玻璃通知提示音与轻触弹性敲击声，且严格仅在用户点击交互后解锁音频上下文。
  - 在 `src/engine/codeExport.ts` 中实现参数实时同步的 Web (Canvas/JS)、HyperFrames 与 Remotion 代码片段生成器。

## 变量
- [BRAND] — 发送方应用名称（默认：「星账通」）。显示在程序化几何发送方徽章旁的虚构 SaaS 或电商应用名称。
- [ALERT_1_TITLE] — 第一条推送标题（默认：「收到新付款」）。首张掉落通知卡片的加粗标题。
- [ALERT_1_BODY] — 第一条推送内容（默认：「企业年度团队版 · +$1,490」）。简明详情文案，包含可自动累加至顶部总金额计数器的金额数值。
- [ALERT_2_TITLE] — 第二条推送标题（默认：「新增 Pro 会员」）。第二张掉落通知卡片的加粗标题。
- [ALERT_2_BODY] — 第二条推送内容（默认：「工作室席位升级 · +$390」）。简明详情文案，包含可自动累加至顶部总金额计数器的金额数值。
- [ALERT_3_TITLE] — 第三条推送标题（默认：「达成周营收目标」）。第三张掉落通知卡片的加粗标题。
- [ALERT_3_BODY] — 第三条推送内容（默认：「超额完成 108% · +$260」）。简明详情文案，包含可自动累加至顶部总金额计数器的金额数值。
- [CREDIT] — 在展开的抽屉底部保留小号「Template by VibeFather」链接，指向 https://vibefather.ai/t/mobile-push-notification-drop-promo-fx（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值编写。当你的变量值不同时，请按相同长度、语气和结构重写全部通知标题与正文，同时保持布局、色彩、排版与动效规范不变。
将全部文案、资源路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/mobile-push-notification-drop-promo-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
