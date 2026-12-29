> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端双图前后对比调色卡片

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的独立零装饰（zero-chrome）移动端触控前后对比视觉调色卡片组件，居中陈列于清亮磨砂日光画布（#F5F7FA）。在无虚假手机边框与无外层页面装饰的利落编辑风白色移动端卡片内，呈现高工艺像素对齐的多层 SVG 建筑海景亭落日画面，直观对比平直未调色 RAW Log 灰片与明艳杂志电影感落日调色，并通过丝滑指针捕获磨砂玻璃拖拽手柄、水平/垂直分屏轴切换以及弹簧插值 0% / 50% / 100% 快捷定位胶囊进行操控。

- 目标受众：打造触控优先影像对比器与实时调色预览的移动端产品设计师、创意工具工程师、建筑设计工作室与前端开发者。
- 核心目标：在纯净 #F5F7FA 舞台居中呈现单一博物馆级编辑风磨砂日光移动端双图前后对比卡片，默认即停驻于均衡 54% 分屏位，集成多层建筑落日矢量艺术、丝滑指针拖拽玻璃滑块、分屏轴切换、快捷定位胶囊与一键 TSX/CSS 代码导出。
- 语气风格：编辑画廊日光质感、建筑静谧美学、温暖落日匠心，利落极简而精密。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 以及 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/instrument-serif`、`@fontsource-variable/inter` 与 `@fontsource-variable/jetbrains-mono`。
  - 将全部可配置默认值（[BRAND]、[SCENE_TITLE]、[BEFORE_LABEL]、[AFTER_LABEL]、[ACCENT_HEX]）、三套精选建筑调色 LUT 预设（默认「鎏金时刻」、暮色靛蓝、荒漠赤陶）及其精确 SVG 渐变色标和曝光/色温/对比度增量读数、快捷定位值（0、50、100），以及可直接复制的 TSX/CSS 代码片段集中维护在 `src/content.ts`。
  - 将细腻的程序化 Web Audio API 触感阻尼轻响（滑过 50% 中点或点击快捷定位/分屏轴按钮时的轻柔刻度滴答声）封装在 `src/lib/sound.ts`，严格在用户手势后初始化且默认静音。
  - 按清晰模块拆分组件：`src/components/BeforeAfterCompareCard.tsx`（编辑风移动端卡片容器、含品牌/画面标题与实时分屏百分比徽章的顶栏、指针捕获 `clip-path` 交互视口、磨砂玻璃拖拽圆盘手柄、水平/垂直切换、0/50/100 快捷定位胶囊以及底部调色参数条）、`src/components/ArchitecturalSceneSvg.tsx`（高工艺像素对齐的多层矢量海滨现代主义建筑亭落日艺术，以完全一致的几何路径分别渲染 `raw` 与 `graded` 两种色彩模式，确保分割线两侧零偏移），以及 `src/components/StageControls.tsx`（严格固定于 `fixed bottom-4 right-4` 且带强制 `data-vf-stage-chrome` 属性的悬浮 Controls & Code 胶囊）。

## 变量
- [BRAND] — 虚构调色实验室品牌名（默认：「至日影研」）。展示于卡片微标行的虚构编辑摄影或调色工作室名称。
- [SCENE_TITLE] — 建筑影像画面标题（默认：「海崖回廊 · 35mm」）。标注场景与焦段的简短编辑风图题（不含真实相机品牌或日期）。
- [BEFORE_LABEL] — 调色前角落标签文案（默认：「RAW 灰片」）。固定于未调色画面一角的简短 1–2 词标识。
- [AFTER_LABEL] — 调色后角落标签文案（默认：「鎏金 400」）。固定于已完成调色画面一角的简短 1–2 词标识。
- [ACCENT_HEX] — 编辑风主强调色 HEX（默认：「#D97706」）。用于激活快捷定位胶囊、分屏方向切换与聚焦光环的暖琥珀金强调色。
- [CREDIT] — 在页脚（Controls 抽屉底部）保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-dual-photo-before-after-card（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-dual-photo-before-after-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
