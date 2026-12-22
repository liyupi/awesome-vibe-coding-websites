> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 地形路线规划器

请严格按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
为 [BRAND] 打造一套精密瑞士制图风格的 Three.js 3D 地形与路线规划工作台，预加载横跨 [REGION_TITLE]、起始海拔为 [BASE_ELEVATION_M] 的「[ROUTE_NAME]」。整体采用明媚探险纸色，搭配高山松墨、测绘朱红与冰川蓝点缀；用户可自由环绕观察带动态等高线、可选坡度热力图与实时定向日照阴影（拂晓 → 高山正午 → 黄金时刻 → 夜间等高线）的程序化 3D 置换高程山体。用户可在 4 座程序化山脉地块间切换，点击 3D 地形即可在网格表面精准贴合添加或撤销航点，拖动底部 SVG 海拔剖面图即可让 3D 实时信标沿步道平滑滑行，同步查看里程、累计爬升、累计下降、最大坡度与预估耗时遥测数据，并离线导出高 DPI 3D 路线海报 PNG 或标准 GPX 文件。

- 目标受众：越野跑者、高山徒步者、骑行爱好者、户外装备品牌、地图初创公司与制图发烧友。
- 核心目标：提供一款开箱即用、极具表现力的 3D 地形测绘仪表，兼具纯正制图工艺与真实的离线线路海报 + GPX 实用价值。
- 整体调性：瑞士高山制图美学——锐利、权威、通透、富有触感且工程感十足。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保相对资源路径始终稳定加载。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 及 @fontsource/jetbrains-mono (400, 500)。
  - 配置 WebGLRenderer 开启 antialias: true、preserveDrawingBuffer: true、PCFSoftShadowMap，并在 WebGL 不可用时提供清晰的 Canvas2D 地形降级视图——确保零控制台报错。
  - 在 src/terrain.ts 中为 4 个截然不同的区域（高山双峰、火山口山脊、海岸峡湾垭口、高原红岩台地）生成确定性多倍频分形高程场，将锐利的程序化等高线 + 分层设色/坡度热力 CanvasTexture 贴合至高密度 PlaneGeometry 网格，并置于整洁的剖面地质底座之上。
  - 在 src/content.ts 中集中管理品牌变量、区域元数据、精选默认多航点路线、配速预设（越野跑、轻装快徒、高山重装）与日照预设。
  - 实现完整的离线高 DPI 3D 地形路线海报 PNG 导出（融合 3D 地形快照 + 海拔剖面图 + 路线指标抬头）与标准可下载 .gpx XML 导出。

## 变量
- [BRAND] — 地图应用品牌名（默认：「叠石图志」）。虚构户外制图品牌名称
- [ROUTE_NAME] — 默认精选徒步路线（默认：「瓦洛拉高山纵贯线」）。预加载多航点路线标题
- [REGION_TITLE] — 主地形山体名称（默认：「瓦洛拉山群」）。主推山脉区域标签
- [BASE_ELEVATION_M] — 山谷基准海拔标签（默认：「1,180m」）。起点登山口海拔徽标
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/3d-topographic-route-planner 的小号「Template by VibeFather」链接（默认：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、调性和结构改写每一处标题、段落、标签与画面文案。布局、色彩、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-topographic-route-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
