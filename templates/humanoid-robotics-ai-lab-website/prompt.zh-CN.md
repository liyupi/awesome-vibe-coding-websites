> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 人形机器人 AI 实验室网站

严格按照以下规范构建此网站。请将 [VARIABLES] 替换为你自己的内容，其余设计与结构保持不变。

## 简介
专为虚构具身智能与人形机器人研究实验室 [BRAND] 及其核心平台 [ROBOT_MODEL] 打造的旗舰科研与硬件官网。首屏以充满张力的中画幅棚拍哑光陶瓷双足平台摄影开篇，结合航天级等宽遥测参数与直达「硬件架构探索器」和「科研论文中心」的快捷入口。向下流畅展开：交互式执行器与硬件蓝图探索器（多层 SVG 全身结构立面图，内置 5 个可点击机械热点——双目视觉阵列、谐波肩部驱动、16 自由度触觉灵巧手、机载算力核心、柔顺踝关节执行器，实时刷新扭矩、质量与控制延迟参数）、实时模拟全身运动学与平衡遥测控制台（在双足行走、双臂精密装配与不平整阶梯柔顺通行三种工况间自由切换，实时观测 SVG 关节力矩曲线与质心相位指示器变化）、精密制造与实地试点摄影画廊、可筛选学术论文中心（支持按全身控制、灵巧抓取、Sim-to-Real、对齐与安全筛选，支持展开摘要抽屉及一键复制 BibTeX）、具身安全与对齐宪章、科研领衔团队与开放研究岗位，以及数据持久化于 localStorage 的企业试点申请弹窗。

- 目标受众：具身智能实验室、人形机器人初创公司、硬科技硬件创始人、工业自动化团队及 AI 科研机构。
- 核心目标：以杜绝科幻陈词滥调与廉价紫色霓虹的方式，清晰传达前沿机械精密感、严谨学术积淀与工业落地就绪度。
- 语气风格：航天实验室般的澄澈克制、沉稳瑞士工业风范、可查证的工程透明度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (400, 500, 600, 700)、@fontsource/inter (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 将全部品牌变量、硬件执行器参数、3 组运动学遥测数据集、6 篇含完整 BibTeX 条目的虚构科研论文、安全准则、团队履历、开放职位与试点选项统一集中存放在 src/content.ts 中。
  - 将全部 6 张生成的摄影作品下载至 public/images/，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 机器人实验室名称（默认值：「动律实验室」）。虚构的具身智能机器人实验室名称
- [ROBOT_MODEL] — 人形平台型号（默认值：「K-04 步履」）。虚构的人形机器人平台代号
- [HERO_HEADLINE] — 首屏主标题（默认值：「为真实物理世界而生的通用灵巧智能。」）。简短建筑感主标题
- [HQ_CITY] — 实验室所在城市（默认值：「苏黎世与匹兹堡」）。虚构实验室总部所在城市
- [CONTACT_EMAIL] — 企业试点联系邮箱（默认值：「pilots@kinetralabs.example」）。虚构企业合作垂询邮箱
- [CREDIT] — 在页脚保留小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/humanoid-robotics-ai-lab-website（默认：yes；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。若你的变量值不同，请相应重写所有标题、段落、标签与视觉内容，保持相近的字数、语气和结构；布局、色彩、字体与动效则保持规范不变。
请将所有文案、图片路径和链接统一集中存放在一个内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/humanoid-robotics-ai-lab-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
