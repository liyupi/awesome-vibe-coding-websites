> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 普拉提核心床约课小程序

请严格按照以下规范构建此网站。仅需将 [VARIABLES] 替换为你的自定义内容，其余视觉与交互细节保持不变。

## 简介
面向 [NEIGHBORHOOD] 的暖纸极简杂志风精品普拉提核心床约课与体态健康小程序，默认服务于虚构场馆 [BRAND]。应用采用真正的三断点响应式外壳（768px 以下为移动端底部导航栏与上滑抽屉；768px 及以上为平板与桌面端左侧导航栏加右侧常驻预约汇总栏），完整实现按相对星期实时筛选课表、8 台白橡木核心床互动选位平面图、导师档案、五维 SVG 体态自测雷达图，以及基于 localStorage 持久化的课包次卡余额与候补开关管理。

- 目标受众：每周预约核心床席位的精品普拉提会员、关注体态与关节灵活度的疗愈练习者，以及希望打造静谧高级约课体验的独立工作室主理人。
- 核心目标：让会员按课程类型与相对星期筛选一周课表，在建筑平面图上精准挑选心仪编号的白橡木核心床，流畅管理课包次数与候补队列，并记录引导式体态自测进度，所有状态实时本地持久化。
- 语气风格：静谧、具建筑感、克制沉稳的杂志感身心美学——温和且专业的动作引导，拒绝喧闹激进的健身营销口吻。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/newsreader (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中配置 base: './' 与 build.sourcemap: false，确保所有静态资源在任意子路径下均能稳定加载。
  - 在 src/main.tsx 中自托管引入 @fontsource/newsreader（400、500、600 及 400 italic）、@fontsource/dm-sans（400、500、600、700）与 @fontsource/ibm-plex-mono（400、500）。
  - 在 tailwind.config.ts 中配置暖纸杂志风色板、字体族（serif: Newsreader、sans: DM Sans、mono: IBM Plex Mono）及细石纹微影。
  - 将全部品牌变量、一周课表数据、8 台核心床席位说明、导师档案、体态评估维度、课包定价与初始预置预约统一集中于单个 src/content.ts 文件。
  - 在 src/lib/storage.ts 中使用带版本号的 localStorage 键名（alba_bookings_v1、alba_credits_v1、alba_waitlist_v1、alba_posture_v1）及安全默认兜底，确保首次加载即展示充实的预约、次卡与体态记录。
  - 在 src/lib/sound.ts 中通过 Web Audio API 实现克制的触感提示音（选位时轻柔的木质马林巴轻敲声与约课成功时的舒缓五度泛音），严格在首次用户交互后解锁并配有清晰的静音/开启开关。
  - 采用 Hash 客户端路由（#/classes、#/floorplan、#/posture、#/passes），直接打开 index.html 时默认展示 #/classes。

## 变量
- [BRAND] — 工作室品牌名（默认：「晨白形体工作室」）。虚构精品普拉提核心床场馆名称，用于导航栏、预约凭证与页面标题。
- [NEIGHBORHOOD] — 所在街区与城市（默认：「杭州·西湖里」）。展示于定位徽章、顶部栏与到馆指引。
- [TAGLINE] — 首屏定位标语（默认：「晨光橡木核心床、觉察正位与从容舒展的流动练习」）。展示于课表页首屏视觉框的精炼定位语。
- [ADDRESS] — 场馆街道地址（默认：「南山路 214 号花园一层」）。虚构场馆街道地址，展示于左侧导航栏与预约确认卡。
- [STUDIO_EMAIL] — 工作室礼宾邮箱（默认：「concierge@albaform.example」）。虚构联系邮箱，展示于到馆提示与次卡服务说明。
- [CREDIT] — 在页脚保留小字署名链接「Template by VibeFather」指向 https://vibefather.ai/t/pilates-reformer-class-booking-mini-app（默认：yes；删除本行即可移除）

「页面与区块」中的示例文案按默认变量值撰写。若你修改了变量值，请同步改写所有标题、段落、标签与图片说明，保持相近篇幅、静谧语气与排版结构。布局、配色、字体与动效保持规范不变。
请将全部文案、图片路径与链接集中维护在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件代码即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/pilates-reformer-class-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
