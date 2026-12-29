> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 屏幕缩放聚光标注动效

请严格按照下方规范构建本作品。将 [VARIABLES] 替换为你自己的值；其余设计、布局、动效与工程约束保持完全一致。

## 简介
为 [BRAND] 构建一套全视口 100vw x 100vh 电影级 60fps 屏幕录制缩放聚光标注动效舞台：采用纯代码 HTML5 Canvas 2D 绘制精密 SaaS 界面，结合临界阻尼弹簧镜头推拉缩放、贝塞尔曲线光标滑行与点击波纹环、径向背景压暗聚光遮罩、悬浮磨砂标注胶囊、细腻 Web Audio 交互音效，并在右下角内置带有 [data-vf-stage-chrome] 属性的极简悬浮控制胶囊，收纳播放/拖拽进度、实时自定义抽屉、离线 60fps WebM 与 2x PNG 导出以及可复制的 Web / HyperFrames / Remotion 代码面板。

- 目标受众：需要制作高质感产品发布短片、SaaS 功能演示、更新日志视频与社交媒体短视频的创始人、产品营销人员、开发者布道师与视频创作者。
- 核心目标：呈现即刻抓人眼球的零干扰纯舞台动效，在 t=0 时直接定格于标志性的放大聚光标注主画面，以确定性 60fps 无缝循环播放，支持实时修改文案、目标聚焦区域、配色、播放速度与画幅比例，并可离线导出无水印 WebM 视频、2x PNG 静帧及可直接落地的框架代码。
- 视觉调性：精密微光金融科技电影质感——深邃黑曜石摄影棚打光、锐利克制的界面几何、丝滑物理弹簧缓动、内敛高光反射、零视觉杂讯。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保静态资源在任意子路径下正常加载且不输出 Source Map。
  - 在 src/main.tsx 中直接引入 @fontsource/plus-jakarta-sans (500, 600, 700, 800)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)，并等待 document.fonts.ready 就绪后再执行 Canvas 文本重绘。
  - 将源自 [BRAND]、[CALLOUT_TITLE]、[CALLOUT_DETAIL]、[HIGHLIGHT_METRIC] 与 [ACCENT_COLOR] 的全部默认文案、聚光目标区域定义、预设主题色板与变量值集中管理在 src/content.ts 中，确保修改默认值即可同步更新全部画布帧与代码片段。
  - 在 src/engine/renderer.ts 中实现纯函数确定性 Canvas 渲染器 renderScene(ctx, width, height, t, config)，严禁使用 Math.random()，不依赖帧间隔累积状态，并在 window 上挂载 window.__vfRenderAt = (t: number) => void 与 window.__vfDuration = 6.0 以便逐帧精确捕获。
  - 在 src/engine/exporter.ts 中实现离线 2x PNG 与 60fps WebM 导出：通过高 DPI 离屏 Canvas 调用同一套 renderScene 函数，结合 MediaRecorder 使用 video/webm;codecs=vp9（自动降级至 vp8 / video/webm），确保导出文件不含任何界面控制条或水印。
  - 在 src/engine/audio.ts 中使用纯 Web Audio API 合成细腻触感音效（轻柔机械开关点击音、柔和镜头推拉空气呼啸声、确认和弦轻鸣），默认严格静音，仅在用户主动交互后通过悬浮胶囊开关启用。

## 变量
- [BRAND] — 产品品牌名称（默认：「隼翼支付」）。显示在程序化绘制应用工作台中的虚构 SaaS 产品名。
- [CALLOUT_TITLE] — 聚光标注主标题（默认：「瞬时跨境路由」）。悬浮标注胶囊中展示的精炼功能标题（2-4 词 / 4-8 字）。
- [CALLOUT_DETAIL] — 聚光标注副文案（默认：「140ms 完成零费率资金清算」）。悬浮标注胶囊中的简明功能说明。
- [HIGHLIGHT_METRIC] — 聚焦卡片核心数值（默认：「¥986,400」）。在放大后的界面目标卡片中重点突出的核心数字。
- [ACCENT_COLOR] — 主微光强调色 HEX（默认：「#10B981」）。控制聚光描边、点击波纹环、开关辉光与折线渐变的强调色。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/screen-zoom-callout-spotlight-fx（默认：是；删除本行即可移除）

「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请保持同等字数、语气与结构改写全部标题、说明、标签与画面文案；布局、配色、字体与动效规范保持不变。
请将全部文案、素材配置与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/screen-zoom-callout-spotlight-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
