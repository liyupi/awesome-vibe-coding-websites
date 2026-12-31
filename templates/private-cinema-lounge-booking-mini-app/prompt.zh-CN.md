> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 私人影院包间预订小程序

请严格按照以下规范构建此网站。仅需将 [VARIABLES] 替换为你的自定义内容，其余视觉与交互细节保持不变。

## 简介
面向 [CITY] 的高端精品私人影院包间预订与包厢轻食点单小程序，默认服务于虚构品牌 [BRAND]。应用采用真正的三断点响应式架构（768px 以下为移动端底部导航栏与上滑抽屉；768px 及以上为平板与桌面端左侧导航栏加右侧常驻预订汇总面板），完整涵盖主题私密观影包间与相对日期实时时段预约、可挂载至订单的原创独立电影片库、精酿爆米花与无酒精特调鸡尾酒互动购物车，以及基于 localStorage 持久化存储的电子二维码入场券。

- 目标受众：规划约会之夜的情侣、组织小圈层私密观影聚会的影迷，以及运营私人影院酒廊或精品微型影厅的实体空间主理人。
- 核心目标：让宾客浏览不同声学规格的私密观影包间，一键锁定空闲时段，按需绑定心仪独立影片与包厢现制茶歇，并在确认后即刻生成可离线核销的数字二维码入场券，所有状态本地持久化。
- 语气风格：私密、具触感、克制奢华的精品礼宾体验——影厅声学与餐酒描述凝练准确，避免喧闹夸张的促销口吻。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中配置 base: './' 与 build.sourcemap: false，确保所有静态资源在任意子路径下均可正常加载。
  - 在 src/main.tsx 中自托管引入 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 在 tailwind.config.ts 中定义主题色板、字体族（serif: Cormorant Garamond、sans: Plus Jakarta Sans、mono: JetBrains Mono）以及克制的暖铜微光阴影工具类。
  - 将全部品牌变量、包间列表、声学平面图规格、虚构独立片库、精酿餐吧菜单、相对日期标签与初始预置订单统一收口在单个 src/content.ts 文件中。
  - 在 src/lib/storage.ts 中使用带版本号的 localStorage 键名（vrs_bookings_v1、vrs_cart_v1、vrs_draft_v1）及安全 JSON 兜底实现持久化，确保首次打开即呈现充实的预置数据。
  - 在 src/lib/sound.ts 中基于 Web Audio API 编写可选触感微音效（柔和阻尼木质快门轻击与温润暖铜确认和弦），仅在首次用户交互后解锁音频上下文，并严格响应可见的静音/开启切换按钮。
  - 采用 Hash 客户端路由（#/suites、#/films、#/snacks、#/passes），默认回落至 #/suites，保证直接打开 index.html 或在任意视图刷新都能正常渲染。

## 变量
- [BRAND] — 影院酒廊品牌名（默认：「丝绒胶片私享厅」）。虚构私人影院包间品牌名称；用于顶部徽章、电子入场券与页面标题。
- [CITY] — 所在街区与城市（默认：「上海·安福里」）。展示于定位胶囊标签、礼宾抽屉与电子票场馆地址行。
- [TAGLINE] — 首屏定位标语（默认：「4K 激光私密观影包间，配以策展独立片库与现制精酿茶歇」）。展示于包间首屏横幅的一句话核心定位。
- [ADDRESS] — 场馆街道地址（默认：「安福路 418 弄 B 座私享空间」）。虚构场馆街道地址，展示于数字入场券与桌面端左侧导航栏。
- [CONCIERGE_PHONE] — 礼宾联系电话（默认：「(021) 555-0194」）。虚构 555 礼宾电话，展示于入场券详情与到店指引。
- [CREDIT] — 在页脚保留小字署名链接「Template by VibeFather」指向 https://vibefather.ai/t/private-cinema-lounge-booking-mini-app（默认：yes；删除本行即可移除）

「页面与区块」中的示例文案按默认变量值撰写。若你修改了变量值，请同步改写所有标题、段落、标签与图片说明，保持相近字数、克制语气与结构。布局、配色、字体与动效保持规范不变。
请将全部文案、图片路径与链接集中维护在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件代码即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/private-cinema-lounge-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
