> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 抱石攀岩馆日卡与线路打卡小程序

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
打造 [BRAND]——面向 [GYM_HALL] 的移动优先室内抱石攀岩馆日卡、交互式岩壁分区换线图、个人 V0–V10 一把完攀（Flash）/ 完攀（Send）记录本与攀岩装备租借小程序，由首席定线员 [HEAD_SETTER] 主理换线，提供透明 [DAY_PASS] 入场与 [SHOE_RENTAL] 攀岩鞋租赁服务。在 <=640px 移动端视口下以 100% 贴边原生小程序壳层呈现、无任何多余外框；在桌面端（>640px）则以极简建筑感移动视口展示框搭配同步战术岩馆遥测侧栏呈现。岩壁分区筛选、V 级 Flash/Send 打卡、尝试次数统计、自定义动作解法（Beta）笔记、岩鞋与镁粉租赁加购以及入场扫码凭证均持久化至 localStorage，零外部网络请求。

- 目标受众：记录 V 级完攀与追踪每周新线的室内抱石玩家、升级日卡与装备租赁体验的独立攀岩馆，以及偏爱工业暖纸战术界面的设计师。
- 核心目标：让岩友在交互式岩壁平面图上秒查每周新设岩区、一键勾选 Flash 与 Send 实时更新个人 V 级金字塔，并轻松选配攀岩鞋码与镁粉加购生成入场二维码。
- 语气风格：工业仓房实用主义、战术野外记录本清晰度、微带镁粉质感的暖纸触感、利落喷印坐标标号与鲜明岩点分色编码。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保相对资源路径正确解析且不输出 source maps。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（500、600、700），并在 `tailwind.config.ts` 中分别映射为 display、sans 与 mono。
  - 在 `src/content.ts` 中集中维护全部品牌变量（[BRAND]、[GYM_HALL]、[HEAD_SETTER]、[DAY_PASS]、[SHOE_RENTAL]）、5 座带坐标与岩壁仰角的折面 SVG 岩壁分区、8 条覆盖 V1–V10 的预填抱石线路（含岩点颜色与抓握风格）、初始已打卡完攀与在攻项目、日卡/租赁档位及每周工作日换线排班。
  - 将当前岩区/难度筛选、Flash/Send/Project 打卡状态、尝试次数、自定义 Beta 笔记、所选入场卡档位、EU 攀岩鞋尺码、镁粉加购及生效租赁凭证按 [BRAND] 为键持久化至 localStorage。
  - 通过哈希路由（`#/walls`、`#/log`、`#/gear`、`#/pass`）同步 4 个核心视图，无哈希打开时默认平滑进入 `#/walls`。

## 变量
- [BRAND] — 室内抱石攀岩馆品牌名（默认：「镁格抱石」）。展示于顶栏、岩壁平面图头部与入场二维码通行证上的虚构抱石仓房品牌。
- [GYM_HALL] — 仓房场馆与岩区概览（默认：「铸造湾馆 · 5 大岩区」）。显示在吸顶顶栏与入场凭证上的紧凑虚构场馆副标。
- [HEAD_SETTER] — 首席定线员姓名（默认：「林川」）。署名于每周全新换线与馆内基准线上的虚构定线员。
- [DAY_PASS] — 标准单次日卡价格标签（默认：「¥138 日卡」）。展示于租借配置器与入场通行卡上的透明单次门票标价。
- [SHOE_RENTAL] — 攀岩鞋租赁加购价（默认：「¥30 租鞋」）。显示在装备加购模块中的简短攀岩鞋租赁标签。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/bouldering-climbing-gym-pass-mini-app（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/bouldering-climbing-gym-pass-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
