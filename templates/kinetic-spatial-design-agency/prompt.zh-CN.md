> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 动能空间设计机构（Kinetic Spatial Design Agency）

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的一个获奖级瑞士粗野主义创意机构与动态设计展示网站，位于 [CITY]，专精于 [SPECIALTY]（[CONTACT_EMAIL]）。以清透的雪花石膏日光为基调，点缀信号朱红、漆黑墨色与酸性青柠的动态强调色，特色包括：一个纪念碑式的动态排版主视觉，层叠于实时指针响应的 Canvas2D 玻璃棱镜畸变网格之上；一个可筛选的精选作品账册，配有光标追踪的浮动视觉预览；一个可展开的案例研究专著抽屉，内含实时影响力指标；一个真正可玩的 4 章程序化 Canvas 工作室作品集锦，带时间轴拖拽条；一个建筑式能力索引；以及一个交互式项目范围与预算估算器。

- 受众：设计机构、创意总监、动态工作室、品牌咨询公司，以及赢得旗舰客户的独立数字工艺实践团队。
- 目标：在第 1 帧就建立起即刻的视觉权威，如同 Awwwards 月度最佳网站一般，同时通过可触知的实证与轻松的范围界定来转化高管级潜在客户。
- 语调：锐利如刀的瑞士编辑式自信、可触知的动态能量、不装腔作势的工艺感、零机构行话堆砌。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/syne (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }，以便相对资源在任何地方都能干净地解析。
  - 直接在 src/main.tsx 中导入 @fontsource/syne (600, 700, 800)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 和 @fontsource/jetbrains-mono (400, 500)。
  - 为 Hero Kinetic Glass-Prism Grid（主视觉动态玻璃棱镜网格）、4 章可播放 Showreel Scrubber（作品集滚动条）以及全部 6 张精选作品悬停预览卡片构建自定义的程序化 Canvas2D 视觉艺术图版，从而无需任何外部图库图片，每个项目都呈现博物馆级质感。
  - 在 src/content.ts 中集中管理品牌变量、6 个虚构案例研究（包含指标、交付物、架构分解和程序化调色板规格）、工作室能力、实时时区徽章和范围估算器层级。
  - 在光标跟踪预览、动态网格运动和跑马灯/滚动条中遵循 prefers-reduced-motion，并确保在 1440x900 和 390x844 下零控制台错误或水平溢出。

## 变量
- [BRAND] — 设计机构名称（默认：“Forma Kinetic”）。虚构的创意或空间设计工作室名称
- [CITY] — 主要工作室所在城市（默认：“Zurich”）。显示在导航和页脚中的工作室总部
- [SPECIALTY] — 工作室核心专长（默认：“Spatial Web & Identity Systems”）。Hero 区域眉题专长行
- [CONTACT_EMAIL] — 工作室咨询邮箱（默认：“studio@formakinetic.ch”）。页头和咨询控制台中虚构的联系邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/kinetic-spatial-design-agency（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/kinetic-spatial-design-agency?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
