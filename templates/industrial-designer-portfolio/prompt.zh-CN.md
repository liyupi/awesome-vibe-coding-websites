> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 工业设计师作品集

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一位虚构家居器物工业设计师的个人作品集，包含四件作品：电水壶、台灯、便携音箱与椅子。每个项目详情页完整记录从调研笔记、手绘草图、泡沫油泥模型、带色卡的 CMF 看板（色彩、材质、表面工艺）到最终产品渲染图的全过程；其中两件作品配备代码构建的 3D 旋转展示台与材质切换器；奖项与媒体报道以时间线呈现；个人简历支持一键下载。全部渲染图均采用统一简洁的棚拍风格且不含任何标志。配色采用混凝土灰 #E7E5E0、石墨深灰 #2B2D31 与单一安全橙 #FF6B1A，搭配精准的工程技术排版。

- 受众：家居器物品牌的设计总监、正在筹备首款硬件产品的初创团队，以及寻找自由工业设计师的设计工作室。
- 目标：清晰展示设计师将一件器物从前期调研推进至量产落地的完整能力，并促成简历下载或项目垂询。
- 语调：精准而沉稳，如同写得极佳的规格说明书：交代尺寸、材质与取舍理由，摒弃浮夸的设计陈词滥调。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、motion (MIT)、lucide-react (ISC)、@fontsource-variable/big-shoulders (OFL-1.1)、@fontsource-variable/spline-sans (OFL-1.1)、@fontsource/spline-sans-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - vite.config.ts：设置 base 为 './'，build.sourcemap 为 false，不将 src/ 中任何文件复制到 dist/。
  - tailwind.config.js：扩展色彩 concrete #E7E5E0、white #F7F6F3、graphite #2B2D31、graphiteSoft #3A3D43、muted #55585F、orange #FF6B1A；字体族 display 为 'Big Shoulders Variable'，sans 为 'Spline Sans Variable'，mono 为 'Spline Sans Mono'。
  - 在 src/three/models.ts 中使用基础几何体代码构建 three.js 模型（电水壶由 LatheGeometry 壶身、TubeGeometry 壶嘴、TorusGeometry 把手构成；台灯由圆柱体与 ConeGeometry 灯罩构成），配合 MeshStandardMaterial 与三点布光；不加载任何外部模型文件。
  - src/components/Turntable.tsx 在单个 canvas 中维护一个 WebGLRenderer，按需渲染并在旋转时持续绘制，将 devicePixelRatio 上限设为 2，组件卸载时完整销毁释放资源。
  - 轻量 hash 路由读取 location.hash：#/（首页）、#/work、#/work/<slug>；路由切换时自动滚回顶部。不引入路由库。
  - 全部文案、作品、流程步骤、色卡、奖项、媒体与简历文本均以类型化对象存放于 src/content.ts；组件中绝不硬编码文案。

## 变量
- [BRAND] — 设计师姓名（默认值：「林维宁」）
- [CITY] — 工作室城市（默认值：「哥本哈根」）
- [FEATURED_PRODUCT] — 代表作品名称（默认值：「羽管电水壶」）
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/industrial-designer-portfolio（默认值：yes；删除本行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语调与结构重写所有标题、段落、标签与视觉内容；布局、配色、字体与动效保持原样。
请将全部文案、图片路径与链接统一存放在单个内容文件中（例如 `src/content.ts`），按区块键名组织，方便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/industrial-designer-portfolio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
