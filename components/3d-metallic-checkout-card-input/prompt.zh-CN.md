> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 金属质感结账卡片输入组件

请严格按照下方规范构建此独立 UI 组件页面。将其中的 [VARIABLES] 替换为你自己的内容；其余架构、视觉与动效细节保持完全一致。

## 简介
面向 [BRAND] 的纯净摄影棚舞台（Pure Studio Stage）独立 UI 组件，居中呈现于通体一致的深曜石纯色画布（#07080B）之上，不带任何常驻导航栏、顶栏、营销宣传文案、侧边栏或页脚。组件将一张立体雕塑感各向异性金属支付卡（支持指针跟随 3D 透视倾斜、定向拉丝金属高光光泽、原创激光蚀刻 SVG 芯片、Aurelia / Meridian / Solstice 三个虚构卡组织的实时识别，以及聚焦 CVV 时平滑 180 度沿 Y 轴 3D 翻转并露出拉丝香槟金磁条与高亮 CVV 视窗）直接悬浮组合在紧凑的同步结账输入托盘上方（自动 4 位分组卡号、浮雕持卡人姓名、MM/YY 有效期、带显隐切换的 CVV 及纯本地授权确认态）。内置基于用户手势触发的柔和 Web Audio 机械按键轻响与金属翻转声效，并将静音开关、金属材质控制面板与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉折叠收纳于右下角带有 data-vf-stage-chrome 属性的悬浮胶囊条中。

- 目标受众：需要即插即用高转化奢华风银行卡结账微件的前端工程师、设计工程师、独立开发者与金融科技产品团队。
- 核心目标：在纯净暗黑摄影棚舞台上以真实可复用的 UI 尺寸聚焦展示一款博物馆级 3D 金属结账卡片输入组件，首屏即预填逼真的虚构卡面数据并处于可交互活跃态，让每一次悬停倾斜、实时输入同步、卡组织切换与 180 度 CVV 翻转都兼具精密触感。
- 视觉调性：克制奢华、深邃曜石暗黑模式、精密机加工香槟金质感与克制的实体触觉工艺。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。零后端、零服务端代码、零外部 API 请求。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './'、plugins: [react(), tailwindcss()] 以及 build: { sourcemap: false, minify: 'esbuild' }。
  - 在 src/main.tsx 中本地自托管引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)，严禁任何外部 CDN 链接。
  - 按清晰模块化结构组织源码：src/content.ts、src/lib/cardNetworks.ts、src/lib/tactileAudio.ts、src/lib/codeExport.ts、src/hooks/useReducedMotion.ts、src/components/MetallicCard3D.tsx、src/components/CheckoutCardInput.tsx、src/components/NetworkMarks.tsx、src/components/StageCornerChrome.tsx、src/components/ControlsPopover.tsx、src/components/CodeDrawer.tsx、src/App.tsx、src/main.tsx 与 src/index.css。
  - 将右下角外层悬浮舞台控件容器（包含静音切换、Controls 触发器与浮层、Code 抽屉触发器与滑出抽屉）严格固定在 fixed bottom-4 right-4（距边缘 16px），并务必在该外层固定包装元素上添加精确的 HTML 属性 data-vf-stage-chrome，确保卡片缩略图与悬停预览视频自动隐藏角落控件，同时实时演示页保持 100% 可交互。
  - 在 MetallicCard3D.tsx 中使用纯 3D CSS 透视变换（transform-style: preserve-3d、perspective: 1200px，正反面均设 backface-visibility: hidden）。通过 ref 驱动的 CSS 自定义属性（--rx、--ry、--sheen-x、--sheen-y、--sheen-angle）结合 requestAnimationFrame 平滑插值，实现 60fps 丝滑指针倾斜与各向异性金属高光流转，避免 React 重渲染卡顿。
  - 在 src/lib/cardNetworks.ts 中实现虚构卡组织前缀识别：以 '4' 开头映射至 Aurelia（香槟金 #D6B676 强调色），以 '5' 开头映射至 Meridian（冷铂银 #B8C4D8 强调色），以 '6' 或 '3' 开头映射至 Solstice（暖古铜琥珀 #D48C56 强调色），其余前缀平滑回退至 Aurelia。包含 4-4-4-4 自动卡号分组、MM/YY 自动斜杠格式化及纯本地校验辅助函数。
  - 在 src/lib/tactileAudio.ts 中实现严格受用户手势门控的纯 Web Audio API 声学合成（零外部音频文件）：输入键入时合成柔和干脆的 10ms 阻尼机械按键轻响（1.9 kHz 带通噪声 + 640 Hz 微瞬态），180 度翻卡时合成顺滑的 120ms 滤波金属扫频声，切换材质/预设时发出清脆的 18ms 棘轮定位轻响，点击本地授权确认时奏出轻柔双谐波确认和弦（523 Hz + 784 Hz）。所有音效统一服从位于 data-vf-stage-chrome 角落胶囊条中的静音状态。
  - 保持 src/components/CheckoutCardInput.tsx、MetallicCard3D.tsx、NetworkMarks.tsx 与 src/lib/cardNetworks.ts 与 StageCornerChrome 完全解耦，使 Code 抽屉可输出干净、独立、零 CDN 的 shadcn/Tailwind + React TypeScript 代码片段（MetallicCheckoutCard.tsx）并支持一键复制。

## 变量
- [BRAND] — 虚构发卡机构标识（默认值：「曜石私行」）。激光蚀刻于金属卡左上角的简短虚构高端金融品牌名。
- [DEFAULT_NUMBER] — 预填 16 位虚构卡号（默认值：「4829 6104 7392 8410」）。以 4（Aurelia）、5（Meridian）或 6（Solstice）开头，使卡片首屏打开即自动命中虚构卡组织。
- [DEFAULT_HOLDER] — 预填虚构持卡人姓名（默认值：「林屿白 / LIN YUBAI」）。同步浮雕映射至金属卡正面的虚构持卡人姓名。
- [DEFAULT_EXPIRY] — 预填 MM/YY 有效期（默认值：「08/29」）。严格采用两位月份与两位未来年份的 MM/YY 格式（绝不使用四位公历年份）。
- [DEFAULT_CVV] — 预填 3 位安全码（默认值：「482」）。卡片 180 度翻转后高亮显示在背面背光凹槽视窗中的 3 位虚构 CVV。
- [PRIMARY_CTA] — 结账授权按钮文案（默认值：「确认授权 ¥1,680.00」）。位于结账输入托盘底部的金属质感确认按钮文案。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/3d-metallic-checkout-card-input 的小号「Template by VibeFather」署名链接（默认：yes；删除此行可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你替换了变量值，请同步改写所有标题、标签与卡面文案，保持同等篇幅、语气与结构；布局、配色、字体与动效严格遵循设计规范。
将全部文案、卡组织配置与示例预设集中在单一内容文件（例如 `src/content.ts`）中按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/3d-metallic-checkout-card-input?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
