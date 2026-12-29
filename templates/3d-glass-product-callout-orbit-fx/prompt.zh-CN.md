> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 玻璃产品环绕标注动效工作室

请严格按照下方规范构建本页面。将方括号中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、交互与动效全部保持一致。

## 简介
这是一个占满 85% 以上视口的 60fps 确定性全屏视频动效工作室，在暖调建筑图纸网格画布（#F4F1E8，支持一键切换真透明 Alpha 通道）上呈现一枚原创 3D 悬浮雕塑级精密核心，配有三枚环绕悬浮的磨砂玻璃技术标注卡片、动态直角引线、发光指示光束与等宽遥测计数器。内建播放/暂停、时间轴拖动、Web Audio 合成器扫描音效、实时文案与主题色定制、无水印 60fps WebM 视频与 2x 高清 PNG 导出，以及收纳于右下角紧凑浮层栏中的 Web / HyperFrames / Remotion 三端代码导出抽屉。

- 目标受众：制作精密硬件发布短片、工业设计拆解演示与电商卖点宣传片的动态设计师、产品团队与创意前端开发者。
- 核心目标：交付一个开箱即播、逐帧确定性的 3D 卖点环绕标注动效工作室，确保视口预览、60fps WebM 导出、2x PNG 截图与 HyperFrames/Remotion 代码 100% 同步一致。
- 品牌语气：瑞士编辑感工业制图规格、暖纸建筑精密工艺、利落克制的动态清晰度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出纯静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 项目配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/` 可在任意子路径下直接作为静态文件运行。
  - 在 `src/main.tsx` 中导入 `@fontsource/instrument-serif/400.css`、`@fontsource/plus-jakarta-sans`（400/500/600/700）与 `@fontsource/jetbrains-mono`（400/500/600），并在首次导出快照前等待 `document.fonts.ready`，确保 Canvas 渲染精确的内嵌字体。
  - 将全部 3D 透视投影、拉丝钛金/黄铜/蓝宝石雕塑核心、工程图纸网格、磨砂玻璃标注卡、折线指示光束与遥测计数器集中在纯确定性渲染引擎 `src/engine/orbitScene.ts` 中，导出 `renderAt(ctx, width, height, timeSec, config)`，使 60fps 实时播放、2x PNG 导出与 60fps WebM 录制像素级一致且不受无头环境 WebGL 黑屏风险影响。
  - 将默认文案、强调色预设与 Web/HyperFrames/Remotion 动态代码生成模板统一放在 `src/content.ts`；将 `MediaRecorder`/PNG 导出逻辑抽离到 `src/lib/exporter.ts`，将 Web Audio 合成扫频音效抽离到 `src/lib/sound.ts`。

## 变量
- [BRAND] — 虚构硬件工作室名称（默认：「北境光学」）。安静压印在图纸左上角留白处的编辑感厂牌标识。
- [PRODUCT_NAME] — 雕塑感产品型号标题（默认：「KOVA-01 声场谐振核心」）。与厂牌并列展示的原创虚构硬件型号名称。
- [CALLOUT_ONE] — 热点 1（标题 | 数值 | 说明）（默认：「蓝宝石棱镜 | 99.4% | 多层镀膜折射光学内核」）。以竖线分隔的环绕标注 01 标题、等宽数值与简短技术说明。
- [CALLOUT_TWO] — 热点 2（标题 | 数值 | 说明）（默认：「钛金云台环 | 0.02mm | 五轴精密倒角机械外圈」）。以竖线分隔的环绕标注 02 标题、等宽数值与简短技术说明。
- [CALLOUT_THREE] — 热点 3（标题 | 数值 | 说明）（默认：「光圈叶片组 | 148 Hz | 谐波静音阻尼驱动机构」）。以竖线分隔的环绕标注 03 标题、等宽数值与简短技术说明。
- [CREDIT] — 在控制抽屉底部保留一行小号「Template by VibeFather」署名链接指向 https://vibefather.ai/t/3d-glass-product-callout-orbit-fx（默认：保留；删除此行可移除）。

下方「页面与区块」中的示例文案均基于默认值撰写。若你的变量值不同，请按同等篇幅、语气与结构重写全部标题、指标与说明；布局、配色、字体与动效保持原规范不变。
请将所有文案、路径与链接集中维护在一个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续只改数据即可完成替换，无需改动组件结构。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-glass-product-callout-orbit-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
