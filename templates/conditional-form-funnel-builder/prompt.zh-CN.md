> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 条件表单与漏斗搭建器

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余设计、布局与交互规范保持不变。

## 简介
为 [BRAND] 打造的精致浅色编辑风条件表单与分支逻辑漏斗工作室（默认漏斗「[FUNNEL_NAME]」、默认主题「[THEME_NAME]」、基准指标「[COMPLETION_KPI]」）。采用清爽陶瓷白、暖雾灰面板、深黑曜排版、钴蓝逻辑连线与翡翠绿转化徽标，在首帧正中央即呈现实时可交互的多步表单舞台，并通过 4 个同步联动的模式标签赋予搭建者完整掌控力：（1）「搭建」——左侧步骤大纲（拖拽排序，支持从 12 种题型模块中添加/复制/删除步骤）、中央按当前主题（编辑象牙白、黑曜暗夜、森系工作室、暖沙质感、清朗钴蓝）实时渲染的所见即所得交互式步骤卡、右侧步骤属性、选项权重/评分与主题定制面板；（2）「逻辑图谱」——可缩放/拖拽的交互式 SVG 节点流程图，直观展示每一步与条件分支箭头（如 `Role == VP/Founder` → 翡翠绿 VIP 分支、`Score < 30` → 自助体验路径），支持内联新建与编辑条件规则并直接驱动运行时跳转；（3）「交互预览」——完整支持桌面/移动端视图切换的答题运行器，内置真实键盘快捷操作（`A/B/C`、`Enter`）、动态进度条、实时线索评分/报价计算、真实条件跳转与本地作答记录捕获；以及（4）「转化洞察」——逐步骤转化流失柱状图、分支流量占比拆解以及可搜索的作答台账（在预览中完成一次测试提交后立即实时刷新！）。内置 4 套旗舰预置漏斗模板、撤销/重做 + localStorage 持久化，以及真正的纯离线导出（独立单文件可运行 `.html` 表单、React `.tsx` 组件、JSON Schema 与 `.csv` 作答数据）。

- 目标受众：SaaS 创始人、增长营销人员、代理机构、产品研究员以及构建交互式线索漏斗的独立开发者。
- 核心目标：交付一款清爽且真正可用的可视化表单与分支逻辑搭建器，第一帧即直观易用，并支持离线导出可直接部署的 HTML/React 代码。
- 语调风格：清爽现代的 SaaS 编辑工艺感、锋锐直观的交互明晰度，零臃肿表单工具杂乱感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/plus-jakarta-sans (400, 500, 600, 700)、@fontsource/cormorant-garamond (500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 构建真实的条件分支与评分运行时引擎（src/engine/funnelEngine.ts），按序求值逻辑规则（equals、includes、gte、lte、always）以动态决定下一步骤 ID 及累计评分/报价——同一套引擎同时驱动逻辑图谱可视化、交互预览运行器以及导出的独立单文件 HTML。
  - 在 src/content.ts 中编写 4 套完整高水准多步漏斗模板（每套 7–9 步，配备真实分支路径、评分权重及 12 条预置模拟作答记录——严禁使用公历日期，仅使用相对作答编号如 `R-1042` 与耗时如 `48s`！）：（1）企业演示线索筛选（默认载入）、（2）产品市场契合度（PMF）调研、（3）定制代理机构报价计算器、（4）行业峰会讲者申请表。
  - 构建交互式可拖拽 SVG 逻辑流程图（src/components/LogicGraph.tsx），渲染带题型徽章的步骤节点、标注条件谓词（`if score >= 60`）的彩色贝塞尔曲线连线、点击即编规则浮层、自动排版按钮与防环路校验。
  - 实现真正的纯离线导出工作室弹窗，可生成：（1）内嵌 CSS/JS 分支逻辑的独立单文件 `.html` 可交互表单；（2）整洁的 React + Tailwind `.tsx` 组件代码；（3）JSON Schema 定义；（4）`.csv` 作答记录表下载。
  - 遵循 prefers-reduced-motion 规范，并确保在 1440x900 与 390x844 分辨率下零控制台报错、零水平溢出。

## 变量
- [BRAND] — 表单工作室品牌名（默认：「流形表单」）。原创表单与漏斗工作室名称
- [FUNNEL_NAME] — 默认漏斗模板名（默认：「企业演示线索筛选」）。初始激活的多步表单标题
- [THEME_NAME] — 默认视觉主题标签（默认：「编辑象牙白」）。初始答题端视觉主题预设
- [COMPLETION_KPI] — 转化概览胶囊（默认：「74.2% 完成率」）。漏斗完填率指标徽章
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/conditional-form-funnel-builder（默认：保留；删除此行即可移除）

「页面与区块」中的文案均基于上述默认值撰写。如果你的变量值不同，请按同等字数、语调与结构改写所有标题、段落、标签与画面说明；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/conditional-form-funnel-builder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
