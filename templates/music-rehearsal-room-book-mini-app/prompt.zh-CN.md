> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 乐队排练房预约小程序

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
打造 [BRAND]——坐落于 [STUDIO_LOCATION]、由驻场技术师 [STUDIO_TECH] 保障设备的移动优先隔音乐队与个人排练房预约小程序，单人练习室低至 [SOLO_RATE] 起，配招牌 [SIGNATURE_RENTAL] 机架设备加租。在 <=640px 移动端视口下以 100% 满屏原生小程序呈现、无任何多余外框；在桌面端（>640px）则以极简工业风深色移动视口展示框搭配同步排练室控制台总览侧栏呈现。核心流程涵盖标明虚构架子鼓、电子管音箱与 PA 扩声参数并附带交互式 SVG 声学平面图的隔音房分级卡片、小时级排班时段矩阵、带可选 Web Audio 机械开关音效的触感效果器盘与人声麦加租机架，以及带可互动门禁键盘测试器的 6 位智能门锁密码即时揭晓——全部状态持久化至 localStorage，零后端请求且全程零日历日期。

- 目标受众：预约夜间或周末隔音排练房的乐队与独奏乐手、实现自助智能门锁核销的独立排练室运营者，以及偏爱触感工业硬件风格的移动 UI 设计师。
- 核心目标：让乐手在 30 秒内对比各房型真实乐器硬件配置、锁定连续多小时排练档期、拨动加租效果器盘与麦克风，并即时获取 6 位智能门禁密码。
- 语气风格：触感深色工业音频机架、暖光电子管琥珀指示灯、拉丝硬件面板精度与夜间弱光下的无阻力清晰可读性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保相对静态资源路径正确解析且不生成 source maps。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（500、600、700），并在 `tailwind.config.ts` 中分别映射为 display、sans 与 mono。
  - 在 `src/content.ts` 中集中维护全部品牌变量（[BRAND]、[STUDIO_LOCATION]、[STUDIO_TECH]、[SOLO_RATE]、[SIGNATURE_RENTAL]）、4 个带完全虚构架子鼓、电子管音箱与 PA 扩声参数的隔音排练房档位、基于今天/明天/次日晚间的相对小时排班时段矩阵，以及 6 款排练室设备加租模块。
  - 在 `src/lib/rackAudio.ts` 中通过 Web Audio API 隔离可选触感音效合成：切换房型与拨动设备加租开关时合成轻柔机械拨动声、点击智能门锁测试键盘时发出利落 DTMF 按键音、输入正确密码解锁时奏出轻柔双音提示和弦；严格仅在显式用户点击事件内初始化 AudioContext，并始终尊重顶栏静音开关。
  - 将所选房型档位、相对日期标签、已选连续小时档期、已开启的设备加租项 ID、签发的 6 位智能门禁密码与音效静音状态按 [BRAND] 为键持久化至 localStorage。
  - 通过哈希路由（`#/rooms`、`#/slots`、`#/gear`、`#/pin`）同步 4 个核心视图，无哈希打开时默认平滑进入 `#/rooms`。

## 变量
- [BRAND] — 排练室预约小程序品牌名（默认：「管箱排练社」）。展示于顶栏与门禁通行卡的虚构隔音乐队与个人排练室品牌。
- [STUDIO_LOCATION] — 排练室园区与走廊标识（默认：「铸铁工坊 · B2 隔音廊」）。显示在顶部导航与门禁密码卡上的简短虚构排练场地位置。
- [STUDIO_TECH] — 当值乐器设备技术师（默认：「周明轩 · 驻场设备师」）。展示于桌面端总览侧栏与进场贴士条中的虚构调音技术师。
- [SOLO_RATE] — 单人练习室起始时价（默认：「¥98/小时」）。展示于单人练习间卡片与排练房总览中的入门小时价。
- [SIGNATURE_RENTAL] — 招牌租赁设备加购项（默认：「双过载 + 磁带延迟效果器盘」）。高亮置顶于设备加租机架中的主打虚构效果器盘。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/music-rehearsal-room-book-mini-app（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/music-rehearsal-room-book-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
