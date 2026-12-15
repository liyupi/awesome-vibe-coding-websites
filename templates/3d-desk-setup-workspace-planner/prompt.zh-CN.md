> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 桌面布置工作区规划器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个为 [BRAND]（'[TAGLINE]'，默认配置 '[SETUP_NAME]'，以 [CURRENCY] 计价）打造的、具有触感工业设计风格的 3D 站立式办公桌与人体工学工作区配置器。渲染在一个温暖的建筑工作室房间中（阳极氧化炭黑、暖胡桃木、拉丝铝、钨丝琥珀光晕），访客可环绕查看细节丰富的程序化 Three.js 工作站，让双电机钢架在坐姿（73 cm）与站姿（112 cm）之间平滑动画切换，并可选配默认静音的 Web Audio 伺服嗡鸣/棘轮咔哒声，输入身高（150–205 cm）以实时验证人体工学角度（肘部 90°、眼睛与显示器上边框对齐、观看距离、膝部净空），更换桌面木材/油毡饰面与宽度/深度尺寸，配置显示器布局（Single 38" Ultrawide、Dual 27" Landscape、32" + Vertical 27" Code Stack），切换模块化配件（Walnut Desk Riser、Nearfield Studio Monitors、Custom 75% Mechanical Keyboard + Felt Mat、Monitor Lightbar、Wall Pegboard、Under-Desk Cable Tray、Ergonomic Mesh Chair），切换 Daylight / Golden Dusk / Late-Night Studio 照明 + 偏置 LED 色温，查看实时 BOM 总计，并导出工作室 3D PNG 或可打印的硬件规格表。

- 受众：软件工程师、UI/UX 设计师、音频/视频创作者、人体工学办公家具品牌以及远程团队。
- 目标：将令人惊叹的 3D 工业硬件真实感与真正实用的人体工学姿势计算及逐项 BOM 规划相结合，让用户立刻想要配置并保存他们的梦想办公桌。
- 基调：触感斯堪的纳维亚工业设计、工程化的人体工学权威感、安静温暖的工作室氛围。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 构建一个程序化 Three.js 工作站引擎（src/engine/deskScene.ts），包含真实的倒角桌面几何体、程序化 canvas 木纹/油毡 PBR 纹理（American Walnut、Smoked Oak、Matte Charcoal Linoleum、Birch Ply）、可平滑动画垂直高度的伸缩双电机钢制桌腿、逼真的显示器边框 + 清晰的代码绘制 Canvas 纹理（在屏幕上显示干净的 IDE 代码和设计画布 UI）、铰接式显示器支架、胡桃木置物架、带编织锥盆的书架近场音箱、带雕塑键帽的 75% 机械键盘 + 羊毛毡桌垫、头顶非对称灯条、墙面挂板、桌下理线脊、建筑背景墙 + 地板，以及柔和阴影。
  - 实现实时人体工学姿势计算（src/engine/ergonomics.ts），计算理想坐姿桌面高度、理想站姿桌面高度、显示器上边缘视线对齐、最佳观看距离（cm）、肘部弯曲评分，以及交互式人体工学侧剖面立面 SVG 叠加层或相机预设。
  - 包含细微的可选 Web Audio API 触感点击声和轻柔的电动桌伺服嗡鸣声（默认严格静音，直到用户在页眉中启用 Sound 开关）。
  - 提供 4 个一键精选配置（Staff Engineer Dual-Stack、Creative Director Walnut、Minimalist 38" Ultrawide、Audio Producer Studio）、完整的 localStorage 持久化、离线 3D Studio PNG 导出、JSON 配置导出，以及干净的 @media print Build & Ergonomic Spec PDF。
  - 在 src/content.ts 中集中管理 [BRAND]、[SETUP_NAME]、[TAGLINE]、[CURRENCY]、饰面、装备规格和预设。遵循 prefers-reduced-motion，并确保在 1440x900 和 390x844 下零控制台错误或水平溢出。

## 变量
- [BRAND] — 工作区配置器品牌（默认："KronoDesk"）。虚构的人体工学硬件工作室名称
- [SETUP_NAME] — 默认桌面配置标题（默认："Staff Engineer Walnut Setup"）。初始激活的配置预设名称
- [TAGLINE] — 简短工作室标语（默认："Precision workstations tuned to your posture."）。简洁的工业设计主张
- [CURRENCY] — BOM 货币代码（默认："USD"）。用于实时桌面 BOM 定价的货币代码
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-desk-setup-workspace-planner（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-desk-setup-workspace-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
