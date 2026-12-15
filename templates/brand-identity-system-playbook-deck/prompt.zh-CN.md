> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 品牌识别系统手册演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一份 10 页、16:9 比例的新瑞士（neo-Swiss）品牌架构与设计系统手册演示文稿，由 [BRAND] 为 [CLIENT_NAME] 创建（'[EDITION_TAG]'、'[SYSTEM_SCOPE]'）。将画廊级瑞士编辑排版与实时交互式 Brand Voice 滑块、真实的 WCAG 对比度矩阵测试器、正交标志网格图以及键盘/网格幻灯片控件相结合。

- 受众：品牌代理机构、创始产品设计师、CMO，以及向高管利益相关者展示视觉识别系统的创意总监。
- 目标：将静态品牌 PDF 转变为可触控的交互式 16:9 演示文稿，让高管在评审会议期间实时体验语气转变、无障碍对比度规则和标志几何结构。
- 基调：新瑞士图形权威感——严谨的网格、鲜明的字体尺度对比、醒目的 Signal Vermilion 标点，以及零杂乱。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/fraunces (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对的 ./assets/... 脚本和样式表（绝不要使用绝对的 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）、@fontsource/fraunces（500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 将桌面端 1440x900 视口干净地锁定为严格零溢出的 16:9 舞台，支持 Left/Right/Space/Home/End 键、幻灯片概览网格（'G'）、演讲者备注（'N'），以及在 390x844 移动端上的响应式垂直幻灯片堆叠。
  - 在幻灯片 05 上实时计算真实的 WCAG 2.1 相对亮度对比度（`(L1 + 0.05) / (L2 + 0.05)`），以便点击任何前景/背景令牌配对时显示精确的 `12.4:1 AAA` / `4.8:1 AA` / `Fail` 徽章。

## 变量
- [BRAND] — 设计机构或工作室名称（默认："Formwerk"）。虚构的瑞士品牌设计工作室
- [BRAND_SLUG] — 小写域名标识（默认："formwerk"）。用于工作室结尾联系方式
- [CLIENT_NAME] — 正在重塑品牌的客户公司（默认："Vektor Mobility Systems"）。虚构的客户身份主体
- [EDITION_TAG] — 手册页眉版本标签（默认："Brand Identity Playbook · Rev. 03"）。幻灯片页眉徽章，不含年份
- [SYSTEM_SCOPE] — 交付物范围摘要（默认："Geometric Mark · Type Scale · 42 Design Tokens"）。封面元数据行
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/brand-identity-system-playbook-deck（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/brand-identity-system-playbook-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
