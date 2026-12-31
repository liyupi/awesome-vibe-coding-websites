> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 口腔与隐形矫正诊所预约小程序

严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余设计、布局与交互规范全部保持不变。

## 简介
为位于 [CITY] 的 [BRAND] 构建一款宁静、极简、高质感的响应式口腔诊所预约与隐形矫正护理计划微应用。应用打开即直达预填充丰富真实感数据的患者「护理中心」（Care Hub），核心包含可交互解剖级 SVG 牙弓诊疗焦点选择器、专科牙医排班网格、带换副追踪器的每日隐形矫治器佩戴时长进度环，以及透明治疗费用估算器——全部状态平滑持久化至 `localStorage`，零后端依赖。

- 目标受众：需要追踪每日佩戴习惯的在矫隐形矫正患者，以及希望在手机或桌面端对比透明报价、快速预约专科诊位的潜在口腔患者。
- 核心目标：以柔和的暖纸磨砂玻璃美学叠加即点即用的交互工具，消除看牙焦虑与预约阻力：通过可视化牙弓定位护理方向、两步锁定专科时段、实时记录矫治器佩戴达标率，并提供清晰无隐形收费的费用测算。
- 气质语气：沉静、令人安心、临床级严谨、透明且富有触感——呈现北欧建筑感康养诊所的松弛格调，而非冰冷杂乱的医院门户。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态产物可在任意子路径洁净部署且不输出 source map。
  - 配置 Tailwind CSS 3.4 自定义字体族（serif: Fraunces，sans: Plus Jakarta Sans，mono: JetBrains Mono）及与设计规范一致的颜色变量。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（500、600）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600），实现 100% 字体本地自托管。
  - 将所有依赖变量的文案、诊疗项目定义、医生简介、矫治阶段说明、默认预约记录与价目档位集中存放在单个 `src/content.ts` 文件中，方便后续一键换皮。
  - 使用基于 Hash 的客户端路由（`#/`、`#/book`、`#/aligner`、`#/fees`）并与 `window.location.hash` 同步，确保静态托管下直达链接与浏览器前进/后退完全正常。
  - 将全部交互状态（当前选中的牙弓诊疗焦点、已预约/已取消诊位、佩戴计时器开关与当日累计秒数、进餐暂停倒计时、当前矫治器副数、每日护理清单及已保存费用测算）统一存入基于品牌 slug 派生的单个带版本号 `localStorage` 键中，做好安全 JSON 解析，并在诊所信息栏提供低调的「重置演示数据」选项。

## 变量
- [BRAND] — 诊所名称（默认：「澄光口腔诊所」）。用于导航栏、页面标题与预约回执的虚构口腔与正畸诊所名称。
- [TAGLINE] — 诊所副标题（默认：「柔和修复口腔与隐形正畸护理」）。展示在侧边导航栏与预约确认摘要中的安心简介。
- [CITY] — 所在城市（默认：「杭州」）。与门诊时间、诊室指引并排展示的城市名称。
- [CLINIC_ADDRESS] — 诊所街道地址（默认：「天目山路 218 号院 3 楼 300 室」）。展示在预约确认卡片中的虚构诊室地址。
- [SUPPORT_EMAIL] — 护理管家邮箱（默认：「care@chengguangdental.example」）。展示在预约回执详情中的虚构诊所联系邮箱。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/dental-aligner-clinic-booking-mini-app（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值编写。当你的变量值不同时，请按相同字数、语气与结构重写每一处标题、段落、标签与图示说明；布局、色彩、字体与动效保持规范不变。
请将全部文案、素材路径与链接集中保存在单个内容文件（如 `src/content.ts`）中并按区块索引，确保日后替换内容无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/dental-orthodontic-clinic-book-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
