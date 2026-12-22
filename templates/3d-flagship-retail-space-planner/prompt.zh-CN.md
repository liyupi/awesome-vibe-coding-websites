> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 旗舰零售空间规划器

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造一款博物馆级别的 Three.js 3D 奢华旗舰零售与视觉陈列空间规划器，默认预载「[STORE_CONCEPT]」（「[FLOORPLATE]」，计价货币：[CURRENCY]）。以温润画廊洞石（`#F4F1EA`）、水磨石亚麻（`#EAE4D9`）、建筑墨黑（`#171717`）、暖黄铜射灯点缀（`#B48544`）与客流遥测翡翠绿（`#266858`）为框架，将雕塑感 Three.js 建筑零售剖面与同步 2D 平面 CAD 及商业零售经济模型深度融合：(1) **4 套精选旗舰店概念**（米兰极简成衣画廊、眼镜与香氛精品店、浓缩咖啡与器皿概念店、模块化工业科技展厅），内置 18 款吸附网格建筑陈列道具（哑光洞石主展台、拉丝不锈钢挂衣架、棱纹橡木陈列桌、背光玻璃陈列柜、雕塑石材收银巨石台、弧形亚麻长凳、垂帘试衣间亭、雕塑感榕树花钵、橱窗展示台、声学壁挂层架）；(2) **戏剧化画廊轨道射灯与灯光氛围**（「晨间高窗日光」、「画廊晚间射灯」、「新品发布暖琥珀」），配备可开关的体积光感半透明射灯光锥，精准聚焦核心陈列展台；(3) **动态顾客动线流向路径与停留热区叠加层**，以发光弧线勾勒顾客从入口缓冲减压区穿过核心陈列直至收银台的游览轨迹，直观识别冷区死角与黄金停留区；(4) **实时零售经济与陈列遥测引擎**（SKU 陈列面数、动线通道占比 %、入口减压净距、预估日均客流、平均客单价、月坪效营收/m² 以及租售比健康度 %）；(5) **4 套材质配色方案**（罗马洞石与拉丝钢、京都杉木与原浆灰泥、水磨石与烟熏橡木、哑光混凝土与黄铜）、50 步撤销/重做，以及全套离线导出功能（2x 画廊渲染 PNG、带尺寸标注的 2D 零售平面图 `.svg`、JSON 保存/载入以及 `@media print` 商业业主租赁与营建提案 PDF）。

- 目标受众：零售空间建筑师、筹备旗舰店的高端 DTC 品牌、视觉陈列师、快闪店代理机构与商业地产招商团队。
- 核心目标：将令人屏息的米兰/东京画廊级 3D 零售材质美学与可落地的客流动线和坪效商业经济模型融为一体。
- 视觉调性：静谧建筑画廊式奢华：日光石灰岩的澄澈宁静、层次分明的轨道射灯张力、精准锐利的零售数据分析。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入纯拉丁字符集 @fontsource/cormorant-garamond (500, 600)、@fontsource/plus-jakarta-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将 14+ 个模块化 TypeScript 文件清晰拆分于 src/engine/（retailModel.ts；retailEconomics.ts 计算 SKU 容量、通道占比 %、停留区评分、预估月坪效营收/m²、租售比 % 及交钥匙装修 CapEx 物料清单；materialsPbr.ts 程序化生成洞石纹理、水磨石骨料斑点、烟熏橡木与原浆石灰灰泥 CanvasTextures；scene3d.ts Three.js 剖面店面，含转角玻璃幕墙、带柔和半透明射灯光锥的天花轨道灯、雕塑展台/挂衣架/玻璃柜/收银台、动态发光顾客动线样条丝带与多机位预设）、src/presets/（concepts.ts 含 4 套完整零售概念与 18 款道具）、src/store/（retailStore.ts 支持 50 步撤销/重做）、src/components/（TopBar.tsx、FixtureCatalogRail.tsx、Viewport3D.tsx、FloorplanTraffic2D.tsx、EconomicsInspector.tsx、LeaseProposalView.tsx）以及 src/exporters/（exportRetail.ts）。
  - 默认在分屏/3D 展示模式下直接打开沐浴日光的米兰成衣旗舰店，呈现哑光石灰岩展台、悬挂极简成衣的拉丝钢衣架、戏剧化天花射灯光束与优雅流动的顾客动线轨迹。
  - 实现完整离线导出：2x 工作室渲染 PNG、2D 零售平面与动线 SVG、JSON 保存/载入以及 `@media print` 商业租赁与营建提案 PDF。
  - 在 Playwright 下针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 全面验证全部 4 套概念、灯光氛围、客流动线开关、道具放置、经济模型视图与各项导出，确保零控制台报错。

## 变量
- [BRAND] — 零售建筑规划工具名称（默认值：「廊形规划」）。虚构的零售空间设计平台名称
- [STORE_CONCEPT] — 默认门店预设（默认值：「米兰成衣旗舰店」）。初始载入的旗舰零售空间概念
- [FLOORPLATE] — 平面规格徽标（默认值：「118 m² · 转角玻璃幕墙」）。门店面积与临街立面规格
- [CURRENCY] — 经济模型币种（默认值：「USD」）。用于营收与营建成本模型的货币代码
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/3d-flagship-retail-space-planner 的小字「Template by VibeFather」署名链接（默认：保留；删除此行即可移除）

「页面与区块」中的文案按上述默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与图片；布局、色彩、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-flagship-retail-space-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
