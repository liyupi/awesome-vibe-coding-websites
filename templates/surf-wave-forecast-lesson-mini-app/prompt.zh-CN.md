> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 冲浪浪况预报与私教预约小程序

严格按照下方规范构建本网站。请将所有 [VARIABLES] 替换为你的目标内容，其余结构、视觉与交互保持不变。

## 简介
面向驻扎在 [COAST_REGION]、以 [HOME_BREAK] 为主场浪点的虚构海岸冲浪俱乐部 [BRAND] 打造的浪况预报、涌浪遥测、冲浪板体积计算器、私教预约与板库租赁小程序（真响应式移动底栏 + 平板/桌面左侧导航轨 Web App），支持 `localStorage` 本地持久化。

- 目标受众：晨浪前查看涌浪与潮汐窗口的海岸浪人、异地旅冲预订租板或私教课程的冲浪客，以及希望快速上线高质感移动应用的独立冲浪俱乐部主理人。
- 核心目标：将实时海况遥测、数据化冲浪板升数匹配与顺畅的一体化约课租板体验融合于一件沉静、精准的移动优先数字仪表盘中。
- 视觉与文案调性：杂志编辑感、含盐海风气息、电影感且高度克制——宛如一本航海潮汐年鉴遇上现代海洋观测仪表台。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/newsreader (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态部署在任意相对子路径下正常工作且不输出源码映射。
  - 在 `src/main.tsx` 中引入 `@fontsource/newsreader`（400、500、600、700）、`@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600、700），并在 `tailwind.config.js` 中配置 `fontFamily` 令牌。
  - 将所有品牌变量、虚构海岸浪点、覆盖今日/明日/第三日的 24 小时涌浪/潮汐/风向数据表、冲浪板库目录、教练名录、湿衣加购项与初始预约记录集中在 `src/content.ts` 单一文件中。
  - 在 `src/storage.ts` 中封装 `localStorage` 持久化逻辑（所选浪点、预报日、英制/公制单位切换、板体升数计算器输入、行程购物袋、已确认预约、静音偏好），并提供稳健的默认兜底值。
  - 在 `src/sound.ts` 中通过 Web Audio API 纯代码合成克制清脆的航海刻度滴答声与预约成功提示音（严格在首次用户交互后惰性启动 `AudioContext`，并在导航栏提供明显静音切换）。
  - 使用 Hash 路由（`#/forecast`、`#/calculator`、`#/lessons`、`#/quiver`），默认或遇到未知 Hash 时回落至 `#/forecast`；在 `src/index.css` 中实现 `prefers-reduced-motion` 完整降级。

## 变量
- [BRAND] — 冲浪俱乐部品牌名（默认：「涌线冲浪俱乐部」）。虚构海岸冲浪俱乐部或教练团队名称。
- [HOME_BREAK] — 主场核心浪点名（默认：「盐角礁湾」）。进入海况预报视图时默认展示的虚构招牌浪点。
- [COAST_REGION] — 海岸区域标签（默认：「北湾海岸」）。展示于活跃浪点旁的虚构海岸带名称。
- [PASS_PREFIX] — 核销凭证前缀（默认：「SL」）。用于生成如 SL-208 风格预约确认码的两位大写字母前缀。
- [PROMO_CODE] — 俱乐部会员优惠码（默认：「DAWN15」）。在行程购物袋抽屉中享受 85 折的简短大写优惠码。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/surf-wave-forecast-lesson-app（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你修改了变量值，请将所有标题、段落、标签与配图描述同步改写为对应内容，保持相同的篇幅、调性与结构；布局、配色、字体与动效严格沿用本规范。
请将所有文案、图片路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块分键，确保后续无需改动组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/surf-wave-forecast-lesson-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
