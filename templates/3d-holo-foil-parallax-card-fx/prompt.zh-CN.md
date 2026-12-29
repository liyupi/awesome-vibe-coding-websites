> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 全息箔片视差卡片动效

请严格按照以下规范构建本页面。仅将方括号内的 [VARIABLES] 替换为你自己的内容，其余所有布局、视觉、动效与工程约束均保持原样。

## 简介
一个纯净全视口舞台级 60fps 交互动效资产，为 [BRAND]（[CARD_TIER]）居中呈现一枚精密加工的 3D 全息衍射箔片金属会员卡，融合程序化 CNC 微雕玑镂纹、彩虹光谱衍射光泽、多层挤出金属边厚、基于 window.__vfRenderAt(t) 的确定性 60fps 八字形自动巡航、弹簧阻尼光标视差、本地离线 60fps WebM 与 2x PNG 导出，以及可一键复制的 Web、HyperFrames 与 Remotion 生产代码。

- 目标受众：需要为网页首屏主视觉或 60fps 发布视频配备锐利 3D 全息金属卡片焦点的产品设计师、前端工程师、金融科技团队与动态视觉创作者。
- 核心目标：交付一款在 t=0 首帧即呈现高辨识度 3D 倾角与彩虹衍射光带的全息箔片卡片，支持鼠标与触控实时交互，并可本地导出无水印 60fps WebM 循环视频、2x PNG 静帧及即插即用代码。
- 视觉基调：犀利的电光金融科技工业精密感——黑曜石钛金属表面、高能酸电光黄绿点缀、清澈光学层次、零视觉杂音。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)、@fontsource/inter (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保静态资源在任意相对子路径下正确解析。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk（500、600、700）、@fontsource/jetbrains-mono（400、500、600）与 @fontsource/inter（400、500、600），并在 tailwind.config.js 中完成字体映射。
  - 将默认卡片文案、配色预设与动效常量集中存放在 src/content.ts 中，替换变量即可同步更新实时舞台与生成的代码片段。
  - 在 src/motion/orbit.ts 中实现共享的确定性运动函数 evaluateOrbit(t, speed)，并在挂载时暴露 window.__vfRenderAt = (tSeconds: number) => void 以支持逐帧精准渲染。

## 变量
- [BRAND] — 发卡品牌名（默认：「曜衡」）。镌刻于卡片正面的简短虚构金融科技或工作室标识。
- [CARD_TIER] — 会员等级标识（默认：「电光黑金 // 一阶」）。以等宽字体呈现的精炼会员等级或版本徽章。
- [HOLDER_NAME] — 持卡人姓名（默认：「陈墨言」）。以宽字距排版的虚构持卡人姓名。
- [SERIAL_CODE] — 序列遥测编号（默认：「YH-8840 · 0419 · 9920」）。分组字母数字卡片识别码（不使用真实银行卡号格式或到期年份）。
- [NODE_TAG] — 清算节点标签（默认：「节点 // ZRH-04」）。展示在卡片右下角的紧凑技术路由标识。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-holo-foil-parallax-card-fx（默认保留；删除本行即可移除）

下方「页面与区块」中的文案均按上述默认值编写。如替换为其他变量值，请保持同等字数、语气与信息结构改写所有标题、标签与说明；布局、配色、字体与动效严格按规范执行。
请将全部文案、资源路径与链接集中在单一内容文件（例如 `src/content.ts`）中按区块组织，方便后续无侵入替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-holo-foil-parallax-card-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
