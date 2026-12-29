> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 干洗洗鞋上门取送小程序

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
打造 [BRAND]——面向都市用户的移动优先上门干洗、定制熨烫与麂皮球鞋洗护修复小程序，服务覆盖 [DISTRICT]，主打 [TURNAROUND] 标准时效，由片区专职取送员 [COURIER_LEAD] 负责履约，并享 [MIN_ORDER] 上门取送服务。在 <=640px 移动端视口下以 100% 贴边原生小程序壳层呈现、无任何多余外框；在桌面端（>640px）则以极简建筑感移动视口展示框搭配同步实时工坊总览侧栏呈现。分项洗护袋选配、交互式 SVG 污渍定位钉标注、上门取件时段预约及实时洗护交付追踪均持久化至 localStorage，零外部 API 请求。

- 目标受众：预约上门干洗与球鞋精洗的都市职场人群、升级收衣与污渍建档体验的精品织物护理工坊，以及本地生活服务产品创业者。
- 核心目标：让用户在一分钟内完成衣物与鞋履分项洗护选品、在交互式廓形图上精准钉标污渍位置、预约上门取件窗口，并实时查看从收衣到送回的全流程进度。
- 语气风格：宁静清透的磨砂日光质感、冷静有序的工作台清晰度、温润克制的织物工坊触感，极简且令人安心。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态资源通过相对路径正确解析且不输出 source maps。
  - 在 `src/main.tsx` 中引入 `@fontsource/plus-jakarta-sans`（500、600、700、800）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（500、600、700），并在 `tailwind.config.ts` 中分别映射为 display、sans 与 mono。
  - 在 `src/content.ts` 中集中维护全部品牌变量（[BRAND]、[DISTRICT]、[TURNAROUND]、[COURIER_LEAD]、[MIN_ORDER]）、7 项衣物与球鞋洗护服务目录（大衣西装、真丝针织、球鞋精洗室）、3 枚带归一化 x/y SVG 坐标的预置污渍图钉、相对时间取件窗口列表以及 5 阶段活跃订单追踪数据。
  - 将洗护袋各项目数量、极速加急开关、自定义污渍定位钉与面料备注、已预约取件时段及洗护偏好，以及实时追踪阶段按 [BRAND] 为键持久化到 localStorage。
  - 通过哈希路由（`#/care`、`#/stains`、`#/pickup`、`#/track`）同步 4 个核心视图，无哈希打开时默认平滑进入 `#/care`。

## 变量
- [BRAND] — 衣物与球鞋洗护品牌名（默认：「轻熨回环」）。展示于顶栏、RFID 织物标签与取送回执上的虚构上门干洗与洗鞋工坊品牌。
- [DISTRICT] — 服务片区与取送站点（默认：「北港社区 · 04 号工坊」）。显示在吸顶顶栏与取件摘要中的简短虚构片区标识。
- [TURNAROUND] — 标准交付时效徽章（默认：「24 小时交付」）。展示在顶栏与洗护目录头部的紧凑时效胶囊。
- [COURIER_LEAD] — 片区专职取送员姓名（默认：「林泽宇」）。展示在取件确认单与实时进度追踪卡中的虚构本地取送员。
- [MIN_ORDER] — 免运费上门取送门槛（默认：「满 ¥98 免取送费」）。展示于洗护袋汇总栏的透明门槛徽章。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/dry-cleaning-shoe-care-pickup-mini-app（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/dry-cleaning-shoe-care-pickup-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
