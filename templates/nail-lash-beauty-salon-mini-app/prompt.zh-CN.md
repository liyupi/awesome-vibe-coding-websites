> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 美甲美睫工作室预约小程序

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为坐落于 [STUDIO_DISTRICT]、由艺术总监 [ART_DIRECTOR] 领衔的精品美甲美睫品牌 [BRAND] 构建一款移动端优先的美甲图鉴、凝胶美甲与美睫造型选款及技师预约小程序，内置 [MEMBER_TIER] 会员礼遇与公开透明的 [DEPOSIT_POLICY] 订金结算流程。在 <=640px 视口下以无外框的沉浸式原生移动端铺满全屏；在桌面端（>640px）则呈现极简建筑风移动端互动展台与同步状态侧栏。核心交互体验涵盖：支持按甲型轮廓实时切换的美甲质感与色板图鉴网格（珍珠琉璃、丝绒猫眼、清透腮红与美睫护理）、带几何人像徽章的美甲美睫技师档位选择器、基于相对日期的时段矩阵与加项护理，以及可生成持久化电子预约凭证的会员订金结算——全部状态存于 localStorage，全程零外部网络请求。

- 目标受众：习惯在手机端浏览美甲色板并预约定制凝胶造型的精品沙龙顾客、独立美甲美睫主理人，以及专注轻奢生活服务体验的移动端产品设计师。
- 核心目标：让顾客在 1 分钟内直观浏览珠光与丝绒凝胶质感、匹配心仪甲型与技师档位、锁定预约时段并完成清晰的会员订金预约。
- 语气与风格：通透温润、从容优雅、杂志感画册美学与细腻触感并重，呈现精品沙龙高级感而绝无杂乱与催单压迫感。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 和 build: { sourcemap: false }，确保相对路径静态资源正常解析且不输出 source map。
  - 在 src/main.tsx 中引入 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 和 @fontsource/jetbrains-mono (400, 500, 600)，并在 tailwind.config.ts 中配置 serif、sans 与 mono 字体族。
  - 将全部品牌变量、精选图鉴款式（含定制渐变色值、光泽类型、耗时分钟、基础定价与持妆说明）、甲型轮廓、技师档位（含擅长标签、档位加价与完成作品数）、可选加项护理、相对日期时段矩阵及会员折扣计算集中在 src/content.ts。
  - 将当前选中款式、偏好甲型、收藏款式 ID、所选技师 ID、相对日期与时段、勾选加项、会员权益开关及已确认预约凭证持久化存储在以 [BRAND] 为命名空间的 localStorage 中。
  - 通过哈希路由（#/lookbook、#/artists、#/book、#/pass）同步四大核心页面，无哈希打开时默认平滑落入 #/lookbook。

## 变量
- [BRAND] — 美甲美睫工作室品牌名称（默认：「映珠美甲馆」）。显示在顶栏、预约凭证卡与桌面总览侧栏的虚构精品美甲美睫沙龙名。
- [STUDIO_DISTRICT] — 工作室所在街区地址（默认：「柳岸艺坊 4A 室」）。显示在顶部栏与电子签到卡上的虚构精品门店位置。
- [ART_DIRECTOR] — 首席美甲艺术总监姓名（默认：「林晚晴」）。展示在技师档位选择器首位的虚构首席艺术总监。
- [MEMBER_TIER] — 会员折扣礼遇标签（默认：「珍珠会员享 85 折」）。显示在订金结算开关上的简短会员权益名称。
- [DEPOSIT_POLICY] — 预约订金规则标签（默认：「20% 可退订金」）。显示在预约结算面板与确认凭证上的透明订金说明。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/nail-lash-beauty-salon-mini-app（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与数据；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/nail-lash-beauty-salon-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
