> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 动效表单输入组件套件

请严格按照以下规范构建该网站。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与技术细节保持不变。

## 简介
为「[KIT_NAME]」构建一座利落直观、开箱即玩的 **12 原子动效表单与输入组件工作室**（内置预填充交互示例，使用「[DEMO_EMAIL]」并提供一键填入「[DEMO_OTP]」的 OTP 自动填充按钮）。顶部工作室控制栏包含浅色/暗黑模式切换、全局状态模拟器（`默认 / 校验通过 / 错误抖动 / 禁用态`）、分类筛选器（`全部 12 项 / 身份验证 / 多选标签 / 选择器 / 提交反馈`）以及细腻的机械按键音开关。以利落的 3 列展厅呈现 **12 张风格迥异的交互式表单卡片**：(1) 6 位弹簧 OTP 验证码输入格（自动跳格、支持粘贴、错码时触发抖动，输入「[DEMO_OTP]」呈现庆祝对勾动效）；(2) 密码强度与熵值指示器（4 枚动态校验条件胶囊 + 渐变色条 + 显隐切换）；(3) 可搜索多标签组合框 Combobox（键盘方向键导航、退格键删除、支持创建自定义标签）；(4) 实时翻转支付卡输入框（聚焦 CVV 时卡片平滑翻转）；(5) 浮动标签变形输入框，内置实时邮箱格式验证；(6) 双滑块价格区间条，附带迷你分布直方图；(7) 动效文件拖放上传区，带模拟上传进度与缩略图预览；(8) 国际区号手机号输入框，配简洁可搜索下拉列表；(9) 行内点击即编辑文档标题，带撤销/保存平滑过渡；(10) 预约日期与时段选择器；(11) 触感分段单选与开关组；(12) 变形提交按钮（空闲 → 加载旋转 → 弹簧对勾 → 重置）。点击「检视与代码」（`Inspect & Code`）打开聚焦式演练场弹窗，支持一键复制干净的 React/Tailwind TSX 代码与 AI 提示词。

- 目标受众：负责注册引导、结账流程与后台管理系统表单的全栈工程师与界面设计师。
- 核心目标：将枯燥的表单控件升级为愉悦、无障碍的微交互体验，便于开发者直接压测并无缝接入 React 应用。
- 视觉基调：精工实用美学：纯净展厅白与深岩灰暗黑双模式、利落聚焦光环与富有触感的校验微动效。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 调用。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中导入并本地自托管全部 `@fontsource` 字体包；零外部字体或 CDN 请求。
  - 规划 20+ 个模块化文件，合理划分至 `src/components/inputs/`（12 个功能完整的交互式表单原子组件，具备真实键盘事件处理与 ARIA 无障碍属性）、`src/audio/`（`tactileTicks.ts`）、`src/data/`（`inputSnippets.ts` TSX 代码与提示词导出数据）以及 `src/components/`（`FormStudioBar.tsx`、`CodeModal.tsx`）。
  - 确保错误态抖动动效与校验通过态对勾过渡，既可通过手动输入实时触发，也可通过全局状态模拟器干净驱动。
  - 在所有可复制的代码片段展示界面中，始终呈现干净的 npm/ESM 导入语法（例如 `import ... from 'react'`），严禁在源码任何位置出现外部 CDN URL（禁止出现 jsdelivr、unpkg、cdnjs 或 fonts.googleapis 字符串）。
  - 零控制台报错、零公历年份、零真实商业商标名，且不得出现 `<a href='./'>` 链接。确保在 1440x900 桌面端与 390x844 移动端视口下均具备利落的响应式对齐。

## 变量
- [KIT_NAME] — 表单组件库名称（默认值："纤格表单"）。虚构 UI 组件库品牌名
- [DEMO_EMAIL] — 示例邮箱（默认值："lin@studio.design"）。用于校验输入框的演示邮箱地址
- [DEMO_OTP] — 示例 6 位验证码（默认值："739204"）。用于 OTP 验证码校验演示的有效数字码
- [CREDIT] — 在页脚保留一枚小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/animated-form-inputs-kit（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于上述默认值撰写。若替换为其他值，请同步改写每一处标题、段落、标签与视觉文案——保持相近长度、语气与结构。布局、配色、字体排版与动效规格保持不变。
请将全部文案、图片路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键值索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/animated-form-inputs-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
