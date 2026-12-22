> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 海盐品牌网站

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余部分保持不变。

## 简介
为位于虚构海岸 [COAST] 的手工海盐品牌 [BRAND] 打造一座富于触感的原创官网商店。首屏是一片可交互的海水场景；随页面滚动，潮水退去，逐渐显露出灰陶盐田池底与成簇结盐晶体。其后依次展开图解采盐工艺故事、三款实拍海盐产品陈列、盐田探访预约表单，以及纯本地运行的交互式购物车。

- 目标受众：注重食材肌理、产地风土与质朴手作工艺的家庭料理爱好者、小型精品餐厅采购与美食访客。
- 核心目标：让访客指尖感受盐与潮水的材质肌理，了解三步采盐工序，挑选契合烹饪场景的海盐，并体验标识清晰的本地演示订单或盐田探访预约。
- 语调风格：沉静、具体、从容不迫的中文表达。温暖的手作气息，不作夸大宣传。

## 技术栈
- 框架：Vite + TypeScript
- 样式：Vanilla CSS
- 依赖库：three (MIT)、@fontsource/fraunces (OFL-1.1)、@fontsource/manrope (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 目录生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 Vite 中配置 `base: './'` 与 `build.sourcemap: false`；将所有依赖安装于本地并配置 build 构建脚本。
  - 建立单一 `src/content.ts` 集中管理所有变量、商品数据、导航、表单与图片路径。当变量变更时须同步改写具体文案；示例 B 不得残留示例 A 的品牌名或海岸名。
  - 使用 Three.js 搭配自研 GLSL / `CanvasTexture` 水面着色器场景、`requestAnimationFrame` 与原生滚动进度。不使用其他 WebGL 引擎。场景加载瞬间须立即呈现可见兜底画面。

## 变量
- [BRAND] — 制盐工坊品牌名（默认：「潮汐盐社」）。虚构的小型手工海盐制盐坊；将其字标沉入水下呈现折射效果。
- [COAST] — 虚构海岸地名（默认：「青杨湾」）。虚构海湾地名，不得暗示真实产地或品牌。
- [FOUNDERS] — 采盐人姓名（默认：「林岚与周川」）。两位虚构手工采盐人。
- [COLLECTION] — 三款海盐系列（默认：「潮汐薄盐；柴火烟熏盐；滩涂草本盐」）。三款风味各异的海盐；请连同风味描述、烹饪搭配与产品名一并改写。
- [ACCENT] — 点缀色（默认：「#788575」）。低饱和植物或海岸色调十六进制色值。
- [CREDIT] — 在页脚保留一处小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/sea-salt-brand-website（默认：yes；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。如果你的变量值不同，请相应重写每一处标题、段落、标签与图片说明——保持相同的篇幅、语调与结构。布局、配色、字体与动效须严格按规范执行。
请将所有文案、图片路径与链接集中在同一份内容文件中（例如 `src/content.ts`），并按区块作为键值组织，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/sea-salt-brand-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
