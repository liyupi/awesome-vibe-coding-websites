> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 黄铜机械行星仪实验室

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一台博物馆级互动黄铜机械行星仪，基于 HiDPI HTML5 Canvas 构建（[BRAND]，默认视图 '[DEFAULT_MODE]'，特色共振对 '[DEFAULT_PAIR]'）。渲染互相咬合的机加工黄铜齿轮、镌刻天体度数表圈、开普勒行星轨道（水星至土星 + 月球）、实时几何本轮玫瑰弦线描迹器、合相视线，以及可选的 Web Audio 擒纵滴答声。

- 受众：天文爱好者、钟表爱好者、教育工作者、创意编程者，以及钟爱触感科学仪器的设计鉴赏家。
- 目标：呈现一台令人惊叹、即刻可交互的钟表式黄铜太阳系仪，切换本轮玫瑰（Epicycle Rose）即可在数秒内绘出萦绕人心的美丽行星几何图形。
- 基调：18 世纪皇家天文台的精密黄铜质感，融合现代暗房仪器的清晰度——哑光黑曜石表盘、拉丝镀金黄铜轮齿、镌刻度数环，以及清晰等宽的天体坐标。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个清晰的 HiDPI（`devicePixelRatio`）60fps HTML5 Canvas 钟表渲染器（`src/lib/orreryCanvas.ts`），绘制外圈雕刻 360° 黄铜表圈环、啮合旋转的带齿中央黄铜驱动齿轮、微妙的开普勒椭圆引导轨道、悬臂式黄铜行星臂、带阴影的珐琅行星球体（含土星的黄铜环和环绕地球的月球）、发光的轨道尾迹，以及一个实时 **共振和弦 / 本轮玫瑰层（Resonance Chord / Epicycle Rose Layer）**，连接任意选定的行星对（默认地球–金星 8:13 五角星玫瑰，外加地球–火星、木星–土星！），并带有发光的薄纱金色和弦。
  - 通过 Web Audio API 合成微妙、真实的机械钟表擒纵滴答声（在用户切换时干净地解锁），并允许即时导出 PNG 表盘。

## 变量
- [BRAND] — 行星仪仪器名称（默认：“Astrolabe”）。虚构的钟表天文台仪器品牌
- [DEFAULT_MODE] — 默认轨道可视化模式（默认：“Heliocentric Orrery”）。初始机械显示视图
- [DEFAULT_PAIR] — 精选共振玫瑰配对（默认：“Earth — Venus Pentagram Rose”）。默认几何弦配对
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/brass-mechanical-planetary-orrery-lab（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/brass-mechanical-planetary-orrery-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
