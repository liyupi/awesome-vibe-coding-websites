> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 全球风与海洋地球仪

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个令人惊叹的 Three.js 3D 交互式地球风、急流与洋流观测站，为 [BRAND]（[MISSION_LABEL]，[OBSERVATORY_CITY]）打造。场景置于深邃的深海海洋空间中，由生物发光青绿、热珊瑚与太阳金点缀照明，一个纹理丰富的程序化 3D 地球球体带有自定义 Fresnel 大气边缘辉光，被数千个动画曲线流线粒子包裹，模拟行星大气环流与海洋环流。访客可在 4 个科学可视化图层之间切换（Global Jet Streams、Thermohaline Ocean Currents、Sea-Surface Thermal Anomaly、Storm Systems），拖动调节大气高度（1000 hPa Surface → 500 hPa Mid-Troposphere → 250 hPa Jet Stream），点击 8 个固定在真实经纬度坐标上的发光 3D 海洋学/大气遥测站，查看详细的本地读数与 SVG 迷你折线图，切换昼夜分界线太阳照明，并离线导出高 DPI 的行星遥测快照 PNG。

- 受众：气候科技初创公司、科学出版机构、交互式数据记者、教育工作者和地理空间软件团队。
- 目标：交付一个令人叹为观止的实时 3D 行星数据可视化，在第一帧就立即抓住注意力，同时保持流畅、科学上清晰可读且可交互。
- 基调：科学精确、海洋奇观、冷静的仪器权威感、极致干净的排版。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }，以便相对资源可在任意子路径下正常加载。
  - 在 src/main.tsx 中直接导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 配置 WebGLRenderer，使用 antialias: true、preserveDrawingBuffer: true，并在 WebGL 失败时使用清晰的 Canvas2D 方位投影地球（azimuthal globe）回退方案——控制台零错误。
  - 在 src/earthTexture.ts 中生成高分辨率、可辨识的程序化地球等距圆柱投影 CanvasTexture（准确的风格化大陆轮廓、沿海水深环、细微经纬网，以及可选的热带海表温度（SST）异常叠加层），并搭配自定义 GLSL 菲涅尔大气辉光光晕外壳和确定性的 3D 球面向量场流线（2,500+ 条动画发光流带/粒子，自然围绕信风、西风带、墨西哥湾流、黑潮和南极绕极环流弯曲）。
  - 在 src/content.ts 中集中管理品牌变量、4 个气候图层、4 个大气高度气压层（1000 / 850 / 500 / 250 hPa），以及 8 个交互式海洋/大气遥测站，包含坐标、风矢量、SST、气压和 12 点趋势序列。
  - 实现离线 2x 高 DPI 行星遥测快照 PNG 导出，结合实时 3D 地球画布捕获、活动图层图例刻度和所选浮标遥测读数。

## 变量
- [BRAND] — 观测平台名称（默认：“Pelagic Atlas”）。虚构的气候或海洋学平台名称
- [MISSION_LABEL] — 模拟页眉徽标（默认：“Global Circulation Observatory”）。显示在顶部栏中的简短科学描述
- [OBSERVATORY_CITY] — 研究中心城市（默认：“Reykjavik”）。导出遥测快照上显示的观测站署名
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/3d-global-wind-ocean-globe 的小型“Template by VibeFather”链接（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-global-wind-ocean-globe?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
