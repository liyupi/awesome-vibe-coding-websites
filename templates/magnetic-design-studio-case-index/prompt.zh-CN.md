> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 磁吸设计工作室案例索引

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为立足于 [CITY] 的创意指导、空间视觉与工业设计工作室 [BRAND] 打造的精工作品集网站。首屏采用极具张力的左右分栏画廊版式，将超大号衬线标题与大尺寸画廊摄影及快速索引直连呈现，紧接着进入标志性的全宽交互式「案例索引」——桌面端悬停项目行时，带弹簧阻尼的摄影预览框随光标丝滑跟随切换（移动端与触控设备则固定展示清晰预览卡）。点击任意项目即以流畅过渡滑出完整的杂志式「案例详情抽屉」，呈现高清摄影、客户背景、交付成果与量化成效。全站内置带磁吸回弹效果的分类筛选胶囊、可选的 Web Audio 触感卡点轻响（默认静音，顶栏提供清晰音效开关）、克制的工作室宣言与专业支柱，以及支持 `localStorage` 持久化的交互式「项目范围与周期估算器」。

- 目标受众：需要承接高客单价品牌、空间与数字委托的设计工作室、创意总监、建筑师及跨学科创意机构。
- 核心目标：在最初三秒内以杂志级摄影与磁吸触感交互展现博物馆级工艺水准，并通过交互式范围估算器转化潜在委托客户。
- 语气风格：克制、建筑感、自信，具备博物馆画册般的精准分寸，杜绝广告代理商式的浮夸热词。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中导入 `@fontsource/instrument-serif`（400 常规与斜体）、`@fontsource/plus-jakarta-sans`（400、500、600、700）以及 `@fontsource/jetbrains-mono`（400、500）。
  - 在 `src/content.ts` 中集中维护全部工作室文案、变量默认值、6 个精选案例、实践宣言支柱以及估算器定价档位。
  - 在 `src/audio.ts` 中实现细腻的 Web Audio 触感卡点轻响（仅在用户首次手势交互后创建 `AudioContext`；默认静音；顶栏提供开关）。
  - 将全部 6 张生成的摄影素材下载至 `public/images/`，并统一通过 `./images/<file>` 相对路径引用。

## 变量
- [BRAND] — 工作室名称（默认值：「脊苇工作室」）。虚构的设计工作室名称。
- [CITY] — 工作室所在城市（默认值：「苏黎世 · 京都」）。一到两个工作室驻地城市。
- [TAGLINE] — 首屏杂志主标题（默认值：「以实体工艺，塑造数字与空间品牌。」）。简练有力的展示大标题。
- [AVAILABILITY] — 委托排期状态（默认值：「开放 Q3 委托预约」）。当前工作室可承接项目状态。
- [CONTACT_EMAIL] — 咨询邮箱（默认值："commissions@marrowreed.example"）。虚构的工作室业务咨询邮箱。
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/magnetic-design-studio-case-index（默认值：yes；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同长度、语气和结构重写每一处标题、段落、标签与图片说明。布局、色彩、字体与动效保持不变。
将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/magnetic-design-studio-case-index?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
