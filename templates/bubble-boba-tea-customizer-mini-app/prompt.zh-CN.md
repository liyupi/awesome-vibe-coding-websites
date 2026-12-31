> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 手作波霸与果茶定制点单小程序

严格按照下方规范构建本网站。请将所有 [VARIABLES] 替换为你的目标内容，其余结构、视觉与交互保持不变。

## 简介
面向位于 [CITY_DISTRICT] 的精品手作茶饮品牌 [BRAND] 打造的波霸与鲜果茶定制点单小程序（响应式 Web App / PWA）。核心围绕一块可交互的程序化分层 SVG 饮品杯画布展开：选择茶底、奶底质地、小料配料、冰块/温度与甜度后，杯身液面色泽、配料层与冰块会实时动态填充，并同步计算实时热量（kcal）、咖啡因含量与单杯价格；同时内置完整常驻茶单、门店取茶排队追踪、8 枚集章卡以及基于 localStorage 的持久化购物袋结账流程。

- 目标受众：需要快速手机点单自提的社区波霸与精品茶饮爱好者，以及需要高质感触控点单 PWA 模板的独立茶饮主理人与产品团队。
- 核心目标：通过即时可视化饮品杯分层预览、透明的实时热量与计价反馈、一键招牌配方预设以及顺畅的自提下单流程，让饮品定制既有趣又高效。
- 视觉与文案调性：温暖、手作、轻快且克制——如同洒满阳光的社区精品茶吧，配有印章牛皮纸菜单与干脆利落的触觉按压反馈。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态部署在任意子路径下正常工作且不输出源码映射。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（600、700、800）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（500、600、700），并在 `tailwind.config.js` 中绑定对应 `fontFamily` 令牌。
  - 将所有品牌变量、茶底、奶底风格、小料配料、招牌预设、常驻菜单饮品、社区自提门店、集章奖励与初始预置订单集中在 `src/content.ts` 单一数据文件中，便于替换变量后统一更新文案。
  - 将 `localStorage` 持久化逻辑（购物袋、进行中与历史自提订单、集章数量、已兑换礼券、收藏配方、所选门店、音效开关偏好）封装在 `src/storage.ts` 中，并做容错 JSON 解析。
  - 在 `src/sound.ts` 中通过 Web Audio API 纯代码合成轻柔悦耳的按键微响、摇杯冰块清脆碰撞声、珍珠啵声与印章落印声（严格在首次用户交互后惰性初始化 `AudioContext`，并在顶栏提供明显的静音/开启切换开关）。
  - 使用 Hash 路由（`#/customize`、`#/menu`、`#/queue`、`#/stamps`），无 Hash 或遇到未知 Hash 时默认回落至 `#/customize`；在 `src/index.css` 中定义柔和弹簧关键帧及 `prefers-reduced-motion` 降级策略。

## 变量
- [BRAND] — 茶饮品牌名称（默认：「糯叶茶研所」）。虚构精品波霸或手作茶吧品牌名。
- [CITY_DISTRICT] — 门店所在社区或街区（默认：「枫庭里」）。旗舰自提吧台所在的虚构街区名。
- [SIGNATURE_DRINK] — 主打招牌饮品名（默认：「炭焙乌龙芝士云顶」）。打开调杯实验室时默认载入的招牌饮品。
- [PICKUP_PREFIX] — 取茶号字母前缀（默认：「M」）。用于生成如 M-042 样式取茶号的单个大写字母。
- [PROMO_CODE] — 演示购物车优惠码（默认：「MOCHI15」）。在结账抽屉中输入可享 85 折的简短大写优惠码。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/craft-boba-tea-customizer-app（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你修改了变量值，请将所有标题、段落、标签与配图描述同步改写为对应内容，保持相同的篇幅、调性与结构；布局、配色、字体与动效严格沿用本规范。
请将所有文案、图片路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块分键，确保后续无需改动组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/bubble-boba-tea-customizer-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
