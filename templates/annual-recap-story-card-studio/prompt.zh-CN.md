> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 年度回顾故事卡片工作室

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互保持不变。

## 简介
一个风格鲜明、离线优先的年度回顾海报与故事卡片工作室，品牌名为 [BRAND]，预置了面向 [SUBJECT_NAME]（[SUBJECT_HANDLE]）的 5 张季度回顾卡片组，重点呈现「[HERO_NUMBER] [HERO_UNIT]」。支持用户自定义每一项统计数据、在 9:16 故事竖版与 1:1 方形比例间切换、切换 6 套高饱和设计师配色方案，并通过 HTML5 Canvas 在本地直接导出真正的 2x 高清 PNG 图像。

- 目标受众：创作者、开发者、创业者、运动记录者以及需要制作高传播度年度回顾分享图的 SaaS 营销团队。
- 核心目标：无需登录注册，完全离线在数秒内生成色彩饱满、出版级品质的 1080x1920（9:16）或 1080x1080（1:1）年度回顾卡片。
- 整体调性：高能量庆典编辑风——极具冲击力的色彩对比、锐利的巨型数字排版，彻底告别平庸的企业模板感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/bricolage-grotesque (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 始终输出相对路径 ./assets/...
  - 在 src/main.tsx 中引入 @fontsource/bricolage-grotesque (500, 600, 700, 800)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)，确保 HTML5 Canvas 渲染 100% 本地化且不被跨域污染
  - 在 src/canvasExporter.ts 中构建专用的纯 HTML5 2D Canvas 渲染器，精准绘制全部 5 套卡片模板（核心头条数据、Top 3 排名柱状图、节律脉冲图、连续打卡徽章、创作者原型人格）以及全部 6 种视觉主题，支持 1080x1920（9:16）或 1080x1080（1:1）分辨率，并通过 canvas.toBlob() 触发真实的 .png 下载
  - 将 5 张预置回顾卡片、6 套视觉主题预设与原型人格预设集中存放在 src/content.ts 中，以 [BRAND]、[SUBJECT_NAME]、[SUBJECT_HANDLE]、[HERO_NUMBER] 与 [HERO_UNIT] 为核心键位，并支持 localStorage 草稿持久化

## 变量
- [BRAND] — 回顾工作室名称（默认值：「拾光年报」）。虚构的年度回顾卡片创作工具名
- [SUBJECT_NAME] — 创作者或团队名称（默认值：「林致远」）。显示于回顾卡片上
- [SUBJECT_HANDLE] — 创作者账号标识（默认值：「@linzhiyuan」）。显示于卡片页脚
- [HERO_NUMBER] — 卡片 1 巨型核心数值（默认值：「428」）。头条回顾统计数值
- [HERO_UNIT] — 卡片 1 指标标签（默认值：「次设计提交合并」）。核心数值下方的副标题
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/annual-recap-story-card-studio（默认：保留；删除此行即可移除）

「页面与区块」下的示例文案均基于默认值编写。如果你的变量取值不同，请对应重写每一处标题、段落、标签与配图内容——保持同等字数长度、语调与结构。布局、配色、字体与动效保持原样不变。
将所有文案、图片路径与链接集中管理在一个内容文件中（例如 `src/content.ts`），并按区块分类键值，方便后续在不改动组件代码的情况下直接替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/annual-recap-story-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
