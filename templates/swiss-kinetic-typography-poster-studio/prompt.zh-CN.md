> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 瑞士动态字体海报工作室

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的极具张力的国际主义平面风格动态海报与展览视觉工作室，预置主标题“[DEFAULT_HEADLINE]”与展讯信息“[DEFAULT_VENUE]”（“[EXPORT_SPEC]”）。将 6 套经典瑞士几何海报网格与实时 60fps 动态演绎、相位定格拖拽控制，以及纯离线 2x PNG + 独立矢量 SVG 导出融为一体。

- 受众：平面设计师、字体排版爱好者、展览策展人、独立音乐厂牌以及创意前端开发者。
- 目标：交付一间气质纯正的瑞士现代主义平面设计工作室，让每一套网格比例、几何形体、动态波浪与孔版印刷油墨配色都能清晰渲染，并直接导出印刷级锐利的 2x PNG 与纯净矢量 SVG。
- 调性：中世纪苏黎世展览印制工坊——无畏的三原色油墨对比、精准如刃的数学网格与零冗余视觉噪点。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中始终设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700, 800, 900) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 通过确定性参数化 SVG 精准渲染实时海报舞台（开启动态时以 60fps 流畅运行，或定格在用户手动拖动的任意 0.00–1.00 相位），确保“导出独立 SVG”（直接下载规范 `.svg`）与“导出 2x PNG”（离屏 HTML5 Canvas 2 倍高清栅格化下载）在纯离线状态下 100% 一致生效。

## 变量
- [BRAND] — 海报工作室工具名（默认：“栅格六四”）。虚构的瑞士平面工作室名称
- [BRAND_SLUG] — 导出文件名前缀（默认：“rastergrid”）。用于下载的 .png 与 .svg 文件名
- [DEFAULT_HEADLINE] — 预置海报主标题（默认：“模数声形展”）。大字号瑞士展览主标题
- [DEFAULT_VENUE] — 预置展讯元数据（默认：“04 号展厅 · 10 月 14 日 — 11 月 28 日”）。不含公历年份的利落展期行
- [EXPORT_SPEC] — 顶栏输出能力徽章（默认：“2x 视网膜 PNG + 纯净 SVG”）。工作室工具栏能力胶囊
- [CREDIT] — 在页脚保留一个低调的“Template by VibeFather”链接指向 https://vibefather.ai/t/swiss-kinetic-typography-poster-studio（默认：保留；删除本行即可移除）

“页面与区块”下的文案均按默认值编写。如果你的变量值不同，请围绕你的设定重写每一处标题、段落、标签与配图——保持相近篇幅、语气与结构。布局、配色、字体与动效保持如下规范。
请将所有文案、图片路径与链接集中存放在同一个内容文件中（例如 `src/content.ts`），按区块键名索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/swiss-kinetic-typography-poster-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
