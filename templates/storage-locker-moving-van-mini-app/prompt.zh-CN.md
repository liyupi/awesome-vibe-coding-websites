> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 同城搬家货运与储物柜小程序

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
打造 [BRAND]——覆盖 [METRO_HUB]、由车队长 [LEAD_DRIVER] 领衔调度的移动优先瑞士工业磨砂日光风格同城即时搬家货车、货运配送、迷你储物柜与搬运帮手预约小程序，紧凑型货车起步价 [VAN_BASE]，并可选加购 [LOCKER_HUB] 恒温暂存仓。在 <=640px 视口下 100% 贴边全屏作为原生小程序呈现、无多余外框；在桌面端（>640px）则以极简建筑感移动视口展示框搭配同步实时调度总览侧栏呈现。核心流程包含带实时 SVG 货厢蓝图的可视化车型容积选择器（紧凑型厢车 / 中型厢式货车 / 加长特大货车）、带楼层选择的电梯/爬楼切换、0–3 名搬运帮手步进器、带实时里程计价的城市路线图与逐项核价调度确认单——全部状态持久化至 localStorage，零外部网络请求。

- 目标受众：同城搬迁公寓或工作室的租客、运输家具与展会物料的小微商户、自助迷你储物仓客户，以及物流调度产品设计团队。
- 核心目标：让客户直观核对货厢精确容积、一键切换楼梯/电梯入户与搬运帮手人数、在清晰路线图上查验逐项里程报价，并在两分钟内锁定一口价实时派车单。
- 语气风格：瑞士工业级严谨精密、磨砂日光通透感、实用主义坦诚透明、利落等宽表格数据与高可视安全橙调度自信。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保相对静态资源路径正确解析且不生成 source maps。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（500、600、700），并在 `tailwind.config.ts` 中分别映射为 display、sans 与 mono。
  - 在 `src/content.ts` 中集中维护全部品牌变量（[BRAND]、[METRO_HUB]、[LEAD_DRIVER]、[VAN_BASE]、[LOCKER_HUB]）、3 档车型参数（紧凑型厢车、中型厢式货车、加长特大货车的长宽高公制尺寸、容积立方英尺、最大载重 kg、起步价与每公里里程费）、交互式大件装车预估器物件、4 条带 SVG 坐标的同城主干路线预设以及储物柜/手推车加购定价。
  - 将所选车型、装车预估物件、上门时段、电梯/步梯开关与楼层数、搬运帮手人数、护具/储物柜加购、路线公里数以及已确认的逐项调度回执按 [BRAND] 为键持久化至 localStorage。
  - 通过哈希路由（`#/fleet`、`#/crew`、`#/route`、`#/dispatch`）同步 4 个核心视图，无哈希打开时默认平滑进入 `#/fleet`。

## 变量
- [BRAND] — 同城即时搬家货车品牌（默认：「疾载搬运」）。展示于顶栏与调度明细回执的虚构城市搬家与货运派单品牌。
- [METRO_HUB] — 服务城区与调度片区（默认：「中城网格 · 4 号片区」）。显示在顶栏与路线地图上的简短虚构城配调度区。
- [LEAD_DRIVER] — 指派车队长与车辆编号（默认：「周启明 · 14 号车组」）。展示于预订确认单上的虚构调度司机与货车编号。
- [VAN_BASE] — 紧凑厢车起步价（默认：「¥168 起步」）。展示于紧凑型厢车卡片上的透明车辆起步调度价。
- [LOCKER_HUB] — 合作自助迷你储物仓名（默认：「格箱恒温自助仓」）。作为预订加购项出现的虚构恒温城市储物柜设施。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/storage-locker-moving-van-mini-app（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/storage-locker-moving-van-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
