> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端 AI 闪光灯与胶片滤镜修图应用

请严格按照下方规范构建本应用。将 `[VARIABLES]` 替换为你自己的内容，其余布局、配色、字体与交互保持不变。

## 简介
构建 `[BRAND]`，一款面向移动端的胶片模拟 LUT、自适应闪光补光与触感暗房调色应用，由真正的 HTML5 Canvas 程序化场景渲染与像素级调色引擎驱动，零外部图片请求。在移动端视口（<= 640px，按 390x844 验证）下，应用全屏贴边铺满视口，呈现原生暗房编辑器界面，保证零横向溢出，配有顶部光学参数栏、锐利 4:5 实时 Canvas 画布视口、精密刻度尺控制区与底部模式栏。在桌面端视口（> 640px，按 1440x900 验证）下，呈现哑光纯黑建筑感暗房舞台：左侧为交互式场景与预设控制台，居中偏右为无品牌商业硬件特征的哑光铝/黑曜石交互式移动视口容器（402x812px，严禁出现任何商业智能手机外观轮廓）。

- 目标用户：摄影爱好者、创意影像工具设计师、前端工程师，以及探索触感暗房交互的移动产品构建者。
- 核心目标：在 HTML5 Canvas 上实现真实即时的像素级调色体验，确保每一档 LUT 预设、刻度尺拖拽、AI 闪光自动平衡、长按原图对比、实时 RGB 直方图、配方保存与离线 PNG 导出都能以 60fps 流畅运行。
- 视觉与文案气质：充满触感的工业光学仪器精密感——哑光暗房克制美学、锐利细刻度线、简明摄影术语，杜绝营销空话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态资源在任意子路径下无误加载且不生成 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600），严禁引用外部字体 CDN。
  - 在 `tailwind.config.js` 中配置 `fontFamily` 变量：`display`（'Space Grotesk', sans-serif）、`sans`（'Inter', sans-serif）与 `mono`（'JetBrains Mono', monospace），并为所有曝光补偿（EV）、快门与 RGB 数值启用 `tabular-nums` 等宽数字。
  - 将品牌文案、场景元数据、8 款原创虚构胶片/闪光 LUT 配方与预置调色方案集中维护在 `src/content.ts`，以便更换变量后全站标签同步重写。
  - 在 `src/lib/darkroomEngine.ts` 中实现离屏程序化场景绘制器、实时 `ImageData` 像素调色管线（曝光、对比度、色温、颗粒、暗角、光晕及闪光补光曲线）与 64 档 RGB 直方图提取器；在 `src/lib/detentAudio.ts` 中实现可选 Web Audio 机械刻度声合成。

## 变量
- [BRAND] — 影像工作室应用名称（默认值：「银粒暗房」）。显示在顶栏、桌面工作室面板与导出配方标题中的虚构暗房品牌名。
- [HERO_STOCK] — 默认主打 LUT 胶卷代号（默认值：「SG-400 琥珀」）。首次加载时默认选中的虚构胶片/闪光模拟预设代号。
- [DEFAULT_SCENE] — 默认程序化画布场景（默认值：「粗野中庭」）。应用启动时默认加载的程序化建筑摄影画布场景名。
- [STUDIO_CODE] — 光学仪器编号（默认值：「DARKROOM · MK-IV」）。显示在桌面控制台与光学参数条上的工业标识代号。
- [STAGE_SUBTITLE] — 桌面端展示副标题（默认值：「实时 HTML5 Canvas 胶片模拟、自适应闪光补光与精密刻度调色。」）。显示在桌面场景按钮上方的一行简洁说明。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/mobile-ai-flash-photo-editor-app（默认：开启；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值编写。若你修改了变量，请按同等篇幅、语气与结构重写各处标题、说明、标签与视觉内容；布局、配色、字体与动效规范保持不变。
请将全部文案、素材路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块组织，方便后续更换内容而不改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/mobile-ai-flash-photo-editor-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
