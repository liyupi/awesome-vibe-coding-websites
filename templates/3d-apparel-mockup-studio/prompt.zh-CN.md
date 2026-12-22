> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 服装样机工作室

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
为 [BRAND] 打造的交互式 Three.js 3D 服装与周边样机工作室，展示 [COLLECTION_NAME]（[CITY]）并支持胸口实时定制印花文案「[GRAPHIC_HEADLINE]」。视觉采用利落的建筑日光混凝土画布搭配醒目的国际钴蓝与酸性黄绿精密控件，用户可自由环绕检视四款程序化雕塑 3D 服装单品（重磅连帽卫衣、廓形短袖 T 恤、立体棒球帽、帆布托特包），配有程序化棉抓绒/平纹针织凹凸织纹、实时成衣色卡切换、胸口与后背实时图案编辑器（支持自定义文字、字体风格、内置矢量徽章，或上传本地 PNG/SVG 映射至 CanvasTexture）、印花工艺切换（丝网印花 / 发泡厚版 / 缎面刺绣光泽）、多机位视角预设、批量单价报价计算器，以及真正的离线高 DPI PNG 样机导出（支持影棚背景或透明 Alpha 通道）。

- 目标受众：潮流服饰主理人、DTC 服装品牌、独立设计师、活动主办方以及需要预览新品发售并生成商品视觉图的创意机构。
- 核心目标：交付一款富有触感且具备商业实用价值的 3D 服装周边工作室，首帧即展现旗舰级设计工具质感，并可离线生成可直接用于生产和上架的高清 PNG 样机。
- 整体调性：潮流编辑感工作室、利落的瑞士工业级精准、富有材质触感、零多余噱头。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/syne (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 目录生成静态文件。无后端、无服务端代码、无外部 API。
- 初始化：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保相对路径资源在任意部署环境下稳定解析。
  - 在 src/main.tsx 中直接引入 @fontsource/syne (600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 配置 WebGLRenderer 启用 antialias: true、alpha: true、preserveDrawingBuffer: true、PCFSoftShadowMap、ACESFilmicToneMapping，并在 WebGL 不可用时提供清晰的 Canvas2D 降级渲染——确保控制台零报错。
  - 生成程序化面料织纹凹凸/粗糙度 CanvasTexture（480gsm 法式毛圈抓绒、260gsm 重磅平纹棉、斜纹帽棉、重磅帆布），并将自定义图案/排版/上传 Logo 实时合成至高分辨率成衣 UV CanvasTexture，保证导出保持 100% 同源无污染。
  - 将品牌变量、成衣色卡配色、内置矢量印花图章、印花工艺阶梯定价与灯光预设统一集中管理在 src/content.ts 中。
  - 包含清爽的 @media print 生产工艺单打印样式表，以及同时支持影棚弧面背景与透明背景模式的离线 2x PNG 样机下载。

## 变量
- [BRAND] — 服装胚衣工作室名称（默认：「织构工坊」）。虚构的服装胚衣或周边样机平台名称
- [COLLECTION_NAME] — 当前发售系列名称（默认：「重磅限定系列 01」）。顶栏胶囊显示的活跃胶囊系列标签
- [GRAPHIC_HEADLINE] — 默认胸口印花主文字（默认：「工坊 04」）。实时渲染在 3D 服装胸口的简短醒目文字
- [CITY] — 工坊所在城市署名（默认：「波特兰」）。呈现在领标与工艺单上的城市署名
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/3d-apparel-mockup-studio 的小号「Template by VibeFather」链接（默认：是；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构重写每一处标题、段落、标签和图片描述。布局、色彩、字体与动效保持原规范。
将所有文案、图片路径和链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-apparel-mockup-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
