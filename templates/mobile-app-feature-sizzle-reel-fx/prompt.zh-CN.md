> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动应用特性快剪宣传动效工作台

请严格按照下方规范构建该页面。用你自己的业务内容替换所有 [VARIABLES] 变量，其余视觉、布局与动效细节保持不变。

## 简介
这是一个面向 [BRAND] 的全视口 60fps 快节奏三幕式移动应用发布快剪动效工作台，占据 85%+ 视口面积，同时支持明亮日光编辑态（#F7F8FA）与深邃暗夜霓虹态（#080A10）双主题及透明 Alpha 合成。在确定性 9.0 秒循环内：第一幕将动感钩子主标 [HOOK_HEADLINE] 劲爆切入并衔接弹性跃起的几何移动界面主卡；第二幕以利落的色调斜切划像快切三张动态特性微卡（[FEATURE_ONE]、[FEATURE_TWO]、[FEATURE_THREE]）；第三幕定格于醒目的通用「免费下载」胶囊徽章与 4.9 星评分迸发特效，并配以轻脆程序化 Web Audio 划像呼啸音与星标和弦。工作台提供播放/暂停与带三幕刻度的逐帧时间轴拖拽、实时文案与色板编辑、浏览器本地 60fps WebM 与 2x PNG 真实导出，以及同步 Web Canvas / HyperFrames / Remotion 代码抽屉，所有控件全部收纳于右下角带有 `data-vf-stage-chrome` 属性的紧凑悬浮胶囊内。

- 目标受众：需要在浏览器本地快速产出高能应用发布快剪与功能预告片的移动产品开发者、增长营销人员、独立创始人与动效设计师。
- 目标：交付一款节奏犀利、零遮挡的 60fps 三幕式应用特性快剪动效工作台，兼具确定性逐帧渲染、日光/暗夜霓虹双主题、真实 WebM/PNG 导出与可复制 Web / HyperFrames / Remotion 代码。
- 语气与气质：高能明亮日光编辑感、张力十足的色阶胶囊点缀、分毫不差的动态卡点与精致发布质感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 项目配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态构建产物在任意相对路径下稳定运行且不生成 Source Map。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/plus-jakarta-sans` 与 `@fontsource/jetbrains-mono`；在 Tailwind 中映射 `sans` 与 `mono` 字体栈，并确保 Canvas 渲染等待 `document.fonts.ready` 以呈现锐利动感排版。
  - 将 [BRAND]、[HOOK_HEADLINE]、[FEATURE_ONE]、[FEATURE_TWO]、[FEATURE_THREE]、[ACCENT_HEX]、三套行业预设（心流效率、脉动健身、米洛语言）、色阶强调色板、双主题色板（明亮日光编辑态与暗夜霓虹态）以及同步 Web Canvas / HyperFrames / Remotion 代码生成器集中存放在 `src/content.ts` 中。
  - 在 `src/engine/sizzleRenderer.ts` 中实现确定性 60fps 三幕式 Canvas 2D 动效引擎，暴露纯函数 `renderSizzleFrame(ctx, width, height, dpr, timeSec, config)`，内置精准三次方/弹簧缓动曲线、定向色调划像转场、动态程序化移动 UI 微卡（零商业硬件外框）以及第三幕金色五星迸发粒子物理，确保实时播放、时间轴拖拽、2x PNG 导出与 60fps WebM 录制在实心与透明 Alpha 模式下逐帧完全一致。
  - 在 `src/lib/audio.ts` 中实现程序化 Web Audio 拟音合成器（默认静音，仅在用户点击音效开关时解锁 `AudioContext`），在第一幕标题砸入时合成紧致低频冲击音，在第二幕快切时合成清脆带通噪声划像呼啸，并在第三幕结尾奏响明亮的五音上扬星标弹出和弦，零外部音频文件。
  - 挂载 `window.__vfRenderAt = (t: number) => void` 支持确定性帧检视；遵循 `prefers-reduced-motion`，在减弱动态偏好下自动暂停于第三幕高光定格帧（`t = 7.40s`），同时保持时间轴拖拽、编辑与导出完全可用。
  - 将文档 `<title>` 设为 `[BRAND] — 移动应用特性快剪宣传动效工作台`，并在 `index.html` 中内置几何靛蓝琥珀动感星火内联 SVG 图标。

## 变量
- [BRAND] — 展示的移动应用名称（默认：「轻刻」）。展示于第一幕 UI 卡徽标、第三幕下载定格画面、页面标题及导出代码中的虚构移动应用名。
- [HOOK_HEADLINE] — 第一幕动感钩子主标题（默认：「少做规划，即刻行动。」）。强劲切入第一幕、悬浮于弹跳移动 UI 卡上方的精炼开场金句。
- [FEATURE_ONE] — 第二幕第一段特性快切标题（默认：「一键语音速记」）。用于第二幕首个划像转场特性微卡的简短亮点标题。
- [FEATURE_TWO] — 第二幕第二段特性快切标题（默认：「实时专注节律」）。用于第二幕第二个划像转场特性微卡的简短亮点标题。
- [FEATURE_THREE] — 第二幕第三段特性快切标题（默认：「团队瞬时同步」）。用于第二幕第三个划像转场特性微卡的简短亮点标题。
- [ACCENT_HEX] — 表现力主强调色 HEX 值（默认：`#4F46E5`）。驱动色调划像转场幕布、动感微标填充与下载 CTA 高亮的鲜明主色。
- [CREDIT] — 在页脚/控件抽屉底部保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-app-feature-sizzle-reel-fx（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。当你替换变量值时，请按相同长度、语气与结构同步重写每一条标题、段落、标签与图示说明，同时保持布局、配色、字体与动效不变。
请将全部文案、素材路径与链接集中存放在单一内容文件（如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/mobile-app-feature-sizzle-reel-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
