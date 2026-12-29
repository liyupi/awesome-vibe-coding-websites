> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 私人 KTV 声学包厢预订小程序

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
打造 [BRAND]——位于 [DISTRICT]、由驻场声学主理人 [SOUND_HOST] 策展的移动优先霓虹暗黑玻璃质感私人卡拉 OK 与高保真聆听包厢预订小程序，包厢起价 [BASE_RATE]，配招牌 [SIGNATURE_PLATTER] 派对餐酒服务。在 <=640px 视口下以 100% 满屏原生小程序壳层呈现、无外框装饰；在桌面端（>640px）则以极简建筑感移动视口展示框搭配同步总览侧栏呈现。核心流程涵盖按人数选房与实时声学灯光主题切换、带升降调/混响滑块与手势解锁 Web Audio API 合成和弦试听的手机点歌遥控器、派对小食拼盘购物车，以及实时 AA 均摊结账与电子门禁卡——全部持久化至 localStorage，零外部网络请求。

- 目标受众：相约欢唱私人包厢的聚会好友、精品 KTV 与声学聆听吧经营者，以及文娱与音乐科技移动端产品设计团队。
- 核心目标：让宾客几秒内按聚会人数选定包厢、调节声学氛围灯光、通过手机点歌台结合真实 Web Audio 升降调/混响试听掌控歌单，并一站式点选拼盘与完成多人均摊结账。
- 语气风格：利落霓虹暗黑夜生活待客之道、触感烟熏玻璃、高保真声学精度，热烈有氛围且在暗光包厢中依然清晰易读。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保相对静态资源路径正确解析且不生成 source maps。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（500、600、700），并在 `tailwind.config.ts` 中分别映射为 display、sans 与 mono。
  - 在 `src/content.ts` 中集中维护全部品牌变量（[BRAND]、[DISTRICT]、[SOUND_HOST]、[BASE_RATE]、[SIGNATURE_PLATTER]）、3 档包厢容量方案、4 套带 HEX 色值的声学灯光主题、横跨 4 种曲风的 10 首 100% 虚构曲目与歌手，以及 6 款派对拼盘与无酒精特饮。
  - 在 `src/lib/synthAudio.ts` 中独立封装 Web Audio API 复音合成和弦试听引擎：将温暖微失谐三角波/正弦波和弦琶音经由低通滤波器与立体声反馈延迟线输出，音高随半音 `keyShift`（-4 至 +4）精准移调，湿声混响尾音随 `reverbPercent`（0 至 100）实时变化；严格仅在用户点击手势后创建/恢复 AudioContext，并支持随时一键静音/停止。
  - 将所选包厢、时长、到店时段、声学灯光主题、实时点歌队列、升降调/混响/麦克风控制台参数、小食拼盘购物车数量、AA 分账人数与已确认门禁通行证按 [BRAND] 为键持久化至 localStorage。
  - 通过哈希路由（`#/rooms`、`#/remote`、`#/snacks`、`#/split`）同步 4 个核心视图，无哈希打开时默认平滑进入 `#/rooms`。

## 变量
- [BRAND] — 私人卡拉 OK 声学酒廊品牌（默认：「回声匣声学空间」）。展示于顶栏与包厢通行证的虚构现代私人 KTV 与聆听酒廊品牌名。
- [DISTRICT] — 场馆商圈与楼层标识（默认：「霓虹艺廊 · 4 层」）。展示在顶栏与包厢电子门禁卡上的简短虚构夜生活地标。
- [SOUND_HOST] — 驻场声学主理人姓名（默认：「林予澈 · 驻场声学师」）。展示在手机点歌遥控台中的虚构驻场调音策展人。
- [BASE_RATE] — 包厢小时起步价（默认：「¥268/小时」）。展示于包厢卡片与费用明细的双人欢唱厢基础小时单价。
- [SIGNATURE_PLATTER] — 招牌派对小食拼盘（默认：「午夜炙烤风味拼盘」）。高亮置顶于酒廊餐吧购物车中的虚构招牌分享拼盘。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/karaoke-private-room-book-mini-app（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/karaoke-private-room-book-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
