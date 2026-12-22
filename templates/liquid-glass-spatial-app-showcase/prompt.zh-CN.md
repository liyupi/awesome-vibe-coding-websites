> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 液态玻璃空间应用展示页

请严格按照以下说明构建此网站。仅将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [BRAND]（[TAGLINE]）打造的惊艳液态玻璃空间生产力套件展示页，铺展于流光溢彩的深暮靛蓝与极光冰青氛围网格画布之上（纯 CSS/SVG 实现，零图库照片）。每一块玻璃面板均运用多层 backdrop-filter 模糊、极细镜面内描边，以及跟随光标角度流转的径向光泽高光。整页脉络如下：（1）悬浮玻璃胶囊导航栏，含几何棱镜图标 + [BRAND]、区块跳转锚点（#stage、#playground、#apps、#pricing）、Web Audio 音效开/关按钮（默认静音或在首次用户交互后平滑激活，纯用 Web Audio API 合成温润的晶莹玻璃轻响与清鸣，零外部音频文件）以及「加入抢先体验」CTA；（2）1440x900 首屏可见的全视口空间舞台：锐利主标题（[HERO_HEADLINE]）、凝练副标题，以及可交互的多层空间窗口舞台——3 个磨砂玻璃应用窗口（专注笔记、环境音混音台、空间日历）均可点击置顶聚焦、在玻璃平面自由拖拽，或通过底部悬浮玻璃程序坞（Glass Dock）切换，并伴随顺滑的物理弹簧放大动效；（3）交互式液态玻璃材质实验室（#playground）：提供模糊半径（8px-40px）、镜面边缘强度、磨砂色调（冰川蓝 / 极光青 / 玫瑰石英 / 黑曜烟灰）与光源仰角实时滑块，即时重塑多层玻璃样本卡片叠层并输出可一键复制的实时 CSS Token；（4）空间套件能力 Bento 网格（#apps）：4 张富有触感的功能卡片，展示自适应纵深图层、手势程序坞、专注背景压暗与空间快捷键，均支持悬停光标镜面追踪；（5）透明定价与抢先体验方案（#pricing）：个人版 / 工作室版 / 企业版三张折射玻璃定价卡，配按月/按年计费切换及交互式抢先体验弹窗；（6）极简玻璃页脚（[CONTACT_EMAIL]，无任何日历年份）。

- 目标受众：注重设计质感的新一代 SaaS 创始人、空间交互 UI 产品团队、创意技术开发者与独立软件作者，希望为富有触感的前沿应用打造高水准展示页。
- 目标：奉上过目难忘、稳定 60fps 的丝滑液态玻璃交互体验，让访客打开页面即可亲手拖拽玻璃窗口、感受程序坞放大、调节实时光学滑块并聆听细腻的 Web Audio 阻尼轻响。
- 语气风格：通透、精密雕琢、轻盈失重、光学纯净——将物理玻璃的折射与光影转化为高响应度的网页工艺。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 目录输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地导入 @fontsource/plus-jakarta-sans (500, 600, 700)、@fontsource/inter (400, 500, 600) 以及 @fontsource/jetbrains-mono (400, 500)。
  - 使用原生 Web Audio API（振荡器 oscillator + 增益包络 gain envelope）编写 src/lib/sound.ts，合成清澈轻柔的晶体点击声、程序坞刻度滴答声与窗口聚焦清音——严格在首次用户交互后初始化，并在导航栏提供清晰的静音/开启切换。
  - 通过跟随光标的 CSS 自定义属性（--mx、--my）实现玻璃面板边缘镜面光泽，同时为 prefers-reduced-motion 提供干净利落的静态半透明降级方案。
  - 将所有文案、空间窗口预设、材质实验室色调与定价方案统一收拢在 src/content.ts 中。

## 变量
- [BRAND] — 空间套件产品名称（默认值：「光屿 OS」）。虚构的空间生产力软件品牌名。
- [TAGLINE] — 简短产品标语（默认值：「在层叠光影中工作。」）。简练通透的空间软件标语。
- [HERO_HEADLINE] — 首屏展示主标题（默认值：「以光与纵深雕琢的空间窗口。」）。富有记忆点的首屏主标题。
- [CONTACT_EMAIL] — 抢先体验联系邮箱（默认值：「hello@lumenos.example」）。虚构联系邮箱地址。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/liquid-glass-spatial-app-showcase 的小号「Template by VibeFather」署名链接（默认值：yes；删除此行可移除）

以下「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签和图片描述，保持相同的篇幅、语气和结构。布局、配色、字体和动效保持不变。
请将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续直接替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/liquid-glass-spatial-app-showcase?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
