> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 拍立得照片堆叠散落 60fps 动效工坊

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的纯舞台 60fps 确定性（`renderAt(t)`）触感拍立得相片堆叠散落动效工坊，专为 Vlog 开场、旅拍回顾与品牌画册打造。五张宽白边程序化矢量相片卡片依次落入暖亚麻编织桌面（#EAE2D3），伴随随高度动态收束的暖色投影、真实角动量惯性回弹、手写题注墨迹显影与轻柔 Web Audio 纸卡拍桌拟音——并在 `t = 0.5s–0.9s` 时即已有 3–4 张相片清晰落定构图（零空白开场帧），支持实时编辑题注与桌面色调、桌面 1440px 与移动端 390px 优雅适配、无水印 60fps WebM 与 2x PNG 导出，以及 Web / HyperFrames / Remotion 代码标签页。

- 目标受众：制作温暖触感相片散落片头与编辑风回顾叠加层的视频创作者、Vlog 博主、画册艺术指导、动效设计师与创意开发者。
- 核心目标：渲染占据 85% 以上视口面积、零空白首帧、物理阴影真实收束的确定性 60fps 相片散落动效画布，支持实时编辑题注与桌面色调、本地离线导出 60fps WebM 与 2x PNG 且零外部资源请求。
- 语气风格：温润馆藏亚麻肌理、厚实卡纸触感、复古编辑拼贴工艺、日光静谧感与清透胶片韵味。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/caveat (OFL)、@fontsource/fraunces (OFL)、@fontsource/plus-jakarta-sans (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保相对静态路径解析稳定且不输出 source maps。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/caveat`（字重 500、600）、`@fontsource/fraunces`（字重 500、600）、`@fontsource/plus-jakarta-sans`（字重 500、600、700）与 `@fontsource/jetbrains-mono`（字重 400、500），并在首帧绘制前等待 `document.fonts.ready`。
  - 在 `src/content.ts` 中集中维护默认品牌名（[BRAND]）、系列副标（[SERIES_SUBTITLE]）、全部五条可编辑相片手写题注（[CAPTION_ONE]、「港湾意式浓缩」、[CAPTION_THREE]、「陶瓦屋檐」、[CAPTION_FIVE]）、桌面色调预设、散落构图预设与画幅比例。
  - 在 `src/engine/vectorScenes.ts` 中纯以 HTML5 Canvas 2D 路径、渐变与确定性胶片颗粒构建五幅原创中世纪编辑风矢量插画（海湾渡轮灯塔、俯拍街角咖啡桌、雪松林径山脊、地中海陶瓦拱廊与黄金时刻帆船海湾）。
  - 在 `src/engine/renderPhotoStackFx.ts` 中构建确定性 60fps Canvas 2D 动效引擎，暴露 `renderAt(ctx, width, height, tSeconds, config)`，确保实时播放、时间轴拖拽、2x PNG 截图与 60fps WebM 录屏 100% 逐帧像素一致。
  - 在 `src/engine/sound.ts` 中通过 Web Audio API 合成轻柔卡纸拍桌拟音（带通滤波瞬态纸声 + 柔和低中频桌面轻叩，每张相片带确定性细微音高差异），默认静音且严格在用户首次交互后解锁。
  - 在 `src/engine/codeExport.ts` 中实现参数实时同步的 Web（Canvas/JS）、HyperFrames 与 Remotion（TSX）代码片段生成器。

## 变量
- [BRAND] — 编辑手记或 Vlog 系列标题（默认：「晴日手记」）。克制印刻于亚麻桌面舞台左上角的原创系列名称。
- [SERIES_SUBTITLE] — 精炼画册或回顾副标题（默认：「海岸风物志」）。2–4 词简洁系列副标，不含任何公历日期或年份。
- [CAPTION_ONE] — 第一张相片手写题注（默认：「晨间渡轮」）。落定后显影于第 1 张相片宽白底边的手写题注。
- [CAPTION_THREE] — 第三张相片手写题注（默认：「雪松林径」）。落定后显影于第 3 张相片宽白底边的手写题注。
- [CAPTION_FIVE] — 焦点第五张相片题注（默认：「黄金时刻」）。落定后显影于最顶层主相片宽白底边的手写题注。
- [TABLE_TINT] — 默认亚麻桌面背景色 HEX（默认：「#EAE2D3」）。温润桌面底色（如 `#EAE2D3` 暖亚麻、`#DFD6C5` 燕麦帆布、`#2D231C` 胡桃木桌）。
- [CREDIT] — 在页脚（展开的 Studio 抽屉底部）保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/polaroid-photo-stack-drop-fx（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/polaroid-photo-stack-drop-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
