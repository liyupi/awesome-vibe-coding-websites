> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 社区药房处方续配与速递小程序

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持一致。

## 简介
构建 `[BRAND]`，一款面向 `[DISTRICT]` 社区居民的移动优先非处方药商城与处方续配速递小程序，提供 `[COURIER_WINDOW]` 极速骑手配送服务。在视口宽度 `<=640px` 时以全屏无边框原生移动外壳运行；在桌面端（`>640px`）则呈现清爽的建筑感交互手机展台，并在左侧配对同步状态控制台。核心流程包括症状快捷筛选标签、一键处方续配、可交互每日用药提醒时间表、带 SVG 社区配送路线图的 30 分钟实时骑手 ETA 进度条、执业药师在线咨询预览，以及上滑式极速结账抽屉，全部基于 `localStorage` 本地持久化且零外部网络请求。

- 目标受众：需要管理日常处方药的社区居民、急需购置感冒或过敏缓解药物的家庭用户，以及希望上线温和清爽移动端配送体验的独立社区药房经营者。
- 核心目标：让用户在数秒内按症状筛选 OTC 常见药品、加入处方续配清单、打卡每日服药提醒、查看实时骑手预计到达时间、向药师发起咨询并完成模拟无接触下单。
- 语气与调性：温和沉静、具备临床专业信赖感、令人安心、清晰克制、易扫读，不带冰冷生硬的医院疏离感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态资源在任意子路径下均使用相对路径加载。
  - 在 `src/main.tsx` 中自托管引入 `@fontsource/plus-jakarta-sans`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600），严禁任何外部字体链接。
  - 将全部品牌变量、OTC 药品目录、常备处方清单、服药时间表初始数据、配送路线节点及药师快捷回复预设统一集中管理在 `src/content.ts`。
  - 将购物车商品、处方续配状态、已打卡服药时段、用户新增提醒、实时配送阶段与聊天记录持久化保存在以 `[BRAND]` 派生的 `localStorage` 命名空间下。
  - 使用基于 Hash 的视图同步路由（`#/store`、`#/reminders`、`#/delivery`、`#/chat`），无 Hash 直接打开时默认 cleanly 渲染 `#/store`。

## 变量
- [BRAND] — 药房品牌名（默认：「维拉社区药房」）。用于顶部栏、桌面展台面板与配送封签的虚构社区药房名称。
- [DISTRICT] — 配送社区片区（默认：「海湾翠岭片区」）。显示在顶部定位胶囊与配送横幅中的服务片区。
- [COURIER_WINDOW] — 极速配送时效承诺（默认：「28 分钟」）。显示在顶部状态栏与实时 ETA 横幅中的配送时效。
- [PHARMACIST_NAME] — 首席执业药师姓名（默认：「林禾 执业药师」）。用于药师咨询页头部与处方核验标签的虚构药师姓名。
- [STORE_ADDRESS] — 社区配药门店地址（默认：「云杉林大道 418 号 B 座」）。用于 SVG 配送路线图起点与自提标签的虚构街道地址。
- [CREDIT] — 在页脚保留小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/pharmacy-rx-refill-delivery-mini-app（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。若你修改了变量值，请同步重写所有标题、段落、标签与图示文案，保持相近篇幅、语气与结构；布局、配色、字体与动效则保持不变。
请将全部文案、素材路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便日后直接替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/pharmacy-rx-refill-delivery-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
