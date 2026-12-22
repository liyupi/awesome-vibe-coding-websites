> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 触感胶片调色 LUT 实验室

严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
专为 [BRAND]（[CONSOLE_MODEL]，「[PIPELINE_BADGE]」，默认胶片乳剂「[DEFAULT_STOCK]」）打造的真实暗房电影级调色与 3D LUT 工作室控制台。支持原生实时 HTML5 Canvas 像素级调色、实时 RGB 分量示波器/直方图、可拖曳的原片/调色分屏划像对比，以及标准 `.cube` 3D LUT 与 2 倍高清调色 PNG 导出。

- 受众：调色师、独立电影人、摄影师、创意技术开发者与硬件界面工艺爱好者。
- 目标：提供极具触感且零延迟的硬件级调色台操作界面，让每一次旋转色轮、切换胶片预设与推动推子，都能直观改写实际 Canvas 像素并实时驱动专业技术示波器。
- 调性：广播级 DI 数字中间片调色间——阳极氧化精密铝合金硬件、荧光示波器与克制沉稳的大师匠心。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/ibm-plex-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk（500、600、700）、@fontsource/ibm-plex-sans（400、500、600）与 @fontsource/ibm-plex-mono（400、500、600）。
  - 全部图像调色运算、程序化电影测试图板合成、RGB 分量图 / 亮度波形图 / 亮度直方图实时示波器计算、`.cube` 3D LUT 文本生成（符合标准 17x17x17 Adobe/Iridas .cube 格式）与 2x 调色 PNG 导出均须 100% 在浏览器客户端基于 HTML5 Canvas 实现。

## 变量
- [BRAND] — 调色实验室品牌名（默认：「影色台 35」）。虚构的电影调色控制台名称
- [BRAND_SLUG] — 小写导出文件名前缀（默认：「yingse35」）。用于下载的 .cube 与 .png 文件名前缀
- [CONSOLE_MODEL] — 硬件面板型号铭文（默认：「YS-350 广播级 DI 调色台」）。镌刻于顶栏的设备型号编码
- [DEFAULT_STOCK] — 默认激活胶片乳剂（默认：「琥珀日光 250D」）。初始默认选中的胶片风格预设
- [PIPELINE_BADGE] — 色彩管线状态徽章（默认：「Rec.709 / D65 · 17pt .CUBE」）。等宽遥测状态读数
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/tactile-film-color-grading-lut-lab 的小型「Template by VibeFather」链接（默认：yes；删除此行可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与配图。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），并按区块作为键值组织，方便日后在不改动组件的情况下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/tactile-film-color-grading-lut-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
