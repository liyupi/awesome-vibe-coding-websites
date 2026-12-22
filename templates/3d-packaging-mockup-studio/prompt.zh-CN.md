> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 包装样机工作室

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的商业级参数化 3D 包装建模与印刷刀版工作室——面向 D2C 消费品牌与印刷工坊的虚构包装设计工作站。在 1440x900 首屏即直入精致的迪特·拉姆斯 × 瑞士 CAD 工作站界面：顶部为利落的 56px 工具栏（几何折叠盒 SVG 徽标 + [BRAND] 字标、3D 工作室 / 2D 刀版 / 分屏视图模式切换器、即时「导出工作室 PNG」与「导出印刷刀版 SVG」按钮，以及显示已保存 SKU 数量的生产规格单抽屉按钮）；中央为占据 65%+ 画布面积的宽阔 WebGL Three.js 3D 工作室舞台，底部悬浮控制坞（平滑的 0%–100% 铰链折叠/展开关节滑块、4 个机位预设胶囊「主视角 3/4 / 正视图 / 俯视平拍 / 局部特写」、4 套灯光棚切换「雪花石柔光箱 / 建筑日光 / 黑曜石轮廓光 / CAD 线框」、自动转台开关及实时毫米尺寸徽章）；右侧为结构清晰的参数化属性检查栏（1. 盒型结构选择：插口零售彩盒 / 磁吸精装礼盒 / 瓦楞电商飞机盒 / 磨砂滴管瓶与外盒 + 实时宽/深/高毫米滑块；2. 程序化 PBR 纸材与烫印选择：触感炭黑、棉浆象牙白、原色牛皮纸、矿物鼠尾草绿、钴蓝卡纸 + 拉丝黄铜、玫瑰红铜、镜面铬银或无墨盲压金属烫印遮罩；3. 实时品牌画面绘制器：可编辑品牌主标 [SAMPLE_BRAND]、产品副标 [SAMPLE_PRODUCT]、净含量、4 套瑞士/编辑部排版布局、强调色，以及本地 FileReader Logo 上传并实时重绘 1024x1024 3D 盒面贴图；4. 面向 250 / 1,000 / 5,000 / 10,000 件印量的实时阶梯印刷报价估算器，支持将规格保存至由 localStorage 持久化的生产规格单）。切换至 2D 刀版或分屏视图时，呈现与 3D 模型数学同步的实时参数化 SVG 蓝图，包含青色实线模切线、朱红虚线压痕线、3mm 出血框、粘口斜线填充、毫米尺寸标注及展开平面面积 cm2——与下载得到的矢量 .svg 文件完全一致。主工作站下方衔接紧凑实用的三列「印刷工程与生产公差」参考带及极简页脚（零年份/日期、零空洞营销废话）。

- 受众：包装设计师、D2C 护肤/咖啡/硬件品牌创始人、创意机构、印刷厂，以及正在打造交互式 3D 产品工具的 SaaS 开发者。
- 目标：交付一款开箱即用、纯客户端运行的 3D 包装样机与技术刀版工作室，凭借程序化 Three.js 运动学、PBR 烫印真实感与切实可用的 PNG/SVG 导出能力，呈现旗舰级付费设计工具的水准。
- 语调：精准、富于触感、建筑感、实用主义奢华——瑞士工业制图邂逅高工艺包装工作室。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/dm-sans (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 使用来自 three/examples/jsm/ 的 Three.js OrbitControls 与 RoomEnvironment（随包干净打包，零外部 HDRI 或 GLTF 网络拉取）。
  - 在 WebGLRenderer 上启用 preserveDrawingBuffer: true，确保「导出工作室 PNG」能够稳定输出高清锐利渲染图（并支持可选透明背景导出模式）。
  - 模块化组织代码：src/content.ts（品牌默认值、预设、材质定义、阶梯定价）、src/three/materials.ts（程序化 CanvasTexture 纸板微纤维凹凸/粗糙度贴图 + 金属烫印 + 实时品牌标签绘制）、src/three/structures.ts（4 种带真实铰链 THREE.Group 折叠运动学的参数化 Three.js 包装结构及 LatheGeometry 滴管瓶）、src/dieline/generateDielineSvg.ts（供预览与 .svg 文件导出共用的参数化毫米级 2D SVG 刀线/压痕/出血蓝图生成器），以及 src/components/（StudioViewport、DielinePreview、InspectorRail、SpecSheetDrawer）。

## 变量
- [BRAND] — 工作室应用名称（默认值：「折形工坊」）。虚构的 3D 包装建模与刀版软件名称
- [SAMPLE_BRAND] — 默认样机包装品牌（默认值：「至日实验室」）。实时印制在 3D 包装盒上的虚构消费品牌
- [SAMPLE_PRODUCT] — 默认样机产品线（默认值：「植萃修护屏障精华」）。实时绘制于 3D 盒面与瓶身标签的虚构产品副标
- [SAMPLE_VOLUME] — 默认净含量 / 规格行（默认值：「50 ML · 1.7 FL OZ」）。印于 3D 包装上的公制与英制容量或版本说明
- [STUDIO_EMAIL] — 生产工程台联系邮箱（默认值：「dieline@foldform.example」）。虚构的包装工作室工程联系邮箱
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/3d-packaging-mockup-studio 的小号「Template by VibeFather」链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语调和结构重写每一处标题、段落、标签与图像说明。布局、配色、排版与动效保持原样。
请将所有文案、图像路径和链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-packaging-mockup-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
