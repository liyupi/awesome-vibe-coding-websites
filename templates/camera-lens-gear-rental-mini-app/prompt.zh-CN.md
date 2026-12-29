> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 电影机镜头与器材租赁小程序

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
打造 [BRAND]——面向电影摄影师与商业摄影师的移动优先电影机身、电影定焦镜头与三轴稳定器租赁小程序，依托 [STUDIO_HUB] 运行，提供以 [DEFAULT_MOUNT] 为核心的旗舰租赁套装（单日基准价 [BODY_DAILY_RATE]/天起）及 [LOCKER_CODE] 全天候智能储物柜自助取还。在 <=640px 移动端视口下以 100% 满屏原生小程序呈现、无任何外框装饰；在桌面端（>640px）则以极简暗色工业建筑感移动视口壳层搭配同步器材清单总览侧栏呈现。核心流程涵盖 E/RF/L/PL 卡口兼容性筛选器、实时器材总重与稳定器载重余量仪表、多拍摄日租金计算器、一键意外损毁保障开关、相对取件时段选择器，以及确定性 SVG 片场智能柜取件二维码通行证——全部状态持久化至 localStorage，零外部网络请求且全程零日历日期。

- 目标受众：预约电影定焦镜头与机身套装的影视摄影师、商业摄影师与独立制片人、打造 24 小时自助取件小程序的器材租赁片场，以及偏爱单色暗黑工业美学的 UI 开发者。
- 核心目标：让影视创作者在 60 秒内完成机身与电影镜头卡口兼容性核验、确认整套器材总重与稳定器载重余量、算清多拍摄日含损毁保障总价，并签发片场智能柜取件二维码。
- 语气风格：单色曜石暗黑工业精密硬件质感、阳极氧化哑光黑金属配利落蚀刻技术刻度、等宽遥测清晰度与克制电影录制琥珀色高亮。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保相对静态资源路径正确解析且不生成 source maps。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（500、600、700），并在 `tailwind.config.ts` 中分别映射为 display、sans 与 mono。
  - 在 `src/content.ts` 中集中维护全部品牌变量（[BRAND]、[STUDIO_HUB]、[DEFAULT_MOUNT]、[BODY_DAILY_RATE]、[LOCKER_CODE]）、覆盖 E/RF/L/PL 与通用接口的 8 款虚构影视器材（含精确重量与日租金）、3 项快捷跟机配件、多拍摄日阶梯费率、相对取件时段与智能柜参数。
  - 将当前卡口筛选条件、已选器材套装明细与数量、拍摄天数（1–14 天）、意外损毁保障开关状态、所选相对取件时段及已签发智能柜取件通行证按 [BRAND] 为键持久化至 localStorage。
  - 通过哈希路由（`#/catalog`、`#/kit`、`#/schedule`、`#/locker`）同步 4 个核心视图，无哈希打开时默认平滑进入 `#/catalog`。

## 变量
- [BRAND] — 影视器材租赁品牌名（默认：「焦匣片场」）。展示于顶栏与智能柜通行证上的虚构电影机、镜头与稳定器租赁屋品牌。
- [STUDIO_HUB] — 片场备机中心与库房位置（默认：「港湾 4 号影棚 · B 库」）。显示在吸顶导航栏与二维码通行证上的简短虚构片场取件点。
- [DEFAULT_MOUNT] — 主打原生镜头卡口（默认：「PL-Mount」）。默认旗舰电影机身套装高亮展示的主镜头卡口规格。
- [BODY_DAILY_RATE] — 旗舰电影机身日租金（默认：「¥1,280」）。领衔电影摄影机身的单拍摄日基准租金。
- [LOCKER_CODE] — 分配的智能取件柜格位号（默认：「04B 格口」）。显示在片场自助取件二维码通行证上的智能储物柜编号。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/camera-lens-gear-rental-mini-app（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/camera-lens-gear-rental-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
