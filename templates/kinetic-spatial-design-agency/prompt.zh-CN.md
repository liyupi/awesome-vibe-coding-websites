> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 动感空间设计机构

请严格按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
为坐落于 [CITY]、专注于「[SPECIALTY]」的创意机构与动态设计工作室 [BRAND]（[CONTACT_EMAIL]）打造一座斩获设计大奖水准的瑞士粗野主义品牌展示官网。整体以明媚雪花石膏日光为底，碰撞信号朱红、极黑墨色与酸性荧光绿动感点缀，包含：叠置于实时指针交互 Canvas2D 玻璃棱镜折射网格之上的纪念碑式动态排版首屏、带鼠标跟随悬浮视觉预览的可筛选精选作品账簿、含实时业务影响指标的可展开案例研究专著抽屉、内置时间轴拖拽条且真正可播放的 4 章节程序化 Canvas 工作室作品集短片、建筑感专业能力索引，以及交互式项目范围与预算估算器。

- 目标受众：品牌设计机构、创意总监、动态影像工作室、品牌咨询公司以及致力于赢取旗舰客户的独立数字工艺团队。
- 核心目标：第一帧即如 Awwwards 月度最佳站点般树立强烈视觉权威，同时借助可交互作品实证与极速范围报价高效转化高层客户。
- 整体调性：犀利自信的瑞士编辑美学、富有触感的动态张力、扎实不浮夸的工艺水准，杜绝空洞的广告行话堆砌。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/syne (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保相对资源在任意路径下准确加载。
  - 在 src/main.tsx 中直接引入 @fontsource/syne (600, 700, 800)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 及 @fontsource/jetbrains-mono (400, 500)。
  - 为首屏动态玻璃棱镜网格、4 章节可播放作品集短片拖拽器以及全部 6 张精选作品悬停预览卡编写定制程序化 Canvas2D 视觉画板，无需任何外部图库照片即可令每件作品呈现美术馆级质感。
  - 在 src/content.ts 中集中管理品牌变量、6 份虚构案例研究（含业务指标、交付清单、架构拆解与程序化配色规范）、工作室核心能力、实时时区徽标与项目范围估算档位。
  - 在指针跟随预览、动态网格形变及跑马灯/信息条中全面遵循 prefers-reduced-motion，并确保在 1440x900 与 390x844 分辨率下零控制台报错、零水平溢出。

## 变量
- [BRAND] — 设计机构名称（默认：「形动空间」）。虚构创意或空间设计工作室名称
- [CITY] — 工作室主驻城市（默认：「苏黎世」）。展示于导航栏与页脚的总部城市
- [SPECIALTY] — 工作室核心专长（默认：「空间网页与品牌识别系统」）。首屏眉标专长文案
- [CONTACT_EMAIL] — 工作室商务邮箱（默认：「studio@formakinetic.ch」）。展示于顶栏与需求咨询台的虚构联系邮箱
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/kinetic-spatial-design-agency 的小号「Template by VibeFather」链接（默认：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、调性和结构改写每一处标题、段落、标签与画面文案。布局、色彩、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/kinetic-spatial-design-agency?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
