> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 交互式 16:9 代理机构商业提案演示稿

严格按照下方规范构建本网站。将全部 `[VARIABLES]` 替换为你自己的内容，其余布局、视觉与交互保持不变。

## 简介
面向 [BRAND] 提交给 [CLIENT_NAME] 的 12 页 16:9 交互式高客单价设计与工程工作室商业提案演示稿。融合冷峻瑞士编辑网格纪律与秀场画册视觉张力（画廊纸白与深邃秀场玄黑页面交替节奏，搭配国际朱红与克莱因钴蓝核心视觉版块），配备完整浏览器演示控制系统（键盘、触控滑动、`G` 缩略图总览网格、`N` 演讲者备注与实时计时器、`F` 全屏、干净的每页一帧 `@media print` PDF 导出），并内置实时动态重算交付物与总预算的「范围与顾问档位配置器」、视觉方向样板切换器、可点击 12 周冲刺甘特图、情景 ROI 回本模型以及一键提案签批抽屉。

- 目标受众：向企业高管汇报六位数美元级数字化重塑方案的创始人主导设计代理机构、数字产品工作室、品牌总监与技术咨询团队。
- 核心目标：让客户提案全面超越静态 PPT，支持决策者在浏览器中实时调整项目范围、核验冲刺节奏、测算商业 ROI 回本周期并完成在线签批或导出博物馆级 16:9 PDF。
- 语气风格：杂志编辑感、笃定从容、建筑级秩序、克制凝练；宛如一本精选设计专著与高管商业简报的融合体。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/instrument-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保编译后的演示稿在任意静态托管路径下顺畅运行且不生成 Source Map。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（500、600、700、500-italic）、`@fontsource/instrument-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `tailwind.config.js` 中配置 `fontFamily` 令牌：`serif`（`'Cormorant Garamond', Georgia, serif`）、`sans`（`'Instrument Sans', sans-serif`）与 `mono`（`'JetBrains Mono', monospace`），并注册画廊纸白、秀场玄黑、朱红与钴蓝配色令牌。
  - 将全部 12 页文案、演讲者备注、诊断雷达指标、美学样板预设、交付领域、12 周冲刺排期、案例指标、范围档位、可选增值模块、资深团队名单与 ROI 曲线集中在 `src/content.ts`。
  - 在 `src/index.css` 中编写专属 `@media print` 样式表，配合 `@page { size: landscape; margin: 0; }` 隐藏全部交互控制栏与浮层，并将 12 页幻灯片按精确 16:9 满页比例配 `break-after: page` 顺序渲染，确保浏览器直出高质量 PDF。

## 变量
- [BRAND] — 工作室 / 代理机构名称（默认值：「北境设计工坊」）。显示在页眉卷标、封面索引与签批回执中的虚构设计与工程工作室名称。
- [CLIENT_NAME] — 目标客户名称（默认值：「维斯佩拉声学仪器」）。接收本份商业提案演示稿的虚构客户机构。
- [PRIMARY_TAGLINE] — 封面提案主标题（默认值：「品牌架构与旗舰数字产品全面重塑」）。呈现于第 01 页的纪念碑式展示主标题。
- [ENGAGEMENT_CODE] — 提案卷宗编号（默认值：`FOLIO-042 // REPOSITION`）。显示在封面索引与页眉卷标中的等宽编辑编号。
- [CONTACT_EMAIL] — 合伙人联系邮箱（默认值：`directors@ateliernorth.example`）。展示在第 12 页与签批抽屉中的虚构合伙人邮箱。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/interactive-16x9-agency-proposal-deck（默认保留；删除此行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你的变量值不同，请按相同长度、语气与结构重写所有标题、段落、标签与画面文案；布局、配色、字体与动效规范保持不变。
请将全部文案、素材路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块索引，方便后续无需修改组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/interactive-16x9-agency-proposal-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
