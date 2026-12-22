> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 罗马斗兽场历史探索器

严格按照以下说明构建本网站。请将 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互保持原样。

## 简介
构建由 [BRAND] 推出的原创可探索交互展项「[EDITION]」，面向 [AUDIENCE] 打造。展项采用纯代码构建的 Three.js 罗马斗兽场三维模型，集成轨道旋转与缩放、从奠基建造到风化遗迹的状态时间轴滑杆、四个知识解说热点、富有建筑洞察力的剖切视图，以及导览镜头漫游模式。

- 目标受众：[AUDIENCE]、博物馆参观者，以及任何偏好通过亲手探索理解空间构造的学习者。
- 核心目标：通过直接交互操纵，让观者直观理解外立面、阶梯看台、竞技场台面与地下后勤空间之间的结构关联。
- 整体基调：严谨、富有好奇心、通俗易懂；清晰区分客观观察与建筑推演，并对推算尺寸标注「约数」。

## 技术栈
- 前端框架：Vite + TypeScript
- 样式方案：原生 Vanilla CSS
- 依赖库：three (MIT)、@fontsource/newsreader (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)
- 构建产物：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 本地安装所有依赖。配置 Vite `base: './'`、`build.sourcemap: false` 以及 `npm run build` 构建脚本。
  - 创建 `src/content.ts` 集中管理变量、建筑状态说明、热点解说文案、界面标签与资料来源链接。当变量变更时，同步调整展项标题与受众语调，同时保持建筑主题本身不变。
  - 使用已安装依赖包中的 Three.js `OrbitControls` 及原创程序化网格、CanvasTextures 与着色器，严禁使用现成建筑模型素材。页面加载后立即呈现稳定、高精度的三维模型。

## 变量
- [BRAND] — 探索学习工坊名称（默认值：「石野图志工坊」）
- [EDITION] — 展项标题（默认值：「一座未尽的圆形剧场」）
- [AUDIENCE] — 目标参观人群（默认值：「建筑系学生与充满好奇心的探索者」）
- [ACCENT] — 界面强调色（默认值：「#B58A50」）
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/3d-colosseum-history-explorer（默认：是；删除本行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。若你替换了变量值，请按相同的长度、语气与结构重写每一处标题、段落、标签与配图说明；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），并按区块建立键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-colosseum-history-explorer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
