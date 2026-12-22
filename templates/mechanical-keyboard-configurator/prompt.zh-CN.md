> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 机械键盘配置器

请严格按照以下规范构建本网站。请将所有 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
为 [BRAND] 打造一座完全交互式的 3D 机械键盘定制工作室。首帧即在柔和棚拍灯光下呈现组装完成的 [BOARD]。

- 受众：热衷于对比配列、敲击声学与表面工艺的客制化键盘玩家。
- 目标：自由配置、实时试打、保存并对比多套键盘方案，随后完成模拟下单。
- 调性：将精密工业产品摄影转译为程序化几何建模，界面标签简短直白。

## 技术栈
- 框架：React 19 + Vite
- 样式：Vanilla CSS
- 依赖库：Three.js (MIT)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 Vite 配置中使用相对路径 base './'。本地打包字体与脚本，开启代码压缩并关闭 source map。
  - 将所有可编辑标签、示例文案与产品名称集中存放在同一个内容模块中；将模拟服务逻辑归入单个适配器文件。
  - 使用 Three.js 搭配物理渲染材质（PBR）与本地程序化灯光，由单一配件目录统一驱动 3D 渲染器、配置区块、实时计价与购物车快照。

## 变量
- [BRAND] — 键盘工作室名称（默认：「键序工坊」）
- [BOARD] — 键盘套件系列（默认：「键序一号」）
- [COLORWAY] — 默认键帽配色套装（默认：「工坊奶油白」）
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/mechanical-keyboard-configurator（默认：保留；删除此行即可移除）

「页面与区块」中的文案均按上述默认值编写。如果你的变量值不同，请按相同的篇幅、调性与结构重写所有标题、段落、标签与画面文案。布局、色彩、字体与动效须严格保持一致。
请将所有文案、图片路径和链接集中存放在同一个内容文件中（例如 `src/content.ts`），按区块键值组织，以便后续无需修改组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/mechanical-keyboard-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
