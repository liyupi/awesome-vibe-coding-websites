> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 应用图标与 Squircle PNG 工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个离线的 1024x1024 2x PNG 和矢量 SVG 应用图标与 squircle 启动器工作室（[BRAND]，默认预设 '[DEFAULT_PRESET]'，字母组合 '[DEFAULT_MONOGRAM]'，'[EXPORT_SPEC]'）。让构建者挑选雕塑般的材质饰面，调整定向高光照明和内斜面，组合几何矢量标记或清晰的字母组合，查看实时 Dock/主屏幕/网站图标（Favicon）尺寸校样，并离线下载像素级精确的 1024px PNG 和独立 SVG 文件。

- 受众：独立 iOS/macOS 应用开发者、发布新产品的 SaaS 创始人、产品设计师和浏览器扩展构建者。
- 目标：在 60 秒内创建触感十足、可直接上架 App Store 的 1024px 启动器图标和 16px 清晰的网站图标（Favicon），具备实时多尺寸校样和保证的离线导出。
- 基调：工业瑞士图形工具——干净中性的校样表面，让雕塑般的图标以全色保真度闪耀，不受 UI 干扰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/fraunces (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对的 ./assets/... 脚本和样式表（绝不要使用绝对的 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）、@fontsource/fraunces（600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个共享的确定性 SVG 生成器（`src/lib/iconRenderer.ts`），生成自包含的 `1024x1024` SVG 字符串（使用真正的连续曲率超椭圆圆角方形 `<path>`、方向性线性/径向 `<defs>` 高光与内缘斜面、细微噪点/颗粒滤镜或清晰的矢量光泽，以及居中的几何路径或字母组合），使独立的 `.svg` 下载和离屏 HTML5 Canvas 在 `1024x1024` / `512x512` `.png` 上的栅格化结果 100% 一致。
  - 将保存的图标变体持久化到 localStorage，并包含 8 个一键精选入门预设。

## 变量
- [BRAND] — 应用图标工作室名称（默认："SquircleCraft"）。虚构的视觉资产图标工作室
- [BRAND_SLUG] — 小写域名标识（默认："squirclecraft"）。用于导出的图标文件名
- [DEFAULT_MONOGRAM] — 初始 1–2 个字母的字母组合文字（默认："A4"）。可编辑的字母组合选项
- [DEFAULT_PRESET] — 初始精选材质预设（默认："Deep Cobalt Ceramic · Orbit Mark"）。启动时加载
- [EXPORT_SPEC] — 导出尺寸标题徽章（默认："1024px Master PNG · 512px · Vector SVG"）。顶栏能力标签
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/app-icon-squircle-png-studio（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/app-icon-squircle-png-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
