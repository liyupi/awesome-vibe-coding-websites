> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 流体模拟机构网站

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND]（[CITY]）打造一个暗调杂志感创意工作室官网，以全视口实时 WebGL 流体模拟首屏作为视觉锚点。移动光标或滑动手指即可在黑曜石纯黑画布上搅动荧光流体染料，点击则触发绚丽的流体飞溅；巨幅 [BRAND] 字标以镂空发光蒙版悬浮于流体之上。当访客向下浏览精选作品（4 张交互式案例卡片，配代码绘制动态预览与详情抽屉）、服务能力、流程时间轴、荣誉奖项与联系板块时，当前流体配色会随所在区块平滑过渡。内建悬浮「流体实验室」设置胶囊（调色盘选择、染料浓度滑块、辉光开关与低功耗模式）、离屏自动暂停模拟，以及面向低性能设备或 prefers-reduced-motion 的缓动渐变降级方案。

- 受众：品牌总监、产品创始人、创意技术专家，以及寻求标志性 WebGL 作品展示的互动设计工作室。
- 目标：在首帧即呈现令人难忘的响应式实时流体首屏（初始同步注入绚丽多色漩涡——绝不黑屏或空白），继而将好奇心转化为案例深度探索与项目咨询。
- 语调：自信、灵动、具触感与艺术指导气息——将利落的工程精密感与大胆的字体张力融为一体。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@fontsource/syne (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入 @fontsource/syne (700, 800)、@fontsource/space-grotesk (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 在 src/fluid/FluidEngine.ts 中原创编写实时 WebGL2/WebGL 欧拉流体模拟引擎，启用 preserveDrawingBuffer: true，支持 float/half-float 或 RGBA8 安全降级、首帧同步渲染多色初始漩涡、光标/触控速度搅动、点击径向飞溅、动态配色插值、辉光后处理通道，以及基于 IntersectionObserver 的离屏暂停。
  - 当 WebGL 不可用、开启低功耗模式或启用 prefers-reduced-motion 时，渲染简洁的缓动 CSS/Canvas 径向渐变降级背景。
  - 在 src/components/WorkPreviews.tsx 中原创制作 4 个动态 Canvas/SVG 生成式案例预览，并将全部工作室文案与项目数据集中保存在 src/content.ts 中。

## 变量
- [BRAND] — 工作室名称（默认：「流形工坊」）。作为流体镂空蒙版渲染的精炼工作室字标
- [CITY] — 工作室驻地（默认：「苏黎世 · 东京」）。显示在顶栏遥测信息与联系区块中的双城坐标
- [STUDIO_TAGLINE] — 首屏品牌宣言（默认：「为灵动品牌锻造实时数字工艺。」）。凝练的一行工作室定位宣言
- [CONTACT_EMAIL] — 项目咨询邮箱（默认：「hello@kinetiklab.studio」）。显示在联系区块中的虚构工作室邮箱
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/fluid-simulation-agency-website 的小字「Template by VibeFather」链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与画面内容——保持相同的字数长度、语调与结构。布局、色彩、字体与动效保持原描述不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/fluid-simulation-agency-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
