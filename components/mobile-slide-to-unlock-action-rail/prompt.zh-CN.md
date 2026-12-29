> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端滑动确认操作条

请严格按照以下规范构建该网站组件。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与动效全部保持一致。

## 简介
一款陈列于纯黑曜石零干扰画布（#090A0E）上的移动端滑动解锁 / 滑动确认（Slide-to-Confirm）触感操作条独立 UI 组件。用户拖动烟熏玻璃材质的圆形滑块滑过流光箭头轨道，为 [BRAND] 完成高信任度的移动端交易授权：拖动过程中，明亮的翡翠绿轨道填充随进度渐进点亮并在跨越阈值时吸附触发，平滑变形为校验加载圈与动态描边对勾徽章，同时伴随 Web Audio 触感音效与一键重置按钮。

- 目标用户：为移动支付、资金转账与敏感操作授权打造高确定性确认控件的前端工程师、设计工程师与移动端产品团队。
- 核心目标：交付即开即玩、可直接复制复用的 React + TypeScript 触感滑动确认原语，内置弹簧回弹物理曲线、丝滑状态切换、Web Audio 合成音效以及贴边收纳的 Controls 与 Code 检视面板。
- 整体调性：克制、沉稳、精致工业感十足的暗黑金融科技极简美学，零营销废话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保所有资源在静态托管环境下均使用相对路径且不输出 Source Map。
  - 在 src/main.tsx 中直接引入 '@fontsource-variable/plus-jakarta-sans' 与 '@fontsource-variable/jetbrains-mono'，并在 tailwind.config.ts 中映射为 sans 与 mono 字体族。
  - 在 src/index.css 中定义方向箭头流光波纹、轨道文字高光扫过、翡翠绿光环脉冲与 SVG 对勾路径描边关键帧动画，并全部包裹在 @media (prefers-reduced-motion: reduce) 降级保护中。
  - 将默认品牌名、收款方、金额、提示文案与场景预设集中维护在 src/content.ts 中，修改变量即可一键同步整个组件。
  - 在 src/lib/hapticAudio.ts 中实现零依赖的 Web Audio API 声音合成模块：仅在首次用户手势后惰性初始化 AudioContext，实时合成细腻刻度轻响（短促滤波正弦/三角波）、阈值段落咔嗒声以及柔和的双音和声确认提示音。

## 变量
- [BRAND] — 虚构产品或支付品牌名（默认：「隼羽支付」）。简短原创的金融科技或应用名，严禁使用真实支付品牌。
- [RECIPIENT] — 收款方或目标操作对象（默认：「暮星设计工作室」）。展示在滑轨上方的商户、收款账户或受保护目标。
- [AMOUNT] — 核心交易金额或数值（默认：「¥1,680.00」）。使用等宽数字格式呈现的金额或关键数值。
- [ACTION_LABEL] — 滑轨默认引导文案（默认：「向右滑动以确认」）。显示在滑轨槽内的简短祈使提示语。
- [CONFIRMED_LABEL] — 确认完成后的状态文案（默认：「支付已确认」）。伴随动态对勾显示的简短确认文本。
- [CREDIT] — 在 Controls 抽屉底部保留一条轻量的 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/mobile-slide-to-unlock-action-rail（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按同等字数、语气和结构改写所有标题、标签与提示文案，同时严格保持布局、配色、字体与动效不变。
请将所有文案、资源路径与链接统一存放在单个内容文件（例如 `src/content.ts`）并按区块分键，方便后续在不改组件代码的前提下替换内容。

## 设计规范
### 配色
- 黑曜石画布背景 `#090A0E` — 纯色全屏展示舞台背景
- 烟熏玻璃卡片底面 `#12151E` — 居中独立确认卡片主体，带细腻半透明层次
- 滑轨内凹槽面 `#0D1017` — 滑动轨道的内凹通道，配 1px 镜面内描边
- 发光翡翠绿主色 `#10B981` — 渐进拖动填充、校验旋转圆环与已确认徽章核心色
- 薄荷高光点缀 `#34D399` — 阈值边缘光晕、高亮箭头发光与对勾描边
- 莹白主字色 `#F4F6FB` — 主金额数字与滑块图标的高对比度前景
- 静谧岩灰辅字 `#8B93A7` — 次要收款方元信息、辅助标注与待机状态箭头

### 字体
- 界面展示与标签：Plus Jakarta Sans (OFL)，字重 500/600/700
- 等宽数字与代码检视：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：零外围装饰元素的居中工作室构图。独立确认卡片宽度为 w-[min(368px,calc(100vw-32px))]，卡片内边距 20px，紧凑交易摘要区与 68px 高滑动轨道之间保持 16px 垂直间距，轨道内部为 56px 圆形滑块预留 6px 凹槽边距。
- 圆角：外层确认卡片 28px，滑动轨道与圆形滑块 9999px 全胶囊圆角，内部状态标签与 Controls/Code 浮层抽屉 14px。
- 动效：待机状态下，3 枚向右方向箭头每 2.2s 从左至右形成错峰透明度的级联流光扫过效果。
- 动效：基于 Pointer Capture 的圆形滑块在 touch-action: none 下 1:1 跟随水平位移，并随拖动进度（0 至 1）实时线性放大翡翠绿轨道填充宽度与边框亮度。
- 动效：若用户在低于确认阈值（默认 86%）处提前松手，滑块采用基于 requestAnimationFrame 的阻尼弹簧物理模拟（刚度 260、阻尼 24）丝滑回弹至 0，绝不使用僵硬的线性过渡。
- 动效：滑块越过阈值瞬间触发轻微缩放段落反馈（1.0 -> 1.06 -> 1.0）与清脆 Web Audio 咔嗒声；在阈值以上松手后立即吸附至 100%，平滑切换为 780ms 校验加载圆环，随后描边绘制翡翠绿对勾并扩散出一圈柔和的径向光环脉冲。
- 动效：当系统开启 prefers-reduced-motion: reduce 时，所有持续流光、弹簧回弹与光环脉冲均降级为干脆利落的瞬时状态切换。
- 视觉元素：零位图照片与外部图片资源，全部以纯代码绘制：为 [BRAND] 定制几何 SVG 徽标、层级方向箭头 SVG、旋转校验圆弧与路径描边对勾 SVG、精细 CSS 镜面边框，以及仅聚焦于卡片正后方的克制黑曜石径向微光。

## 页面与区块
### [BRAND] — 移动端滑动确认操作条（`index.html`）
1. **零干扰黑曜石展示舞台** — 全屏纯黑曜石色展示背景（#090A0E），舞台内仅呈现居中的独立「移动端滑动确认操作条」组件与右下角分离式悬浮控制胶囊。不放置任何页面顶部导航栏、营销大标题、说明段落、特性徽章或外露页脚。首屏渲染即在光学居中位置以舒展真实的移动端卡片比例展示组件待机就绪态。
   布局：min-h-screen w-full overflow-x-hidden bg-[#090A0E] flex items-center justify-center p-4 relative，卡片正后方叠加一层不阻挡交互的柔和翡翠灰径向环境光晕。
   动效：静态纯净舞台背景，无多余悬浮粒子或滚动花哨效果；背景微弱翡翠光晕强度随滑块拖动进度柔和联动（透明度 0.06 至 0.16）。
2. **独立滑动确认卡片与触感滑轨** — 一枚如精密硬件般精致的烟熏玻璃确认卡片，紧凑整合两大核心模块：(1) 顶部极简交易摘要条：展示 [BRAND] 小巧几何 SVG 徽标、[RECIPIENT] 收款方名称与认证微圆点，右侧以等宽数字展示 [AMOUNT]（默认「¥1,680.00」）以及实时微状态标签（「待确认」「松手即授权」「校验中」「已授权 · 编号 #KS-8942」——严禁出现任何日期或年份）；(2) 居中主角 68px 高度胶囊式滑动确认轨道。内凹轨道中央排布带扫光高亮的提示文案「[ACTION_LABEL]」与三枚向右流光箭头，左侧紧随滑块铺展渐进发光翡翠绿渐变填充，最左侧为 56px 拉丝深色玻璃圆形滑块与锐利右箭头图标。拖过阈值（默认 86%）后轨道翡翠边框点亮且提示文字切换为「松手即授权」；松手后进入 780ms 校验旋转圆环，随后切换至翡翠绿已确认状态，展示动态 SVG 对勾、「[CONFIRMED_LABEL]」，并在轨道正下方滑出轻巧的内联「重置」胶囊按钮供反复体验。完整键盘无障碍支持：聚焦滑块后按住 ArrowRight 或按下 Enter/Space 同样可顺滑触发确认。
   布局：w-[min(368px,calc(100vw-32px))] rounded-[28px] bg-[#12151E]/95 border border-white/10 shadow-[0_28px_80px_-24px_rgba(0,0,0,0.85),inset_0_1px_0_rgba(255,255,255,0.08)] p-5 flex flex-col gap-4。轨道为 relative h-[68px] w-full rounded-full bg-[#0D1017] p-[6px] border border-white/[0.08] overflow-hidden select-none touch-none。确认态内联重置胶囊在专属紧凑槽位平滑展开，在 390px 宽度下保持零水平溢出。
   动效：Pointer Capture 1:1 水平跟手拖动、渐进翡翠填充与边框发光、轨道文字随滑块推进淡出、未达阈值阻尼弹簧回弹、阈值缩放段落反馈、加载圆环至 SVG 对勾描边变形，以及在 25%、50%、75% 触发柔和 Web Audio 刻度轻响、86% 阈值触发段落咔嗒声并在完成时奏响温暖双音和声。
3. **右下角悬浮 Controls 与 Code 面板** — 固定定位在 fixed bottom-4 right-4 的单一悬浮胶囊外容器，必须附带 data-vf-stage-chrome 属性，确保自动封面截图与悬停视频录制时自动隐藏，同时在线实时演示保持 100% 可交互。胶囊内置 3 个紧凑按钮：(1) 音效静音/开启切换图标按钮；(2)「Controls」按钮，点击后在胶囊上方展开磨砂黑曜石紧凑浮层，内置场景预设切换（「即时支付」「金库解锁」「大额汇款」）、主题色块切换（「翡翠绿」「青蓝」「琥珀」）、确认阈值滑块（70% 至 95%，默认 86%）、弹簧手感切换（「干脆」/「丝滑」）、快捷「模拟滑动」与「重置滑轨」按钮，并将低调的 [CREDIT] 署名行收纳在 Controls 抽屉最底部；(3)「Code」按钮，点击打开精致的代码检视浮层，展示独立完整的 SlideActionRail 组件 React + TypeScript 源码与一键「复制 TSX」按钮。
   布局：外层容器采用 fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 且挂有 data-vf-stage-chrome。浮层抽屉宽度限制为 min(340px, calc(100vw - 32px)) 且 max-h-[70vh] overflow-y-auto，确保 390x844 移动端零水平溢出。
   动效：打开 Controls 或 Code 面板时以 160ms 透明度与 6px 上浮动画俐落弹出，支持按 Escape 键或点击外部区域关闭。

## 素材
- 字体：通过 @fontsource-variable/plus-jakarta-sans (OFL-1.1) 在 src/main.tsx 中本地自托管引入 Plus Jakarta Sans。
- 字体：通过 @fontsource-variable/jetbrains-mono (OFL-1.1) 在 src/main.tsx 中本地自托管引入 JetBrains Mono。
- 图标：使用 lucide-react (ISC) 图标（Volume2、VolumeX、SlidersHorizontal、Code2、RotateCcw、Copy、Check、ArrowRight、ShieldCheck），以及手写精细 SVG 方向箭头、加载圆弧与对勾描边路径。

## 禁忌事项
- 严禁在独立组件之外添加任何页面导航栏、顶部大标题、说明段落、特性列表或外露页脚；展示背景必须保持纯净 #090A0E 黑曜石色。
- 严禁遗漏 fixed bottom-4 right-4 悬浮 Controls/Code 外容器（含内部浮层抽屉及抽屉底部的 [CREDIT] 链接）上的 data-vf-stage-chrome 属性。
- 严禁在组件外绘制假手机边框、刘海屏、状态栏或任何商业硬件外观轮廓。
- 严禁提及任何真实支付网络、银行、移动操作系统或第三方商业品牌名称。
- 严禁在前端界面或交易元信息中显示任何公历日期、月份、时间戳或年份。
- 严禁发起任何外部网络请求、CDN 字体加载、外链音频拉取或后端 API 请求；所有音效必须在用户手势触发后通过 Web Audio API 本地合成。
- 严禁在 dist/ 中输出 Source Map 或使用 /assets/ 绝对路径；保持 vite base 为 './'，确保 390x844 移动端零水平溢出且控制台零报错。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/mobile-slide-to-unlock-action-rail · CC BY-NC 4.0（非商用免费；商业使用需 VibeFather Pro 授权） · 侵权与下架申诉：https://vibefather.ai/takedown
