> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 全球风与海洋地球仪

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
为 [BRAND]（[MISSION_LABEL]，[OBSERVATORY_CITY]）打造的震撼 Three.js 3D 交互式全球风场、高空急流与大洋环流观测台。置身深邃幽暗的海渊太空背景中，以生物荧光青、热力珊瑚红与太阳金点亮全局：一颗质感细腻、环绕定制 Fresnel 大气边缘辉光的程序化 3D 地球仪，被数千条灵动弯曲的动态流线粒子所包裹，真实模拟行星级大气环流与大洋环流圈。访客可在 4 大科学可视化图层间自由切换（全球高空急流、温盐大洋环流、海表温度热异常、风暴路径系统），平滑滑动气压高度层（1000 hPa 近地面 → 500 hPa 对流层中层 → 250 hPa 高空急流），点击锚定在真实经纬度上的 8 座发光 3D 海洋/大气遥测观测站查看详细局部读数与 SVG 趋势微折线，切换晨昏线太阳光照，并离线导出高 DPI 行星遥测快照 PNG。

- 目标受众：气候科技初创公司、科学出版机构、交互式数据新闻媒体、教育工作者与地理空间软件团队。
- 核心目标：呈现一座首帧即摄人心魄的实时 3D 行星数据可视化观测台，同时兼顾流畅帧率、科学可读性与深度交互。
- 整体调性：科学精准、海洋奇观、沉稳精密仪器权威感、刀锋般利落的排版。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 目录生成静态文件。无后端、无服务端代码、无外部 API。
- 初始化：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保相对路径资源在任意子路径下稳定加载。
  - 在 src/main.tsx 中直接引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 配置 WebGLRenderer 启用 antialias: true 与 preserveDrawingBuffer: true，并在 WebGL 不可用时提供清晰的 Canvas2D 方位投影地球降级渲染——确保控制台零报错。
  - 在 src/earthTexture.ts 中生成高分辨率、一眼可辨的程序化地球等距柱状投影 CanvasTexture（精准风格化大陆轮廓、近海等深线环、细腻经纬网格以及可选海表温度热异常叠加层），搭配自定义 GLSL Fresnel 大气辉光外壳与确定性 3D 球面矢量场流线引擎（2,500+ 条发光动态流线粒子自然盘绕信风带、西风带、墨西哥湾暖流、黑潮与南极绕极环流）。
  - 在 src/content.ts 中集中管理品牌变量、4 大气候图层、4 档气压高度层（1000 / 850 / 500 / 250 hPa）以及 8 座含经纬度、风矢量、海表温度 SST、气压与 12 时段趋势序列的交互式海洋/大气遥测站。
  - 实现离线 2x 高 DPI 行星遥测快照 PNG 导出，将实时 3D 地球画布画面、当前图层色标图例与选中浮标遥测读数合成输出。

## 变量
- [BRAND] — 观测台平台名称（默认：「沧溟图谱」）。虚构的气候或海洋学数据平台名称
- [MISSION_LABEL] — 模拟顶栏徽标（默认：「全球环流观测台」）。顶栏展示的简短科学副标
- [OBSERVATORY_CITY] — 研究中心城市（默认：「雷克雅未克」）。印制在导出遥测快照上的观测台署名城市
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/3d-global-wind-ocean-globe 的小号「Template by VibeFather」链接（默认：是；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构重写每一处标题、段落、标签和图片描述。布局、色彩、字体与动效保持原规范。
将所有文案、图片路径和链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-global-wind-ocean-globe?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
