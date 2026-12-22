> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# SVG 矢量图标编辑器工作台

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
为 [BRAND] 打造的暗石墨色高精度浏览器端 SVG 矢量与几何图标编辑器（默认文档「[DOC_NAME]」、「[GRID_SIZE]」）。以瑞士制图仪器的沉静清晰感雕琢界面（深碳灰底色、利落细线分割、电光青矢量选框句柄与珊瑚红贝塞尔切线控制柄），赋予用户在浏览器中直接进行真实矢量创作的能力：支持 25%–1600% 缩放与平移的画板，配备像素网格、图标关键参考线（圆/方/竖/横安全区 keylines）与像素标尺；选择/移动/缩放/旋转包围盒；节点/钢笔工具支持拖拽贝塞尔路径锚点与三次曲线控制柄；参数化图形绘制（矩形、椭圆、多边形、星形、直线、自由路径）；对齐分布与布尔视觉预览；完整图层树（重排、重命名、锁定、显隐、复制、删除）；丰富的属性检视器（X/Y/W/H/旋转、纯色与线性渐变填充、描边宽度/端点/连接/虚线、圆角半径、不透明度）；50 步撤销/重做与键盘快捷键（V、P、R、O、L、G、⌘Z）；6 套精选可编辑矢量起步文档；实时多尺寸光学预览矩阵（16px/24px/48px/128px 浅深双底色块）；以及真正的离线导出（精简优化 `.svg` 下载与实时代码检视器、一键复制 React `.tsx` 图标组件、1x/2x/4x `.png` 画布光栅化导出与 JSON 工程持久化）。

- 目标受众：图标设计师、品牌设计师、前端工程师、设计系统维护者与独立 SaaS 创始人。
- 核心目标：交付一款真正顺手、富有触感的精密矢量工作台，让每一次点击、句柄拖拽、图层切换与导出都能离线稳定运行。
- 整体调性：刀锋般利落的几何仪器感、暗房精密制图氛围、清晰的等宽几何数值美学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 目录生成静态文件。无后端、无服务端代码、无外部 API。
- 初始化：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 构建纯 TypeScript 矢量场景图与命令历史引擎（src/engine/vectorModel.ts），支持矩形、椭圆、多边形、星形、直线与三次贝塞尔路径节点、完整 SVG 序列化/压缩、React TSX 组件生成器、像素网格吸附算法、对齐/分布运算，以及结合 localStorage 持久化的 50 步不可变撤销/重做栈。
  - 在 src/content.ts 中预置 6 套锐利的多图层可编辑矢量文档：（1）棱镜光圈徽标（首次加载默认展示，色彩明快的多层几何徽章）；（2）等轴测立方体徽标；（3）植物指南针徽章；（4）精密相机快门图标；（5）模块化波浪字母标；（6）24px 导航字形图标。
  - 渲染交互式 SVG 画板，带像素标尺、缩放/平移（滚轮 + 空格拖拽 + 工具栏缩放）、可切换的图标关键参考线叠加层（圆/方/矩形安全区）、带 8 个缩放点与旋转手柄的锐利青色变换包围盒，以及切换节点模式或双击路径后的实时贝塞尔锚点/切线柄编辑。
  - 实现真正的离线导出：实时清爽 SVG 代码抽屉（支持复制/下载 `.svg`）、一键复制 React `.tsx` 组件，以及离屏 Canvas 光栅化导出高清 1x/2x/4x 透明 `.png` 文件。
  - 严格遵循 prefers-reduced-motion，确保在 1440x900 与 390x844 分辨率下控制台零报错且无横向溢出。

## 变量
- [BRAND] — 矢量编辑器品牌名（默认：「矢绘工坊」）。虚构的矢量工作室名称
- [DOC_NAME] — 默认作品标题（默认：「棱镜光圈徽标」）。初始预加载的几何图形作品名称
- [GRID_SIZE] — 默认画板网格标签（默认：「64×64 矢量网格」）。画板坐标系说明文字
- [ACCENT_NAME] — 矢量句柄强调色名称（默认：「电光青」）。选框高亮色描述标签
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/svg-vector-icon-editor-studio 的小号「Template by VibeFather」链接（默认：是；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构重写每一处标题、段落、标签和图片描述。布局、色彩、字体与动效保持原规范。
将所有文案、图片路径和链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/svg-vector-icon-editor-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
