> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 宠物美容洗护预约小程序

请严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的业务数值，其余设计与架构细节保持不变。

## 简介
面向 [BRAND]（[STUDIO_DISTRICT]）打造的交互式移动优先宠物美容洗护、浴护套餐与日托预约小程序。在移动端（<=640px）下以全屏贴边原生小程序形态运行，在桌面端（1440x900）下则呈现于带有场景演示控制台的现代建筑感移动视口展台之中。核心包含带定制几何 SVG 萌宠徽章的可切换多宠档案卡、毛质与洗护加项套餐配置器、指定美容师与时段预约及确认底部抽屉，以及交互式 5 步洗护实时进度追踪器。

- 目标受众：习惯在手机端为爱犬与爱猫预约周期洗浴、精细造型修剪及安静半日寄养服务的都市养宠家庭。
- 核心目标：让宠主在 1 分钟内完成选宠、按毛质定制洗护套餐与加项、预约美容师时段，并借助 localStorage 持久化全程追踪从沐浴到待接宠的每一步。
- 风格基调：温暖、令人安心、明快且富有手作质感的消费级门店体验，价格清晰透明，交互细腻跟手。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/bricolage-grotesque (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出纯静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保在静态 CDN 子路径下所有资源均按相对路径正确解析。
  - 在 src/main.tsx 中本地引入 @fontsource/bricolage-grotesque（600、700、800）、@fontsource/plus-jakarta-sans（400、500、600、700）与 @fontsource/jetbrains-mono（500、600），禁止使用任何外部字体链接。
  - 将所有品牌变量、宠物档案、毛质加价系数、洗护套餐、加项护理、美容师团队、相对时段表与 5 步洗护日志集中管理在 src/content.ts 中，替换变量即可联动更新全站视图。
  - 使用基于品牌 slug 命名的 localStorage 键值持久化用户新增的宠物、当前预约草稿、已确认订单以及 5 步洗护实时追踪状态，并在桌面端展台面板中提供一键「重置演示状态」按钮。
  - 在移动端壳层内实现与底部 4 栏标签同步的 Hash 客户端路由（#/、#/book、#/tracker、#/pets），确保离线直接访问与标签切换均不会出现 404。

## 变量
- [BRAND] — 宠物洗护门店品牌名（默认值：「绒爪织间」）。虚构的宠物美容洗护与日托工作室名称。
- [STUDIO_DISTRICT] — 社区门店分店名（默认值：「青溪门店」）。显示在小程序顶部导航栏中的简短门店标识。
- [PRIMARY_CTA] — 主预约按钮文案（默认值：「预约洗护 SPA」）。首屏主推套餐卡上的核心行动按钮。
- [DAYCARE_TIER] — 招牌日托空间名称（默认值：「森氧慢玩寄养厅」）。虚构的半日/全日宠物温和日托档位名称。
- [SUPPORT_PHONE] — 门店礼宾联系电话（默认值：「021-5550-0194」）。显示在接宠电子凭证与帮助抽屉中的虚构前台电话。
- [CREDIT] — 在页脚保留一行小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/pet-grooming-spa-booking-mini-app（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。当你替换变量值时，请按相同长度、语气与结构重写全部标题、正文、标签与插画语境；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接按区块键名集中存放在单个内容文件（如 `src/content.ts`）中，方便后续无需改动组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/pet-grooming-spa-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
