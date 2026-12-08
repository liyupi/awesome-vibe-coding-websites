> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Liquid Glass Spatial App Showcase

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND]（[TAGLINE]）打造一场令人惊叹的液态玻璃空间生产力套件展示，渲染在明亮的深暮光靛蓝与极光青绿氛围网格画布之上（纯 CSS/SVG——零库存照片）。每块玻璃面板均采用分层 backdrop-filter 模糊、发丝级高光内边框，以及随光标角度变化的径向光泽高光。页面流程：(1) 悬浮玻璃胶囊导航栏，带几何棱镜标志 + [BRAND]、跳转链接（#stage、#playground、#apps、#pricing）、声音开/关 Web Audio 切换（默认静音，或在首次用户手势时平滑激活，通过 Web Audio API 合成柔和的玻璃咔嗒声/铃声，零外部音频文件），以及“加入早期访问”CTA；(2) 首屏全视口 Hero 空间画布，位于 1440x900 折叠线以上：清晰的主标题（[HERO_HEADLINE]）、简洁的副标题，以及一个可交互的分层空间窗口舞台，其中 3 个磨砂玻璃窗口（Focus Notes、Ambient Audio Mixer、Spatial Calendar）可点击聚焦、在玻璃平面上拖动，或通过底部悬浮玻璃 Dock 切换，并带有平滑的物理弹簧放大效果；(3) 交互式液态玻璃材质实验室（#playground）：模糊半径（8px-40px）、高光边缘强度、磨砂色调（Glacier / Aurora / Rose Quartz / Obsidian Smoke）和光照仰角的实时滑块，可立即变换多层玻璃卡片堆叠，并输出可实时复制的 CSS 令牌；(4) 空间套件能力 Bento 网格（#apps）：4 张触感卡片，展示自适应深度层、手势 Dock、聚焦调暗和空间快捷键，并带有交互式悬停高光追踪；(5) 透明定价与早期访问层级（#pricing）：Solo / Studio / Enterprise 玻璃卡片，带月度/年度计费切换 + 交互式早期访问抽屉模态框；(6) 极简玻璃页脚（[CONTACT_EMAIL]，零日历年份）。

- 受众：注重设计的 SaaS 创始人、空间 UI 产品团队、创意技术专家，以及展示触感下一代应用的独立软件开发者。
- 目标：交付一场令人难忘、流畅 60fps 的触感液态玻璃展示，让访客立即把玩可拖拽的玻璃窗口、Dock 放大效果、实时玻璃光学滑块和微妙的 Web Audio 定位感。
- 基调：明亮、精密打造、失重、光学纯净——将物理玻璃光学转化为响应式网页工艺。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 使用原生 Web Audio API（oscillator + gain envelope）实现 src/lib/sound.ts，用于轻柔的水晶质感点击声、dock 滴答声和聚焦提示音——严格在用户手势之后初始化，并在导航栏中提供可见的静音/取消静音切换。
  - 支持光标跟踪的 CSS 自定义属性（--mx、--my），用于玻璃面板上的镜面边缘光泽，并提供干净的 prefers-reduced-motion 静态半透明回退方案。
  - 将所有文案、空间窗口预设、playground 色调和定价层级集中到 src/content.ts 中。

## 变量
- [BRAND] — 空间套件产品名称（默认："LumenOS"）。虚构的空间生产力软件品牌名
- [TAGLINE] — 简短产品标语（默认："Work in layered light."）。4-6 个词的精炼空间软件标语
- [HERO_HEADLINE] — 主视觉展示标题（默认："Spatial windows sculpted from light and depth."）。令人难忘的主视觉展示标题
- [CONTACT_EMAIL] — 早期访问邮箱（默认："hello@lumenos.example"）。虚构的联系地址
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/liquid-glass-spatial-app-showcase（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/liquid-glass-spatial-app-showcase?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
