> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 皮划艇与浆板水岸租借小程序

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
打造 [BRAND]——驻场于 [HARBOR_ZONE]、由港务主管 [DOCK_MASTER] 坐镇的移动优先水岸皮划艇与站立式浆板按小时租借小程序，提供透明的 [SOLO_RATE] 单人皮划艇与 [TANDEM_RATE] 双人皮划艇租借。在 <=640px 移动端视口下以 100% 贴边满屏原生小程序呈现、无任何外框；在桌面端（>640px）则以极简建筑感移动视口展示壳层搭配同步港湾遥测总览侧栏呈现。所有选定的下水码头、小时艇型与防水袋/救生衣装备配置、电子安全免责签署与实时划行计时器均持久化至 localStorage，零外部网络请求。

- 目标受众：周末在码头随租随划的皮划艇与浆板爱好者、查看平静水况的海岸度假宾客，以及水上装备租赁运营方。
- 核心目标：让划手在手机上通过交互式港湾地图核验实时风速与水温安全，选配皮划艇或浆板及防水袋、救生衣尺码，勾选电子安全免责协议，并轻松追踪下水后的实时划行计时。
- 语气风格：晴朗航海感、清透磨砂日光、清晰海事仪表风，兼具安心防护感与轻盈海岸活力。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保相对静态资源路径正确解析且不生成 source maps。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（500、600、700），并在 `tailwind.config.ts` 中分别映射为 display、sans 与 mono。
  - 在 `src/content.ts` 中集中维护全部品牌变量（[BRAND]、[HARBOR_ZONE]、[DOCK_MASTER]、[SOLO_RATE]、[TANDEM_RATE]）、含 SVG 坐标与观景路线元数据的 3 座交互式下水码头、3 个相对水况气象快照（当前、2 小时后、日落漂流）、4 款含 SVG 图形键名的水上艇型、救生衣尺码选项、4 款防水袋/配件加购以及安全免责条款。
  - 将所选下水码头、艇型配置、租借时长、救生衣尺码、装备加购、电子安全免责清单与签名状态、实时划行计时器状态与已划秒数以及历史归还凭据按 [BRAND] 为键持久化至 localStorage。
  - 通过哈希路由（`#/harbor`、`#/fleet`、`#/waiver`、`#/timer`）同步 4 个核心视图，无哈希打开时默认平滑进入 `#/harbor`。

## 变量
- [BRAND] — 水岸皮划艇与浆板租借品牌名（默认：「潮汐泊位」）。展示于顶栏、港湾海图与码头通行证的虚构海岸艇库与水上租赁品牌。
- [HARBOR_ZONE] — 港湾码头群标识（默认：「鹈鹕静湾 · 3 座下水码头」）。显示在品牌字标下方的简短虚构水岸码头位置标签。
- [DOCK_MASTER] — 港湾安全主管姓名（默认：「林舒航 · 驻港船长」）。展示于安全须知与电子免责页底部的虚构码头主管姓名。
- [SOLO_RATE] — 单人皮划艇每小时租金（默认：「¥168/小时」）。展示于单人巡航皮划艇卡片上的透明小时价签。
- [TANDEM_RATE] — 双人皮划艇每小时租金（默认：「¥248/小时」）。展示于双人港湾皮划艇卡片上的透明小时价签。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/kayak-paddleboard-rental-mini-app（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/kayak-paddleboard-rental-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
