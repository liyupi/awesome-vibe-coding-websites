> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端 3D 翻转虚拟金属支付卡组件

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为 [BRAND] 构建一款纯净零多余外壳的独立「移动端 3D 翻转虚拟金属支付卡」UI 组件（卡片等级「[CARD_TIER]」，持卡人「[CARDHOLDER]」，尾号 [LAST_FOUR]，月度限额 [SPEND_LIMIT]），居中呈现于深邃黑曜展台（#090B10）之上。具备丝滑的 180 度 3D 透视翻转动画，可在跟随指针的全息镜面金属正面与绸缎磁条 CVV 背面之间无缝切换，配备眼睛开关一键显隐卡号与 CVV、光学冻结结霜玻璃覆层以及轻触复制反馈胶囊；右下角 fixed bottom-4 right-4 仅保留单一紧凑的暗色玻璃 Controls 与 Code 浮动胶囊，并挂载 data-vf-stage-chrome。

- 目标受众：金融科技产品设计师、设计工程师以及打造奢华虚拟卡金库、3D 透视翻转交互与触感支付 UI 原语的移动端前端团队。
- 核心目标：以真实移动端卡片比例呈现单一博物馆级暗色奢华玻璃 3D 翻转虚拟金属卡钱包组件，零外围杂项、流畅全息镜面高光、通透结霜冻结物理质感以及可一键复制的自包含 TSX/CSS 源码片段。
- 语气与风格：内敛私行奢华气质、拉丝黑曜钛金属、克制香槟钯金镜面高光、烟熏建筑玻璃质感与利落触感反馈。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 和 build: { sourcemap: false, target: 'es2020' }，确保静态资源在任意子路径下干净解析且不输出 source map。
  - 在 src/main.tsx 中引入 @fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600, 700)，并在 tailwind.config.ts 中映射 sans 与 mono。
  - 将全部默认变量（[BRAND]、[CARD_TIER]、[CARDHOLDER]、[LAST_FOUR]、[SPEND_LIMIT]）、虚构合成卡凭证（围绕 [LAST_FOUR] 拼接的 16 位卡号、3 位 CVV「842」、非年份有效期码「08/31」、本月虚拟消费「$6,420」）、3 套奢华金属饰面主题（「黑曜钛金」「香槟黄铜」「午夜蓝宝石」）以及整洁可复制的 TSX 与 CSS 代码片段集中维护在 src/content.ts 中。
  - 在 src/lib/cardAudio.ts 中实现零外部依赖的 Web Audio API 触感微音效模块，在用户首次手势后惰性启用并遵守静音开关，为 180 度翻卡合成柔和丝绸划风声，为显隐/复制合成清脆玻璃卡顿点按声，为冻结/解冻合成清冷晶霜轻鸣。
  - 实现真正的 3D CSS 透视翻转（`perspective: 1200px`、`transform-style: preserve-3d`、`backface-visibility: hidden`），以弹簧缓动完成 `rotateY(180deg)` 旋转，同时叠加细腻的指针跟随 3D 倾角（`±8deg`）与动态径向/锥形全息镜面金属反光带（`mix-blend-overlay` / `mix-blend-screen`），覆盖卡片正反两面。
  - 在 `@media (prefers-reduced-motion: reduce)` 下妥善保护所有连续高光扫射、3D 倾斜物理与结霜闪烁过渡。

## 变量
- [BRAND] — 虚构私行发卡机构品牌（默认：「维斯佩拉私行」）。激光蚀刻在金属卡面与钱包卡片顶栏的虚构奢华金融品牌。
- [CARD_TIER] — 虚拟卡等级标签（默认：「虚拟钛金卡」）。显示在紧凑顶栏与卡背的简短材质或等级名称。
- [CARDHOLDER] — 虚构持卡人姓名（默认：「LIN YAN」）。激光镌刻在卡面左下角的全大写虚构会员姓名。
- [LAST_FOUR] — 虚拟卡尾号 4 位数字（默认：「7412」）。掩码状态下可见、明文展开时拼接于完整 16 位虚拟卡号末尾的 4 位合成尾号。
- [SPEND_LIMIT] — 月度虚拟卡消费限额（默认：「$25,000」）。展示在底部克制消费遥测进度条中的简洁限额数值。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-card-flip-cvv-wallet-tile（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与文案；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-card-flip-cvv-wallet-tile?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
