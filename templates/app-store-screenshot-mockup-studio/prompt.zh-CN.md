> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# App Store 截图样机工作室

请严格按照以下说明构建此网站。用你的内容替换 [VARIABLES]，其余部分保持不变。

## 简介
面向 [BRAND] 打造的明快全景式 5 联应用商店截图设计工作室，首屏预加载一套完整的「[SAMPLE_APP]」五屏发布方案，默认采用「[DEFAULT_PALETTE]」配色（“[EXPORT_SPEC]”）。用户可自由编辑每一屏的文案、设备姿态、弥散渐变背景与应用界面内容（内置程序化 UI 或本地上传 PNG/JPG 截图），并在离线环境下直接导出锐利的 2x HTML5 Canvas PNG 图片。

- 受众：独立移动应用开发者、产品营销团队以及负责交付 iOS 与 Android 商店展示页的设计工作室。
- 目标：以一款即时响应、充满视觉愉悦感的全景工作室替代按月付费的截图 SaaS 工具，一键输出堪比专业设计机构水准的 2x 高清应用商店截图。
- 调性：明快的瑞士平面风与现代应用发布美学碰撞——极具活力的色彩工艺、利落字体排印与细腻精准的操控手感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/bricolage-grotesque (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中始终设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/bricolage-grotesque（600、700、800）、@fontsource/plus-jakarta-sans（400、500、600、700）与 @fontsource/jetbrains-mono（400、500）。
  - 构建真实的 HTML5 Canvas 2x 导出渲染器，精确绘制当前激活屏（或完整 5 屏全景长图），涵盖弥散渐变网格、标题排版、悬浮胶囊亮点、无边框玻璃机身轮廓，以及用户上传的真实截图或选定的程序化应用 UI 画面。

## 变量
- [BRAND] — 工作室工具名称（默认值：「首屏工坊」）。虚构的截图样机工作室品牌
- [BRAND_SLUG] — 导出文件名前缀（默认值：「launchstrip」）。用于导出 PNG 文件的命名前缀
- [SAMPLE_APP] — 预加载示例移动应用名称（默认值：「诺玛财富」）。初始加载展示的虚构移动应用
- [DEFAULT_PALETTE] — 初始全景背景主题（默认值：「电光钴蓝与珊瑚红」）。默认配色方案标签
- [EXPORT_SPEC] — 画布分辨率规格标签（默认值：「6.7" 屏幕 · 2x 高清 PNG」）。顶部栏分辨率胶囊
- [CREDIT] — 在页脚保留一个轻巧的「Template by VibeFather」链接指向 https://vibefather.ai/t/app-store-screenshot-mockup-studio（默认值：yes；删除此行即可移除）

「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相同的篇幅、语气与结构重写每一条标题、段落、标签和配图说明；布局、色彩、字体和动效保持不变。
将所有文案、图片路径和链接统一存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/app-store-screenshot-mockup-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
