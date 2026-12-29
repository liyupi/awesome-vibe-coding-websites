> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 机场免税预订与登机口提货小程序

请严格按照下方规范构建本网站。用你的自定义内容替换所有 [VARIABLES]，其余布局、配色、字体、动效与交互细节保持不变。

## 简介
面向 [BRAND] 在 [TERMINAL] 运营的移动端优先国际航站楼免税香氛、护肤与珍稀烈酒预订及登机口提货小程序。在移动端视口（<=640px）中，界面 100% 满屏贴边呈现柔光雪花石膏杂志风原生小程序，无外置边框且零横向溢出；在桌面端视口（>640px）中，则以美术馆级雪花石膏建筑视口框架搭配右侧交互式场景控制台呈现。

- 目标受众：国际出发旅客、精选伴手礼购置者，以及追求丝滑空侧预订、透明免税价差对比、专属礼盒定制与登机口极速扫码提货体验的奢品旅游零售团队。
- 核心目标：让旅客实时掌握航班截单倒计时、浏览代码绘制的雕塑感美妆与烈酒画册单品并对比免税与市区专柜价差、在线定制烫金字母礼盒、在极速购物袋中校验免税液态额度与 STEB 防拆安全袋状态，并通过确定性登机口提货二维码完成取货，所有状态持久化至 `localStorage`。
- 品牌语气：温润、雕塑感、杂志格调、克制且富于触感——如同专为登机前从容提货打造的巴黎雪花石膏香氛画册。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保所有静态资源通过相对路径加载且不生成 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 将全部品牌文案、航班截单倒计时信息、6 款虚构手工香氛/护肤/烈酒单品（含免税价与市区专柜价、毫升规格、香调或品鉴风味）、礼盒搭配方案、提货柜台位置与历史预订摘要按区块集中维护在 `src/content.ts` 中。
  - 编写细腻的 Web Audio API 精品店提示音工具（`src/sound.ts`），仅在用户首次交互后于加入礼盒或确认登机口提货时合成清透晶莹的轻铃声，并由顶部可见静音/开启按钮控制。
  - 在基于 [BRAND] 派生的命名空间下，将极速购物袋商品、数量、丝带礼装开关、定制烫金首字母、所选提货柜台、当前订单封装进度及历史订单持久化至 `localStorage`，并在桌面端控制台提供一键重置演示状态按钮。
  - 全局妥善遵循 `prefers-reduced-motion`，平滑降级详情抽屉滑入、流光丝带与扫码激光动效。

## 变量
- [BRAND] — 免税精品店品牌名称（默认值：「以太免税 Aether」）。虚构的国际航站楼奢华免税精品店名。
- [TERMINAL] — 航站楼与出发区名称（默认值：「T2 航站楼 · 国际出发厅」）。展示在精品店顶栏的虚构航站楼区域。
- [FLIGHT_BADGE] — 当前航班与登机口徽标（默认值：「AE-802 航班 · C18 登机口」）。用于计算截单与提货步行的虚构航班号与登机口。
- [PICKUP_COUNTER] — 极速提货柜台标签（默认值：「C18 专柜 · 距登机口 90 秒」）。邻近登机口的主空侧提货柜台。
- [SAVINGS_HIGHLIGHT] — 主打免税价差标语（默认值：「较市区专柜至高省 26%」）。杂志头图上的免税价差对比高亮文案。
- [FLAGSHIP_HOUSE] — 主推虚构香氛沙龙名（默认值：「曜石香屋 Maison Solis」）。在头图画册中重点呈现的虚构香氛世家。
- [CREDIT] — 在页脚保留一行小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-airport-dutyfree-pickup-mini-app（默认值：yes；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值撰写。若你替换了自定义变量值，请同步改写所有标题、段落、标签与文案，保持同等篇幅、语气与结构；布局、色彩、字体与动效保持如下规范不变。
请将全部文案、图标路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/mobile-airport-dutyfree-pickup-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
