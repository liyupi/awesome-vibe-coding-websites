> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端 2x2 画册网格与捏合缩放灯箱

请严格按照以下规范构建该网站组件。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与动效全部保持一致。

## 简介
一款陈列于纯黑曜石零干扰画布（#090A0E）上的移动端 2x2 暗黑编辑风画册网格与共享元素缩放灯箱（Lightbox）独立 UI 组件。内含为 [BRAND] 定制的四幅原创几何建筑光影矢量版画，点击任意图块即可通过 FLIP 共享元素几何平滑展开至沉浸式暗黑灯箱，完整支持双击与双指捏合缩放、带弹性边界的平移拖动、左右滑动切图以及下拉弹性收起归位。

- 目标用户：打磨高触感图片浏览器、编辑画册与移动端作品集灯箱的设计工程师、创意开发者与移动端产品团队。
- 核心目标：提供零外部依赖的生产级多指手势画册网格与共享元素灯箱原语，具备放大后依旧锐利的矢量版画、细腻缩放/平移/滑动/下拉物理反馈，以及右下角紧凑的 Controls 与 Code 检视面板。
- 整体调性：静谧、美术馆策展级暗黑编辑极简主义，兼顾建筑几何克制感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource-variable/instrument-sans (OFL-1.1), @fontsource-variable/cormorant-garamond (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保所有资源在静态托管环境下使用相对路径且不输出 Source Map。
  - 在 src/main.tsx 中直接引入 '@fontsource-variable/instrument-sans'、'@fontsource-variable/cormorant-garamond' 与 '@fontsource-variable/jetbrains-mono'，并在 tailwind.config.ts 中分别绑定为 sans、serif 与 mono 字体族。
  - 在 src/components/ArchitecturalPlates.tsx 中以纯 SVG 几何、多层线性/径向渐变、建筑光影阴影与可选 SVG feTurbulence 细腻纸纹颗粒绘制四幅高质感建筑光影矢量版画，保证在 3x 放大下依然锐利无比。
  - 在 src/components/PhotoGridLightbox.tsx 中完整实现 FLIP 共享元素边界测量与多指针手势数学（双指捏合距离/中心点、双击焦点放大、橡皮筋边界平移约束、横向滑动惯性切图与下拉弹性收起）。
  - 将全部系列标题、图版名称、建筑光影说明与光学镜头参数集中维护在 src/content.ts 中，严禁出现任何日期或年份。

## 变量
- [BRAND] — 虚构编辑工作室或画册出版品牌（默认：「磐石印社」）。简短原创的画廊、设计工作室或建筑出版机构名称。
- [SERIES_TITLE] — 编辑摄影或版画系列标题（默认：「混凝土光影研究」）。2 至 4 词的凝练展览或专题画册系列名。
- [COLLECTION_CODE] — 紧凑图版编号徽章（默认：「卷册 09 · 04 图版」）。简短的图版编目代码，严禁包含日期或年份。
- [INTERACTION_HINT] — 网格底部极简手势提示（默认：「点击图版展开 · 捏合或双击缩放」）。画册卡片底部展示的单行精炼交互提示。
- [CREDIT] — 在 Controls 抽屉底部保留一条轻量的 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/mobile-photo-grid-lightbox-pinch（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按同等字数、语气和结构改写所有标题、标签与说明，同时严格保持布局、配色、字体与动效不变。
请将所有文案、资源路径与链接统一存放在单个内容文件（例如 `src/content.ts`）并按区块分键，方便后续在不改组件代码的前提下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-photo-grid-lightbox-pinch?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
