> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# AI 胶囊衣橱穿搭造型移动应用

请严格按照下方规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、交互与工程约束保持原样。

## 简介
为 [BRAND] 打造的真正响应式移动优先 PWA 应用（**严禁绘制任何假手机边框或设备样机外框——浏览器视口本身就是应用**），采用动态色调胶囊（Tonal Expressive Pill）视觉体系，预置 16 件纯代码定制 SVG 服饰插画单品，集成天气与场合智能穿搭组合器、实时单次穿着成本（CPW）统计、出差旅行行李胶囊清单与完整 `localStorage` 本地持久化。

- 目标受众：注重日常穿搭质感的用户、胶囊衣橱爱好者、高频差旅人士，以及准备推出消费级生活方式 PWA 的独立开发者。
- 核心目标：打开即呈现内容充盈、温润灵动、极具触感的个人穿搭造型应用——在 390px 移动端如原生 App 般顺手，在 1440px 桌面端展开为舒展的多栏造型工作台，并将每一件单品、穿着次数、收藏造型与行李勾选持久化至本地。
- 语气风格：温暖、富有表现力、轻盈愉悦且兼顾编辑美感的随身造型搭档，色调克制清晰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/bricolage-grotesque (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 工程配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/bricolage-grotesque`（500、600、700、800）、`@fontsource/dm-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500）。
  - 将品牌默认值、16 件初始胶囊衣橱单品、3 套预置收藏造型、天气/场合预设及 3 组旅行打包清单统一存放在 `src/content.ts`，并绑定 [BRAND]、[BRAND_SLUG]、[OWNER_NAME]、[DEFAULT_CITY] 与 [CONTACT_EMAIL]。
  - 将确定性 AI 穿搭评分、色彩和谐度算法与叠穿建议文案隔离在单一本地模拟适配器文件 `src/services/stylistAdapter.ts` 中（零网络请求）。
  - 在 `src/components/GarmentArt.tsx` 中构建可复用的精细 SVG 服饰矢量渲染组件，支持 14 种独立版型轮廓（`trench-coat`、`blazer`、`overshirt`、`turtleneck`、`cardigan`、`button-shirt`、`pleated-trouser`、`wide-denim`、`slip-skirt`、`loafer`、`sneaker`、`tote-bag`、`sunglasses`、`scarf`），并依据每件单品的主色与点缀色 HEX 值动态着色。
  - 将全部单品、穿着记录、收藏造型、当前锁定单品与行李打包状态持久化至 `localStorage`（键名 `[BRAND_SLUG]_state_v1`），并提供「重置演示数据」操作。

## 变量
- [BRAND] — 应用名称（默认："织搭"）。富有表现力的 AI 穿搭造型 PWA 短名。
- [BRAND_SLUG] — 存储与应用标识（默认："looma"）。用于 `localStorage` 键名与导出文件名的小写标识符。
- [OWNER_NAME] — 用户昵称（默认："林诺"）。显示在顶部问候语中的虚构衣橱主人名字。
- [DEFAULT_CITY] — 默认天气城市（默认："哥本哈根"）。与模拟气温胶囊并排展示的城市名。
- [CONTACT_EMAIL] — 联系邮箱（默认："hello@looma.example"）。紧凑设置抽屉中展示的应用支持邮箱。
- [CREDIT] — 在页脚保留一行小字 "Template by VibeFather" 并链接至 https://vibefather.ai/t/ai-wardrobe-outfit-stylist-mobile-app（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值编写。若你修改了变量值，请同步重写所有标题、段落、标签与图示内容，保持相近篇幅、语气与信息结构；版式、色彩、排版与动效规则严格按规范保留。
请将全部文案、素材路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ai-wardrobe-outfit-stylist-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
