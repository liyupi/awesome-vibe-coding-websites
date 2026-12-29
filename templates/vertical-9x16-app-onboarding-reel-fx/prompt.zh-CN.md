> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 竖屏 9:16 应用引导宣传片动效

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的纯舞台 60fps 确定性 9:16 竖屏社交应用发布与引导宣传片动效工作台，暴露 `renderAt(t)` 与 `window.__VF_RENDER_AT__(t)`。置身于轻盈通透的磨砂日光玻璃舞台与柔和马卡龙光晕之中，精致极简几何移动端屏幕与醒目动态钩子标题在 `t=0.4s` 即已居中明亮成画，并流畅轮播 3 幕清晰矢量移动 UI 功能场景，配合动态指针点按涟漪、弹性弹簧转场与手势解锁的 Web Audio 清脆点按提示音。支持实时编辑应用名/三幕钩子标题/CTA/色板、9:16 / 1:1 / 16:9 画幅切换、透明/纯色背景切换、无水印本地导出 60fps WebM 与 2x PNG，以及 Web / HyperFrames / Remotion 代码片段复制。

- 目标受众：打造利落竖屏应用发布短片与社交宣传视频的独立移动应用开发者、产品营销人员、创业创始人及 UI 动效设计师。
- 核心目标：交付占据高比例视口的确定性 60fps 高分屏 Canvas 2D 竖屏应用宣传动效工作台，确保移动屏幕与动态主标题在 `t=0.4s-0.8s` 即清晰鲜活，在 1440px 桌面端与 390px 移动端均实现零溢出、零胶囊重叠、本地导出 WebM/2x PNG 及零外部请求。
- 语气风格：磨砂日光光学玻璃融合欢快灵动清晰度：通透白瓷日光、半透明悬浮卡片、柔和粉彩强调与轻盈弹性动效。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 以及 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/plus-jakarta-sans`、`@fontsource-variable/inter` 与 `@fontsource-variable/jetbrains-mono`，并在首次画布绘制前等待 `document.fonts.ready`。
  - 将全部默认变量（[BRAND]、[HOOK_1]、[HOOK_2]、[HOOK_3]、[CTA_LABEL]、[ACCENT_COLOR]）、3 幕程序化移动 UI 功能场景标签与指标、精选俏皮日光色板预设、背景预设（`'daylight'`、`'dark'`、`'transparent'`）、画幅比例（`'9:16'`、`'1:1'`、`'16:9'`）与文案集中维护在 `src/content.ts`。
  - 在 `src/engine/renderOnboardingReelFx.ts` 中构建确定性 HTML5 Canvas 2D 动效渲染器并导出 `renderAt(ctx, width, height, tSeconds, config)`，严禁调用 `Math.random()`，同时在挂载时注册 `window.__VF_RENDER_AT__ = (t: number) => void`，使自动化校验或时间轴拖动可精准渲染任意秒数画面。
  - 在 `src/engine/sound.ts` 中通过 Web Audio API 合成轻柔晶透玻璃点按声与轻盈上扬的场景切换和弦，严格在用户交互后解锁且默认静音。
  - 在 `src/engine/codeExport.ts` 中构建实时随参数同步的 Web（Canvas/HTML）、HyperFrames（确定性 9.0s 时间轴）与 Remotion（60fps TSX 合成）代码片段生成器。

## 变量
- [BRAND] — 应用名称（默认：「花序专注」）。展示于悬浮品牌胶囊与启动就绪终幕卡片中的虚构移动应用名。
- [HOOK_1] — 第 1 幕动态钩子标题（默认：「轻点即刻锁定专注」）。第 1 幕（轻点锁定日常仪式）期间呈现的醒目短标题。
- [HOOK_2] — 第 2 幕动态钩子标题（默认：「见证微小进步复利」）。第 2 幕（实时节律洞察）期间呈现的醒目短标题。
- [HOOK_3] — 第 3 幕动态钩子标题（默认：「每日数秒轻盈启程」）。第 3 幕（就绪启程终幕）期间呈现的醒目短标题。
- [CTA_LABEL] — 终幕行动按钮文案（默认：「免费开启专注流」）。第 3 幕中被动态指针点按的主按钮文案。
- [ACCENT_COLOR] — 核心俏皮强调色 HEX（默认：「#2563EB」）。驱动激活高亮、指针点按涟漪、图表渐变与 CTA 填充色的主强调色。
- [CREDIT] — 在页脚（Studio 抽屉底部）保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/vertical-9x16-app-onboarding-reel-fx（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/vertical-9x16-app-onboarding-reel-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
