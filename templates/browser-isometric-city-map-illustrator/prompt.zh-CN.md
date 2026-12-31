> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 浏览器等轴测城市地图插画工作室

严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的内容值，其余设计、布局、交互与工程细节保持不变。

## 简介
构建 [BRAND]：一款触感出众、深受设计师喜爱的零后端浏览器等轴测街区与园区地图插画工作室，呈现独立孔版印刷（Risograph）制图工坊的杂志编辑美学。应用打开即直达可交互的 12x12 等轴测 SVG 制图舞台，默认预置三个迷人的手绘风示范街区（初始展示 [DEFAULT_DISTRICT_NAME]）、16 款支持 4 方向旋转的矢量建筑图块、自定义编号地标标注钉、5 套一键切换的出版级印刷配色、网格/阴影/标注图层开关、撤销/重做历史记录、`localStorage` 本地自动保存，以及真正的离线高清矢量 SVG 与 2x / 4K PNG 地图导出。

- 目标受众：品牌设计师、杂志插画师、地产与文旅团队、校园导视规划师、独立出版物作者，以及需要风格化建筑街区插画地图的独立开发者。
- 核心目标：首屏即呈现一眼惊艳、可直接用于印刷出版的等轴测街区插画画布，同时让访客无需登录或后端即可自由摆放、旋转、换色、标注并导出高分辨率矢量与位图插画地图。
- 视觉与文案基调：温润纸感、建筑精度、杂志编辑感、灵动趣味且克制考究，宛如独立孔版印刷制图工作室的精印图版。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态产物在任意子路径下干净运行且不生成 Source Map。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/fraunces`（字重 600、700）、`@fontsource/plus-jakarta-sans`（字重 400、500、600、700）与 `@fontsource/jetbrains-mono`（字重 400、500、600），实现字体 100% 本地自托管，零外部 CDN 请求。
  - 将全部品牌变量、出版级印刷配色 Token、16 款等轴测图块定义、3 套预置 12x12 街区网格布局、默认地标标注钉与界面文案集中维护在单一清晰的 `src/content.ts` 文件中。
  - 在 `src/lib/iso.ts` 中实现纯函数、确定性的 2:1 等轴测投影工具（`gridToIso`、`isoToGrid`、按 `col + row` 从后向前的画家算法深度排序），并在 `src/components/IsoTileArt.tsx` 中实现高精度模块化 SVG 建筑图块渲染器。
  - 在 `src/lib/exportMap.ts` 中实现自包含的离线 SVG 序列化，以及离屏 HTML5 Canvas 的 2x（2400x1600）与 4K（3840x2560）PNG 栅格化导出，仅使用内联 SVG 样式与纯代码绘制图形，确保 Canvas 导出永不触发跨域污染。
  - 在 `src/lib/sound.ts` 中基于 Web Audio API 纯代码合成克制轻柔的触感音效（落印轻响、旋转咔嗒、切换色板和弦、擦除沙沙声），零音频文件依赖，仅在首次用户交互后初始化，并受顶栏静音开关控制。
  - 将图块编辑、地标标注钉、当前色板、图框标题元数据与图层开关状态安全序列化后持久化到 `localStorage`，并支持单个街区一键重置。
  - 全局遵循 `prefers-reduced-motion`，在减少动态偏好下自动关闭悬停浮起、水纹漂移、标注弹跳与抽屉过渡动效。

## 变量
- [BRAND] — 工作室品牌名（默认：「等轴图志工坊」）。显示于顶栏与导出地图铭牌中的虚构出版制图工作室名称。
- [STUDIO_SUBTITLE] — 工作室副标题（默认：「编辑风等轴测地图插画工坊」）。展示于品牌标识旁或导出预览页中的简短定位语。
- [DEFAULT_DISTRICT_NAME] — 默认街区地图名称（默认：「滨水艺术街区」）。首次加载时显示在地图图框铭牌上的默认示范街区名称。
- [DEFAULT_DISTRICT_TAG] — 图版副标编码（默认：「街区插画图版 · PLATE 01」）。显示于街区标题上方或下方的简短大写编辑图版编号（严禁包含公历年份）。
- [SCALE_NOTE] — 比例尺标注（默认：「单格 ≈ 50M · 2:1 等轴测投影」）。印制在地图图例铭牌底部的比例尺与投影说明。
- [CREDIT] — 在页脚/导出弹层底部保留小号「Template by VibeFather」署名链接指向 https://vibefather.ai/t/browser-isometric-city-map-illustrator（默认：保留；删除此行可移除）

下方「页面与区块」中的示例文案按默认值编写。若你替换了变量值，请同步改写所有标题、段落、标签与地标示例，保持相同的篇幅、语气与信息结构；版式、色彩、排版与动效规则保持不变。
请将全部文案、路径与配置数据集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续直接替换内容而无需修改组件源码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/browser-isometric-city-map-illustrator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
