> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 表单问卷搭建 Web 应用

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
一款明亮现代的交互式表单与问卷搭建 Web 应用 [BRAND]，服务于 [WORKSPACE_TEAM]，预置 3 套可切换表单，以“[DEFAULT_FORM]”为首（另有活动报名回执与岗位投递申请）。包含支持 12 种题型（单行文本、多行文本、单项选择、星级评分、NPS 0–10 分、是非题、下拉选择、电子邮箱、日期、数字、网址、文件标签）的 3 栏搭建编辑器、题目排序、条件跳转逻辑规则与主题强调色定制器；支持键盘快捷键且真正记录新提交结果的“一次一题”对话式实时预览播放器；以及配备 SVG 汇总图表（NPS 半圆仪表盘与评分分布柱状图）、可搜索提交表格与真实 CSV 文件下载的答卷分析仪表盘——全部数据均持久化在 localStorage 中。

- 目标受众：构建调研问卷、新手引导测验与信息收集流程的 SaaS 产品经理、用户体验研究员、增长营销人员及独立创业者。
- 目标：提供一套完整、富有触感、明亮配色的专业对话式表单搭建器、实时作答播放器与数据分析工作室，既可完全离线运行，也能轻松对接任意后端。
- 语气与调性：明亮现代工作室工艺、亲和清晰的信息层级，点缀富有活力的靛蓝与暖橘色。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 Vite 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans (600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在 src/content.ts 中预置 3 份完整表单（每份包含 6–8 道多样题型、真实生效的条件跳转逻辑规则以及 12 条逼真的预填答卷）；将表单编辑、新增字段、主题切换与预览中新提交的答卷持久化到 localStorage，并实现符合 RFC-4180 标准的真实 CSV 文件下载。

## 变量
- [BRAND] — 表单工作室名称（默认：“织表工坊”）。虚构的 SaaS 表单搭建应用名
- [DEFAULT_FORM] — 默认加载的表单标题（默认：“第三季度产品体验与 NPS 调研”）。核心预置表单标题
- [WORKSPACE_TEAM] — 工作空间标签（默认：“产品增长 · 工作室”）。顶栏紧凑工作空间副标题
- [CREDIT] — 在页脚保留一个精巧的“Template by VibeFather”链接指向 https://vibefather.ai/t/form-survey-builder-web-app（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、调性与结构改写每一处标题、段落、标签与配图。布局、色彩、字体与动效保持原样。
将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值索引，以便后续替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/form-survey-builder-web-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
