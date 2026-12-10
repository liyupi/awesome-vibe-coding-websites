> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 瑞士动态字体海报工作室（Swiss Kinetic Typography Poster Studio）

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个大胆的国际主义排版风格动态海报与展览图形工作室，面向 [BRAND]，预置 '[DEFAULT_HEADLINE]' 于 '[DEFAULT_VENUE]'（'[EXPORT_SPEC]'）。将 6 套瑞士几何海报网格与实时 60fps 动态动画、相位定格擦洗，以及真实的离线 2x PNG + 独立 SVG 导出相结合。

- 受众：平面设计师、字体排印爱好者、展览策展人、独立音乐厂牌和创意开发者。
- 目标：交付一个无可置疑地地道的瑞士现代主义图形工作室，其中每个网格比例、几何形式、动态波形和 Risograph 油墨配对都能清晰渲染，并以印刷级锐利的 2x PNG 和纯矢量 SVG 导出。
- 基调：世纪中叶苏黎世展览工坊——无畏的 primary ink（主色油墨）对比、锐利如刀的数学网格、零杂乱。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对的 ./assets/... 脚本和样式表（绝不要使用绝对的 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600、700、800、900）和 @fontsource/jetbrains-mono（400、500、600）。
  - 通过确定性的参数化 SVG 干净地渲染实时海报舞台（当动态运动激活时以 60fps 平滑动画，或在任意用户拖动的阶段 0.00–1.00 暂停），以便 Export Standalone SVG（直接干净的 .svg 下载）和 Export 2x PNG（以 2x 分辨率进行离屏 HTML5 Canvas 光栅化）两者都能 100% 一致地离线工作。

## 变量
- [BRAND] — 海报工作室工具名称（默认："RasterGrid 64"）。虚构的瑞士平面设计工作室名称
- [BRAND_SLUG] — 导出文件名前缀（默认："rastergrid"）。用于下载的 .png 和 .svg 文件名
- [DEFAULT_HEADLINE] — 预加载的主海报标题（默认："MODULAR SOUND FORM"）。大写瑞士展览标题
- [DEFAULT_VENUE] — 预加载的展览元数据（默认："HALL 04 · 14 OCT — 28 NOV"）。不含年份；简洁的瑞士日期行
- [EXPORT_SPEC] — 页眉输出规格徽章（默认："2x Retina PNG + Clean SVG"）。工作室工具栏能力胶囊
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/swiss-kinetic-typography-poster-studio（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块键控，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/swiss-kinetic-typography-poster-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
