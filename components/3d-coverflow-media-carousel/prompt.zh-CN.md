> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 封面流媒体轮播组件

请严格按照下方规范构建此网站。将其中的 [VARIABLES] 替换为你的目标内容，其余结构、视觉与交互保持原样。

## 简介
为 [BRAND]（[COLLECTION_TITLE]）打造的展馆级零外框独立 3D 透视封面流媒体轮播 UI 组件，居中置于纯粹的曜石黑展台背景（#090A0D）之上，支持弹簧阻尼拖拽、滚轮切卡、点击聚焦与键盘方向键导航、地面镜面倒影、柔和的 Web Audio 触感刻度音效，以及收纳在右下角的极简浮层 Controls 与 Code 胶囊。

- 目标受众：需要在音乐应用、媒体目录、画册展陈或产品画廊中嵌入高质感触感 3D 轮播组件的前端工程师、设计工程师与创意工作室。
- 核心目标：以组件标志性的居中聚焦激活态呈现一套克制、真实可用比例、60fps 丝滑 CSS 3D 物理动效的独立 CoverFlow 组件，不附加多余营销外框，并提供可一键复制的集成源码。
- 整体气质：精密暗黑工作室工艺——克制、富有触感、沉浸通透且锐利干练。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 产出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保在静态子路径下所有资源正确解析且不生成 source map。
  - 在 src/main.tsx 中直接引入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）与 @fontsource/jetbrains-mono（400、500），禁止任何外部字体 CDN 链接。
  - 将全部专辑条目数据、变量默认值与可复制组件代码字符串集中存放在 src/content.ts 中，修改 [BRAND]、[COLLECTION_TITLE]、[ACCENT_COLOR] 与 [CATALOG_THEME] 时所有封套与元数据同步更新。
  - 在独立 Hook（src/hooks/useSpringCarousel.ts）中基于 requestAnimationFrame 实现临界阻尼弹簧物理引擎，并严格响应 prefers-reduced-motion。
  - 在 src/utils/sound.ts 中纯通过浏览器 Web Audio API 合成可选的触感刻度音与轻柔环境音和弦试听，且仅在首次用户手势后初始化 AudioContext。
  - 在固定于右下角（fixed bottom-4 right-4）的 Controls/Code/Credit 浮层外层容器上添加精确 HTML 属性 data-vf-stage-chrome，以便自动封面截屏与演示录屏时干净隐藏外围控制条。

## 变量
- [BRAND] — 工作室或目录品牌名称（默认：「隼声工坊」）。用于页面标题与克制的目录元数据眉标。
- [COLLECTION_TITLE] — 典藏系列名称（默认：「声场档案」）。与当前激活目录编号并排展示的简短系列标签。
- [ACCENT_COLOR] — 主界面高亮十六进制色值（默认：「#38BDF8」）。控制焦点环、当前进度刻度指示条与交互滑块高亮色。
- [CATALOG_THEME] — 典藏目录主题方向（默认：「模拟合成器与环境音黑胶典藏系列」）。在改写 7 张卡片时，用于指导虚构作品标题、创作者、介质规格与几何视觉风格。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-coverflow-media-carousel（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值撰写。若你的变量值不同，请按相同长度、语气与结构重写所有标题、段落、标签与画面内容，同时保持布局、色彩、字体与动效不变。
请将所有文案、图片路径与链接集中维护在一个内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/3d-coverflow-media-carousel?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
