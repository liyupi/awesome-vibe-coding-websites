> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 定制蛋糕烘焙预订小程序

严格按照以下规范构建本网站。请将 [VARIABLES] 替换为你自己的内容值，其余所有设计、布局与交互细节保持不变。

## 简介
面向位于 [NEIGHBORHOOD] 的 [BRAND] 打造的移动优先法式烘焙定制庆典蛋糕工坊与门店冷藏自提预订小程序。在移动端视口（<=640px）下以全屏贴边原生烘焙小程序运行，零横向溢出；在桌面端（>640px）下以典雅无品牌建筑感移动视口展示框架，并在右侧搭配快捷场景演示控制台。

- 目标受众：庆典购礼用户、甜品爱好者与精品蛋糕工坊主理人，希望获得直观悦目的蛋糕定制体验、实时尺寸/口味/手写巧克力牌预览与顺畅的冷藏专柜自提预约。
- 核心目标：支持顾客在纯 SVG 蛋糕工坊中可视化定制 4/6/8 寸蛋糕、实时撰写裱花手写牌寄语、选配蜡烛与丝带礼盒、浏览招牌甜品菜单、预约相对日期自提时段并凭 localStorage 持久化的自提核销码取货。
- 视觉气质：温暖人文感、手作法式甜品美学、诱人克制且触感温润——宛如打发鲜奶油、亚麻礼盒与手工裱花工艺在指尖流转。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 配置要点：
  - 在 vite.config.ts 中设置 `base: './'` 与 `build.sourcemap: false`，确保全部打包资源走相对静态路径且不生成 Source Map。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (500, 600, 700)、@fontsource/dm-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 将全部甜品工坊文案、自提门店专柜、蛋糕尺寸规格、戚风胚与果酱风味档案、奶油色板 HEX、裱花花边样式、蜡烛加购、招牌蛋糕菜单、自提时段与默认已确认订单集中存放在 src/content.ts 中。
  - 将当前定制蛋糕配置、礼盒购物袋商品、所选自提时段及已确认自提订单持久化至以 [BRAND] 标识为命名空间的 localStorage，并在桌面端场景面板提供一键重置。
  - 配备利落 CSS 弹簧过渡与 prefers-reduced-motion 媒体查询，自动柔化或静止烛火微光与切换过渡。

## 变量
- [BRAND] — 法式烘焙品牌名（默认：「绒酥手作甜品屋」）。虚构手工烘焙坊或法式甜品工坊名称。
- [NEIGHBORHOOD] — 门店街区与城市（默认：「椴树广场·杭州」）。显示在顶栏的虚构门店位置。
- [SIGNATURE_CAKE] — 招牌庆典蛋糕名（默认：「丝绒浆果鲜奶蛋糕」）。菜单主推招牌蛋糕名称。
- [BOUTIQUE] — 主自提专柜名称（默认：「椴树旗舰自提柜台」）。主力门店取货柜台名称。
- [BAKE_LEAD] — 最短现烤提前期（默认：「提前 24 小时现烤」）。显示在顶栏的工坊现做徽标。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/custom-cake-bakery-preorder-mini-app（默认：开启；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值编写。当你替换变量值时，请按相同字数、语气与信息结构改写全部标题、说明、标签与视觉文案；布局、配色、字体与动效保持不变。
请将全部文案、资源路径与链接统一存放在单个内容文件（如 `src/content.ts`）中并按区块分键，方便后续不改组件即可快速换皮。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/custom-cake-bakery-preorder-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
