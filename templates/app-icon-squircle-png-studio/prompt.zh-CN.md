> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# App 图标与 Squircle PNG 工作室

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余所有内容均保持不变。

## 简介
一款离线 1024x1024 2x PNG 与矢量 SVG 应用图标及超椭圆（Squircle）启动图标工作室（[BRAND]，默认预设「[DEFAULT_PRESET]」，字母徽章「[DEFAULT_MONOGRAM]」，「[EXPORT_SPEC]」）。支持创作者挑选雕塑感材质饰面、调节定向镜面高光与内倒角、组合几何矢量符号或精致双字母印记，实时检视程序坞 / 主屏幕 / 浏览器标签页多尺寸打样效果，并离线下载像素级精准的 1024px PNG 与独立 SVG 文件。

- 目标受众：独立 iOS/macOS 应用开发者、筹备新品发布的 SaaS 创始人、产品设计师与浏览器扩展创作者。
- 核心目标：在 60 秒内打造富有立体触感、可直接上架应用商店的 1024px 启动图标及清晰锐利的 16px 网站图标，同时提供实时多尺度打样与可靠的离线导出。
- 视觉调性：工业瑞士平面设计工具——纯净的中性色打样台面，确保雕琢后的图标以完整色彩保真度成为视觉焦点，不受界面杂色干扰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/fraunces (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，以确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter (400, 500, 600, 700)、@fontsource/fraunces (600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 构建共享的确定性 SVG 生成器（`src/lib/iconRenderer.ts`），输出自包含的 `1024x1024` SVG 字符串（采用真正的连续曲率超椭圆 Squircle `<path>`、定向线性 / 径向 `<defs>` 镜面高光与内缘倒角、微妙颗粒噪点滤镜或利落矢量光泽，以及居中的几何路径或字母徽章），从而保证独立 `.svg` 下载与通过离屏 HTML5 Canvas 栅格化的 `1024x1024` / `512x512` `.png` 达到 100% 像素级一致。
  - 将保存的图标变体持久化至 localStorage，并内置 8 款一键精选入门预设。

## 变量
- [BRAND] — 应用图标工作室名称（默认值：「圆矩工坊」）。虚构的视觉资产图标设计工具
- [BRAND_SLUG] — 小写域名标识（默认值：「squirclecraft」）。用于导出的图标文件名
- [DEFAULT_MONOGRAM] — 初始 1–2 位字母徽章文本（默认值：「A4」）。可编辑的字母徽章选项
- [DEFAULT_PRESET] — 初始精选材质预设（默认值：「深钴陶瓷 · 轨道徽标」）。启动时默认加载
- [EXPORT_SPEC] — 导出尺寸顶栏徽章（默认值：「1024px 主图 PNG · 512px · 矢量 SVG」）。顶栏能力标识
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/app-icon-squircle-png-studio（默认值：yes；删除此行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写每一处标题、段落、标签和图像描述。布局、色彩、字体与动效保持不变。
请将所有文案、图像路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/app-icon-squircle-png-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
