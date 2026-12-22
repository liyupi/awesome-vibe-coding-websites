> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 黄铜机械行星仪实验室

请严格按照以下规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一款博物馆级的高清 HTML5 Canvas 交互式黄铜机械行星仪（[BRAND]，默认视图「[DEFAULT_MODE]」，精选共振行星对「[DEFAULT_PAIR]」）。实时渲染精密咬合的机加工黄铜齿轮、镌刻天球刻度外圈、开普勒行星轨道（水星至土星及月球）、动态几何本轮玫瑰弦线轨迹器、行星合相瞄准线，以及可选的 Web Audio 机械擒纵滴答声效。

- 受众：天文爱好者、制表与钟表迷、教育工作者、创意编程开发者以及钟爱触感科学仪器的设计鉴赏家。
- 目标：呈现一座令人叹为观止、即开即玩的钟表级黄铜太阳系仪，开启「本轮玫瑰」模式后数秒内即可织就摄人心魄的行星轨道几何图案。
- 调性：18 世纪皇家天文台精密黄铜工艺与现代暗房仪器清晰度的融合——哑光黑曜石表盘、拉丝鎏金黄铜轮齿、镌刻刻度环与利落等宽天体坐标。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 和 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/inter`（400、500、600）和 `@fontsource/jetbrains-mono`（400、500、600）。
  - 构建利落的 HiDPI（`devicePixelRatio`）60fps HTML5 Canvas 钟表天文渲染器（`src/lib/orreryCanvas.ts`），绘制外圈 360° 镌刻黄铜刻度环、相互咬合旋转的中央黄铜驱动齿轮组、细腻的开普勒椭圆导轨、悬臂黄铜行星支臂、带立体明暗的珐琅质行星球体（含土星黄铜光环与绕地月球）、微光轨道尾迹，以及实时 **共振弦线 / 本轮玫瑰图层**，用轻盈发光的金丝弦线连接任意选定的行星对（默认地球—金星 8:13 五芒星玫瑰，并支持地球—火星、木星—土星！）。
  - 通过 Web Audio API 合成细腻逼真的机械钟表擒纵滴答声（仅在用户手动开启时优雅解锁），并支持一键导出表盘 PNG 图版。

## 变量
- [BRAND] — 行星仪仪器名称（默认：「星盘仪 Astrolabe」）。虚构的天文钟表仪器品牌
- [DEFAULT_MODE] — 默认轨道可视化模式（默认：「日心机械行星仪」）。初始机械展示视图
- [DEFAULT_PAIR] — 精选共振玫瑰行星对（默认：「地球 — 金星五瓣玫瑰」）。默认几何弦线配对
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/brass-mechanical-planetary-orrery-lab 的小号「Template by VibeFather」链接（默认：保留；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请相应重写每处标题、段落、标签和图像说明——保持相同篇幅、调性与结构。布局、配色、字体与动效保持原样。
请将所有文案、图像路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/brass-mechanical-planetary-orrery-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
