> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 爆炸视图产品展示

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [BRAND] 的 [PRODUCT]（[MODEL_ID]）构建一个面向 [AUDIENCE] 的单页交互式产品展示站。默认产品为一台完全采用 Three.js 基础几何体与自定义 `BufferGeometry` 建模的原创单级斜齿轮减速箱。大尺寸完整装配视图自然过渡至五阶段滚动驱动爆炸拆解；访客可以自由环绕观察、点选带标注的零部件、开启外壳透视、应用剖切面，并播放一段 6 秒的装配序列。当变量值变更时，保留整体布局、交互模型和视觉体系，但需重新设计程序化装配体、零部件数据、工程图注、技术规格与应用领域，使其契合新的 [PRODUCT]。

- 受众：[AUDIENCE]，以及需要在评估规格前理解机械结构的技术营销人员、产品设计师、教育工作者与采购方。默认文案面向机械设计工程师，不要求访客具备 CAD 软件环境。
- 目标：让访客直观理解产品构造、检视每个核心组件、对比运行技术规格，并重放装配顺序。主操作 [PRIMARY_CTA] 直接引导至交互装配舞台；后续操作可将整洁的规格摘要复制到剪贴板，不向外部发送任何数据。
- 语调：精准、冷静、富有工程感且清晰易读。采用简短陈述句和扎实的示例工程数据。整站应呈现出精心策展的技术展陈质感，而非科幻驾驶舱、游戏界面或千篇一律的 SaaS 落地页。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：原生 CSS（Vanilla CSS）
- 依赖库：three (MIT)、lucide-react (ISC)、@fontsource/barlow-condensed (OFL)、@fontsource/inter (OFL)、@fontsource/ibm-plex-mono (OFL)
- 构建：`npm run build` → 在 `dist/` 目录输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 Vite 搭配 React 和 TypeScript。在 `vite.config.ts` 中设置 `base: './'` 和 `build.sourcemap: false`；生产构建命令必须仅向 `dist/` 输出静态文件。不得替换为其他框架、渲染器、样式方案或状态库。
  - 在本地安装并导入 `three`、`lucide-react` 以及上述三个 Fontsource 字体包。从 `three/examples/jsm` 导入 `OrbitControls` 和 `RoomEnvironment`；使用 `PMREMGenerator` 结合 `RoomEnvironment` 生成金属反射环境，而不是下载外部 HDRI。
  - 创建 `src/content.ts` 作为解析后的变量值、导航标签、标题、装配步骤、部件名称、爆炸偏移量、部件规格、工程说明、应用场景及页脚文案的唯一数据源。在其中定义 [BRAND]、[PRODUCT]、[AUDIENCE]、[PRIMARY_CTA] 和 [MODEL_ID] 的默认值；当这些变量值更改时，同步改写所有产品专属文案，且严禁在渲染后的页面中残留方括号变量占位符。
  - 按几何体、材质、相机、标注、剖切、选中与回放拆分独立的场景模块。使用原创的立方体、圆柱、圆环、轴件、轴承、油封以及自定义斜齿 `BufferGeometry` 构建默认减速箱；采用风格化渐开线齿形，小齿轮 18 齿、大齿轮 63 齿。不得加载外部模型或复用商业减速箱设计。
  - 使用 `MeshStandardMaterial` 表现机加工钢材与铝合金质感，配合中性程序化环境贴图、一盏宽范围主方向光、一盏偏冷轮廓光以及代码生成的柔和接触阴影平面。开启 `renderer.localClippingEnabled`、抗锯齿与透明通道；像素比在桌面端上限设为 `1.75`，移动端设为 `1.4`。当场景离开视口时暂停 `requestAnimationFrame` 循环。
  - 在 React 中维护一套共享装配状态：`scrollProgress`、`selectedPart`、`housingTransparent`、`sectionCut`、`playbackProgress`、`playbackStatus` 和 `controlMode`。所有网格位置和标注均从同一份关键帧数据派生，确保滚动、选中与回放状态绝不冲突。使用直接插值计算，不引入物理引擎或额外动画库。
  - 构建可复用的 `GearboxScene` 组件，供首屏和吸顶装配舞台共用。共享几何体与材质定义，仅渲染当前可见的实例，并提供静态内联 SVG 工程图作为无 WebGL 回退方案，确保部件清单与规格表依然完整可用。
  - Lucide 图标仅限使用 `Rotate3D`、`Layers3`、`Slice`、`Play`、`Pause`、`RotateCcw`、`X`、`ChevronRight`、`Copy`、`Check`、`Menu` 和 `ArrowDown`。为每个图标按钮提供无障碍文本标签，并保证至少 44px 的触控目标尺寸。
  - 将响应式规则和关键帧动画集中编写在 `src/styles.css` 中。确保在 1440×900 与 390×844 下无横向溢出或控制台报错，提供键盘焦点样式与规格表专用打印样式表，并在 `prefers-reduced-motion` 下移除待机摆动与自动回放，同时保留即时状态切换和手动控制功能。

## 变量
- [BRAND] — 品牌名称（默认：「科文工业」）。虚构的制造商或产品工作室名称，用于页眉、首屏、规格摘要和页脚。
- [PRODUCT] — 产品名称（默认：「斜齿轮减速箱」）。可用代码建模并拆分为 6–10 个有意义组件的机械装配体。
- [AUDIENCE] — 目标受众（默认：「机械设计工程师」）。简洁的受众描述短语，自然衔接在首屏介绍文案中。
- [PRIMARY_CTA] — 主操作按钮（默认：「探索装配结构」）。简短按钮文案，点击滚动至装配展示区，且适用于当前选定产品。
- [MODEL_ID] — 型号标识（默认：「HX-42」）。简短的虚构字母数字型号，用于技术标注与复制的规格摘要。
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/3d-exploded-view-product-showcase（默认：开启；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语调和结构改写每一处标题、段落、标签和图片描述。布局、色彩、字体与动效保持不变。
将所有文案、图片路径和链接统一存放在一个内容文件中（例如 `src/content.ts`），并按区块组织键值，方便后续替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-exploded-view-product-showcase?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
