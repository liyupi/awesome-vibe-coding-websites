> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# App Store 截图样机工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个充满活力的全景式 5 屏移动商店截图设计器，面向 [BRAND]，预载了针对“[SAMPLE_APP]”的完整 5 屏发布活动，使用“[DEFAULT_PALETTE]”（“[EXPORT_SPEC]”）。用户可编辑每一屏的文案、姿势、网格背景和应用屏幕（内置程序化 UI 或上传 PNG/JPG），并离线导出清晰的 2x HTML5 Canvas PNG。

- 受众：独立移动应用开发者、产品营销人员和设计工作室，他们正在发布 iOS 和 Android 商店列表。
- 目标：用即时、视觉愉悦的全景工作室替代付费的订阅式截图 SaaS 工具，以 2x 分辨率输出清晰、代理级品质的商店截图。
- 基调：明亮的瑞士风格与 App Launch 风格相结合的设计工作室——充满活力的色彩工艺、清晰的排版、触感精准的控制。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/bricolage-grotesque (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对的 ./assets/... 脚本和样式表（绝不要使用绝对的 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/bricolage-grotesque（600、700、800）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 构建一个真正的 HTML5 Canvas 2x 导出渲染器，绘制当前活动幻灯片（或完整的 5 张幻灯片全景展示表），包括渐变网格、排版、浮动胶囊标注、无边框玻璃手机轮廓，以及用户上传的截图或选定的程序化应用 UI 屏幕。

## 变量
- [BRAND] — 工作室工具名称（默认："LaunchStrip"）。虚构的截图工作室品牌
- [BRAND_SLUG] — 导出文件名前缀（默认："launchstrip"）。导出的 PNG 文件的前缀
- [SAMPLE_APP] — 预加载的示例移动应用名称（默认："Noma Wealth"）。初始加载时展示的虚构移动应用
- [DEFAULT_PALETTE] — 初始全景背景主题（默认："Electric Cobalt & Coral"）。默认配色方案标签
- [EXPORT_SPEC] — 画布分辨率规格标签（默认："6.7" Display · 2x Crisp PNG"）。页头分辨率胶囊标签
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/app-store-screenshot-mockup-studio（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/app-store-screenshot-mockup-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
