> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端长按确认支付胶囊

请严格按照下方规范构建本页面。将方括号内的 [VARIABLES] 替换为你自己的内容，其余设计、交互与技术细节保持原样。

## 简介
一个零外围干扰的纯黑曜石极简舞台（`#07090E`），在视口中央仅展示单个原子级移动端长按确认支付胶囊组件，服务于 [BRAND]（向 [RECIPIENT] 支付 [AMOUNT]，默认长按时长 `[HOLD_DURATION]s`）。通过指针、触控或键盘 Space/Enter 持续长按这颗气势充裕的 `72px` 高精加工胶囊按钮，即可看到熔融翠金径向进度浪潮与锐利流光 SVG 圆角胶囊外圈扫光携游动高光点同步环绕蓄能；达到 100% 时通过弹簧物理瞬间形变为翠金验证对勾迸发，伴随放射状微光粒子与精致的纯代码合成 Web Audio 确认和弦提示音。右下角严格固定于 `fixed bottom-4 right-4` 的单颗折叠角标胶囊携带 `data-vf-stage-chrome` 属性，内含重置、长按速度/主题/金属配色切换、音效静音与可直接复制的 React / Tailwind / shadcn TSX 源码。

- 目标受众：致力于在移动端打造黑曜石鎏金高级质感与真实弹簧触觉反馈的高价值支付确认交互的设计工程师、金融科技 UI 专家与 React 开发者。
- 核心目标：在纤尘不染的黑曜石画布中央交付一颗展馆级暗黑奢华长按确认支付胶囊，无任何外部网页冗余导航；静止态即具立体金属光学深度，长按过程实现丝滑 60fps 径向与描边双重扫光、弹簧确认迸发，并提供整洁可复制的 TSX 源码。
- 视觉与氛围基调：源自高级制表工艺的私人银行极简美学——哑光深邃黑曜石基底、拉丝钛金倒角、熔融祖母绿与拉丝香槟金流光、清晰等宽数字排版与沉稳克制的物理按压分量感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false, target: 'es2020' }`，确保静态资源在任意子路径下准确解析且不输出任何 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/plus-jakarta-sans`（字重 500、600、700）与 `@fontsource/jetbrains-mono`（字重 400、500、600），并在 `tailwind.config.ts` 中映射 `sans` 与 `mono` 字体家族。
  - 在 `src/content.ts` 中集中管理全部变量默认值（[BRAND]、[AMOUNT]、[RECIPIENT]、[HOLD_DURATION]）、金属光泽配色预设（翠影鎏金 `#10B981` + `#E5B85B`；曜阳琥珀 `#F59E0B` + `#FDE68A`；碧玉铂银 `#14B8A6` + `#E2E8F0`）、长按速度档位（`0.8s`、`1.2s`、`1.8s`）、无商标虚构金库账户文字（`金库账户 •••• 4820`）以及自包含可复制的 React / Tailwind / shadcn `HoldToConfirmPill.tsx` 源码。
  - 在 `src/components/HoldPaymentPill.tsx` 中构建 60fps `requestAnimationFrame` 进度与弹簧物理主循环，完整支持 `pointerdown`/`pointerup`/`pointerleave`/`pointercancel`、触控长按（`touch-none select-none`）、键盘 `Space`/`Enter` 长按以及一键「模拟长按」免手按预览触发。未满 100% 提前松手时以带阻尼速度平滑回弹归零；达到 100% 时以弹簧过冲缩放锁定进入「已确认」状态，播放 SVG 对勾描边动画并向四周绽放 12 颗翠金几何微光粒子。
  - 采用与胶囊几何精准贴合的内联 SVG 圆角 `<rect>` 描边层绘制外圈流光扫掠：利用 `pathLength='100'` 将 `strokeDashoffset` 从 100 平滑推进至 0，渲染熔融祖母绿至香槟金渐变光轨，并同步驱使一枚高亮镜面光点沿边缘前沿游走；静止待机态亦自带细腻的顶部倒角微光，令胶囊在触碰前便呈现雕塑级立体金属质感。
  - 在 `src/lib/paymentAudio.ts` 中编写零依赖 Web Audio API 音效合成器（严禁在页面初始加载时创建或恢复 `AudioContext`，仅在开启声音且发生真实用户指针/点击/键盘手势时按需实例化）：按下瞬间发出轻柔机械段落微咔声，长按蓄能期间随 0% → 100% 进度输出温和上扬的滤波谐波微鸣，提前松手时播放柔和沉稳的回落轻响，100% 验证通过时奏响清透温暖的双层翠金大九和弦确认提示音。
  - 全面遵循 `prefers-reduced-motion: reduce`：关闭待机光晕微闪与放射微粒运动，同时完整保留清晰的线性进度填充与即时的对勾确认反馈。

## 变量
- [BRAND] — 虚构私人金库或高端金融品牌名（默认值：「鎏光金库」）。展示于支付确认胶囊顶栏的精炼虚构品牌名。
- [AMOUNT] — 格式化支付金额（默认值：`¥18,600.00`）。以大号等宽数字展示于主视图与长按按钮内部的转账金额。
- [RECIPIENT] — 虚构收款方名称（默认值：「隼石建筑事务所」）。清晰展示于金额下方的虚构收款人或机构名称。
- [HOLD_DURATION] — 默认长按确认时长（秒）（默认值：`1.2`）。用户需要持续按住胶囊以完成授权的秒数（如 `1.2`）。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-hold-to-confirm-payment-pill（默认：保留；删除此行即可移除）

下方「页面与区块」中的示例文案均按默认值编写。如果你替换了变量值，请同步重写所有标题、段落、标签与画面文案，保持相近篇幅、语气与结构；布局、配色、字体与动效规范保持不变。
请将全部文案、资源路径与链接统一存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，方便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-hold-to-confirm-payment-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
