> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 北欧生态度假村开发演示文稿

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
专为位于 [SITE_REGION] 的生态度假项目 [BRAND] 打造的 10 页 16:9 实景摄影建筑文旅开发演示文稿（[ROUND_LABEL]，「[HERO_METRIC]」）。将 4 张静谧丰沛的建筑日光实景图版，与可交互的 SVG 峡湾总体规划图、实时 ADR/入住率 RevPAR 财务模拟器以及完备的演示人机交互融为一体。

- 目标受众：酒店文旅私募股权基金、建筑地产投资人及可持续旅游开发商。
- 建设目标：在传递美术馆级建筑克制美学的同时，清晰呈现扎实可靠的 RevPAR 测算、离网能源韧性与现金对现金酒店投资回报。
- 风格基调：北欧建筑专著气质——沉静、富于材质触感，以真实摄影与严谨财务表格为根基。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 始终输出相对路径 ./assets/...。
  - 将全部 4 张托管实景摄影图版从 https://media.vibefather.ai/assets/a01ac51e-d700-485a-bd27-611b068b41ac/ 下载至 public/images/，并使用 ./images/... 相对路径引用，确保每页幻灯片呈现锐利的本地实景影像。
  - 在 src/main.tsx 中本地引入 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在 src/index.css 中编写专用 @media print 样式表：隐藏交互导航条、弹窗与讲者备注，并将全部 10 页幻灯片按精确 16:9 横向比例以 break-after: page 分页输出。

## 变量
- [BRAND] — 生态度假隐世地名称（默认：「寒盾峡湾」）。虚构北欧隐世度假村名称
- [BRAND_SLUG] — 小写域名标识（默认：「skjoldfjord」）。用于投资人联系邮箱
- [SITE_REGION] — 海岸坐标与区域（默认：「西部峡湾岬角 · 北纬 61.2°」）。虚构北欧地理坐标徽标
- [ROUND_LABEL] — 投资备忘录眉标（默认：「项目股权 · 可持续奢华文旅」）。机密演示文稿徽标
- [HERO_METRIC] — 核心回报指标（默认：「21.8% 目标杠杆 IRR · 净零排放」）。封面核心承保佐证
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/nordic-eco-resort-development-deck（默认：是；删除本行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步重写每一处标题、段落、标签与配图描述——保持相同的篇幅、语气与结构；布局、配色、字体与动效则严格按规范保留。
请将所有文案、图片路径与链接集中在单一内容文件中（例如 `src/content.ts`），按区块分键管理，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/nordic-eco-resort-development-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
