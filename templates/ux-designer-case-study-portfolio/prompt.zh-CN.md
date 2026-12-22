> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# UX 设计师案例研究作品集

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [BRAND] 构建一个四入口静态作品集网站——这是一位专注于 [PROJECT_SET] 的虚构 [DISCIPLINE]。站点包含作品索引页、基于查询参数驱动的长篇案例研究页、关于页与联系页。其标志性视觉为编辑风「证据板」：精致的代码绘制产品界面、调研批注卡片、低保真线框图以及支持无障碍操作的前后对比滑块。当 `PROJECT_SET` 为「医疗健康与金融工具」时使用下方默认项目内容；否则须按新主题重命名并改写全部项目、调研、界面标签与成果数据，同时严格保留同等结构。

- 受众：需要讲清设计过程与决策依据（而非仅展示最终视觉稿）的独立 UX 与产品设计师、求职设计师、用户研究员及小型设计工作室。
- 目标：引导招聘方、用人经理或潜在客户从快速浏览项目全貌，自然深入可信的设计过程证据，最终发起聚焦清晰的项目垂询。
- 语调：深思熟虑、精准、温和且以证据驱动。以设计师第一人称叙述，多用具体观察与权衡判断，杜绝广告公司的浮夸最高级修饰，并清晰注明所有项目与结果均为虚构示例内容。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource/instrument-serif (OFL)、@fontsource-variable/inter (OFL)、@fontsource/ibm-plex-mono (OFL)
- 构建：`npm run build` → 在 `dist/` 目录输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 为 `index.html`、`case-study.html`、`about.html` 和 `contact.html` 配置 Vite 多页入口；设置 `base: './'` 与 `build.sourcemap: false`。
  - 将全部变量值、导航标签、项目数据、案例正文、调研笔记、指标数据、关于页文案与表单选项统一存放在 `src/content.ts`；当变量更改时同步改写所有关联文案。
  - 创建共用的 `Header`、`Footer`、`Reveal`、`ProjectCard`、`BrowserMock`、`Wireframe`、`BeforeAfter`、`CaseNav` 与 `ContactForm` 组件；每个 HTML 入口挂载各自的 React 根节点。
  - Motion 仅用于位移动效与不透明度入场；阅读进度、线框切换、手风琴展开与对比滑块均通过本地 React 状态和原生事件实现。
  - 在共享入口 CSS 中导入自托管 Fontsource 字体包，并在 Tailwind 配置中定义指定色板、排版、间距与断点。
  - 在 `case-study.html` 中读取 `project` 查询参数并渲染对应项目；若参数缺失或无法识别，则默认渲染第一个项目。

## 变量
- [BRAND] — 设计师姓名（默认：「苏岚」）。用作作品集品牌身份的虚构设计师姓名。
- [DISCIPLINE] — 专业方向（默认：「产品设计师」）。简短的职业定位，例如产品设计师或 UX 设计师。
- [PROJECT_SET] — 案例主题集合（默认：「医疗健康与金融工具」）。三个案例项目共同覆盖的关联行业或领域。
- [LOCATION] — 所在城市（默认：「浙江杭州」）。展示在个人简介与联系信息中的城市与地区。
- [CONTACT_EMAIL] — 联系邮箱（默认：「hello@sulan.design」）。用于邮件联系链接与生成的垂询邮件草稿。
- [AVAILABILITY] — 档期状态（默认：「近期可承接 1 个新项目」）。简短的当前可合作档期说明。
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/ux-designer-case-study-portfolio（默认：开启；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语调和结构改写每一处标题、段落、标签和图片描述。布局、色彩、字体与动效保持不变。
将所有文案、图片路径和链接统一存放在一个内容文件中（例如 `src/content.ts`），并按区块组织键值，方便后续替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ux-designer-case-study-portfolio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
