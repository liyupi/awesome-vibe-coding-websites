> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 在线学习平台

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [PLATFORM_NAME] 构建一座交互式在线课程学习平台，默认以当前活跃学员 [LEARNER_NAME] 登录并显示连续学习 [STREAK_DAYS] 天。配色体系采用深邃墨蓝（#161A33）、向日葵金（#FFC93C）、晴空蓝（#5AB2FF）与暖白纸感（#FBFAF5）。关键要求：第一帧必须直接打开 #/dashboard，呈现 [LEARNER_NAME] 正在修读课程中途的活跃学习状态（绝非空洞的课程目录）——清晰展示连续学习记录、每周目标进度、三门已选修课程的真实完成百分比，以及醒目的「继续学习本节」卡片。五个哈希路由与 window.location.hash 双向同步：(1) #/dashboard — 活跃学习中途仪表盘，含连续学习周历条（周一至周日，不含日期）、学习统计、带插画封面的在修课程卡片与快捷继续按钮；(2) #/catalog — 可筛选课程目录（按主题、难度、时长），囊括三门完整预置虚构课程（「可视化数据叙事」、「面向产品构建者的系统设计」、「日常声音与声学原理」），每门均含多章节大纲、讲师简介与学员评价；(3) #/course — 完整课程详情页，含教学大纲、学习收获、讲师履历、评价与课时启动器；(4) #/player — 交互式课时播放器，内置针对各门课程定制的实时动态 HTML5 Canvas 视觉图解（动态数据图表、系统架构数据包流向、谐波声波干涉），配备播放/暂停、进度条拖动、章节标记、倍速切换（1×/1.25×/1.5×/2×）、可开关同步实时字幕栏、按课时保存至 localStorage 的 Markdown 笔记、标记已完成按钮，以及带即时解析的交互式计分测验；(5) #/certificate — 面向 [LEARNER_NAME] 的整洁可打印结业证书，支持切换课程、显示证书编号、总学时与 window.print() 打印按钮（不含任何日历日期或四位数年份）。将全部 4 张风格统一的插画课程封面 WebP 打包至 public/images/。

- 受众：自主步调学习者、训练营教育者与在线课程创作者。
- 目标：交付一处充满活力、零干扰的学习工作区，从第一个像素起就呈现出真实生动的学习进行态。
- 气质：温暖鼓舞的编辑风学院派——结构清晰，富有触感与研习匠心。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/plus-jakarta-sans（600、700）、@fontsource/inter（400、500、600）与 @fontsource/jetbrains-mono（500、600）。
  - 将全部 4 张生成的风格统一编辑插画 WebP 文件打包在 public/images/ 中，并在 ASSETS.md 中记录清单。
  - 将已完成课时 ID、测验得分与逐课笔记持久化至 localStorage，并将全部路由（#/dashboard、#/catalog、#/course、#/player、#/certificate）与 window.location.hash 保持同步。

## 变量
- [PLATFORM_NAME] — 平台名称（默认值：「明叶学院」）。虚构在线课程平台名称
- [LEARNER_NAME] — 当前活跃学员姓名（默认值：「陈思遥」）。展示在学习仪表盘与结业证书上的虚构学员姓名
- [STREAK_DAYS] — 当前连续学习天数（默认值：「12」）。仪表盘上的连续学习计数器
- [CREDIT] — 在页脚保留一小行「Template by VibeFather」链接，指向 https://vibefather.ai/t/online-learning-platform（默认：保留；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的篇幅、语气与结构重写每一条标题、段落、标签和图像描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/online-learning-platform?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
