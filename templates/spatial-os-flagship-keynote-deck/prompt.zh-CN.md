> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 空间系统旗舰发布会演示文稿

请严格按照以下规范构建本网站。请将 [VARIABLES] 替换为你自己的内容，其余全部保持不变。

## 简介
为「[COMPANY_NAME]」打造一套博物馆级的 **12 页 3D 硬件旗舰发布会演示文稿**，正式发布全新旗舰硬件「[PRODUCT_NAME]」（口号：「[KEYNOTE_TAGLINE]」，起售价「[PRICE_POINT]」）。摒弃任何头显或护目镜造型，核心主视觉硬件必须是一台 **100% 原创的建筑级桌面全息棱镜投影仪**——一座精雕多面晶石八面体稳坐于 CNC 精密铣削的阳极氧化钛金属圆形底座之上，配以同心黄铜与光学玻璃光圈环，在桌面上方投射出熠熠生辉的悬浮几何 UI 光环（基于 Three.js 使用 `OctahedronGeometry`、`TorusGeometry`、`CylinderGeometry`、物理透射/清漆材质及戏剧化影棚轮廓光纯程序化构建）。每一页切换都会平滑编排实时 3D 相机视角、爆炸视图光环分离度与环境光色彩，完整串联 **12 页叙事幻灯片**：(01) 旗舰揭幕主视觉；(02) 平面屏幕的交互瓶颈；(03) 一体化石英光学系统（交互式棱镜爆炸视图）；(04) 光子核心架构（动态晶圆吞吐量图表）；(05) 零摩擦手势感应场；(06) 声学波束成形底座；(07) 空间画布工作区预览；(08) 散热与静音表现（实时分贝 dB 对比）；(09) 工作室与建筑设计应用场景；(10) 开发者 SDK 与开放协议；(11) 规格配置与「[PRICE_POINT]」定价方案；(12) 发售计划与实时交互式 3D 沙盒检视模式。功能完整涵盖键盘方向键 / 空格键翻页、幻灯片胶片缩略图总览抽屉（快捷键 `G`）、演讲者备注与计时器开关（快捷键 `N`）、全屏演示模式、Web Audio 细腻翻页音效、整洁的 16:9 `@media print` 打印排版视图，以及**严格的响应式居中规则，确保在 1440x900 桌面端与 390x844 移动端视口下，3D 雕塑与文字排版均精准居中，零溢出、零右偏**。

- 目标受众：筹备旗舰级硬件发布会的硬件创始人、产品营销负责人与设计总监。
- 核心目标：交付一套影院级交互式 3D 发布会演示系统，在桌面与移动端任意浏览器中流畅运行。
- 视觉调性：建筑级光子旗舰发布会美学：曜石深空底色、精密拉丝钛金属、流光折射青金色谱。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 输出纯静态文件至 `dist/`。无后端、无服务端代码、无任何外部 API 请求。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入全部自托管 `@fontsource` 字体包；严禁任何外部字体或 CDN 请求。
  - 搭建 18+ 个模块化文件，清晰组织目录：`src/scene/`（`PrismCanvas.tsx` 负责 Three.js WebGL 渲染器、优雅的 ResizeObserver 监听以及针对纵横比 aspect < 1 移动端视口的居中相机取景；`prismGeometry.ts` 构建八面体晶石、精密铣削钛金属底座与悬浮全息光环；`slideCameraPresets.ts` 定义全部 12 页的相机视角、爆炸拆解与灯光编排状态）、`src/slides/`（`SlideContent.tsx` 与 `slidesData.ts` 中的 12 页结构化幻灯片内容及演讲者备注），以及 `src/components/`（`DeckControls.tsx`、`FilmstripDrawer.tsx`、`PresenterNotesPanel.tsx`、`PrintDeckView.tsx`）。
  - 关键响应式规则：当视口宽度 < 768px 时，将 3D `PrismCanvas` 干净居中堆叠在顶部（宽度 100%，高度 38vh，动态调整相机 fov 确保棱镜 100% 水平居中），并在下方以 20px 左右安全内边距呈现清晰的幻灯片文字排版——严禁出现横向裁切或向右偏移。
  - 任何可复制的代码片段展示界面中，一律使用规范的 npm/ESM 导入语法（如 `import ... from 'react'`），严禁在源码任何位置出现外部 CDN URL（禁止出现 jsdelivr、unpkg、cdnjs 或 fonts.googleapis 字符串）。
  - 零控制台报错、零公历年份、零注册商标品牌名、零 `<a href='./'>` 链接。确保在 1440x900 桌面端与 390x844 移动端视口下均保持严谨的响应式对齐。

## 变量
- [PRODUCT_NAME] — 旗舰硬件名称（默认：「曦光棱镜」）。虚构的桌面全息棱镜投影仪名称
- [COMPANY_NAME] — 制造商牌名（默认：「维矩光学」）。虚构的光子硬件公司名称
- [KEYNOTE_TAGLINE] — 主视觉发布会标语（默认：「一方静谧棱镜，化空气为画布」）。简短富诗意的发布口号
- [PRICE_POINT] — 起售价（默认：「¥11,999」）。第 11 页幻灯片展示的起售价格
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/spatial-os-flagship-keynote-deck（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。若你替换了变量值，请同步改写所有标题、段落、标签与画面内容，并保持相近的篇幅、语调与结构。布局、色彩、字体与动效则严格按规范保持不变。
请将所有文案、图片路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续替换内容而无需修改组件逻辑。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/spatial-os-flagship-keynote-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
