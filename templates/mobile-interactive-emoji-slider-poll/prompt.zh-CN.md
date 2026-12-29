> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端互动表情滑动投票组件

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为 [BRAND] 构建一款纯净零多余外壳的独立「移动端互动表情滑动投票」UI 组件（徽章「[POLL_BADGE]」，提问「[POLL_QUESTION]」，强度区间从「[LOW_LABEL]」到「[HIGH_LABEL]」，初始大众均值 [CROWD_AVG]%），居中呈现于明亮霜光白日展台（#F5F7FA）之上。用户沿绚丽渐变轨道拖拽指针捕获的定制高光矢量 SVG 表情滑块时，表情将实时随强度放大、随水平拖动速度倾斜并平滑变形；松手瞬间炸开清脆径向微星粒子、实时重算并弹性滑移大众均值标记胶囊，同时触发俏皮的手势解锁 Web Audio 气泡音效；右下角 fixed bottom-4 right-4 仅保留单一紧凑的 Controls 与 Code 浮动胶囊。

- 目标受众：移动端产品设计师、创意前端工程师以及独立应用开发者，用于在 React 与 TypeScript 中打造富有趣味的磨砂玻璃互动投票、物理驱动滑块与高愉悦度微交互。
- 核心目标：交付一款触感细腻、博物馆级的互动表情滑动投票卡片，具备参数化纯代码矢量表情（告别跨系统丑陋不一致的位图表情）、速度感应倾斜物理、绚丽渐变填充轨道、松手径向微星爆发、动态大众均值胶囊、键盘无障碍支持与可一键复制的自包含 TSX 源码。
- 语气与风格：俏皮轻盈的霜光白日光学玻璃质感：清透冷雾展台上的半透明白玻璃光泽、糖果落日渐变轨道、灵动回弹张力与轻快愉悦的交互体验。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保静态路径在任意子路径清晰解析且不生成 source map。
  - 在 src/main.tsx 中引入 @fontsource-variable/plus-jakarta-sans 与 @fontsource/jetbrains-mono (400, 500, 600, 700)，并在 tailwind.config.ts 中映射 sans/display 与 mono 字体族。
  - 将全部默认变量（[BRAND]、[POLL_BADGE]、[POLL_QUESTION]、[LOW_LABEL]、[HIGH_LABEL]、[CROWD_AVG]）、初始投票数（1428）、5 档情绪强度标签（「随缘」「有点意思」「开始上头」「超期待！」「拉满！」）、3 套纯代码手绘矢量表情包（「暖光微笑球」「炽焰小火苗」「星眸心动」），以及 3 套发光轨道渐变预设（「落日莓果」「天空鸢尾」「柑橘薄荷」）集中在 src/content.ts。
  - 在 src/components/ExpressiveFaceSvg.tsx 中纯代码手写 100% 定制的高光 SVG 互动表情，使全部 5 个强度区间（0-20%、21-40%、41-60%、61-80%、81-100%）在所有平台视觉完全一致，支持嘴角弧度连续插值、眼神星光缩放、眉角倾斜、红晕透明度与高光玻璃反光。
  - 在 src/lib/pollAudio.ts 中实现纯 Web Audio API 趣味音效合成器，仅在用户首次手势后解锁并遵循静音开关，每滑过 10% 刻度发出音高逐级上扬的轻柔马林巴轻响，松手投票时奏响轻盈和弦气泡音。
  - 实现丝滑的指针捕获水平滑块拖拽，启用 touch-action: none，按水平拖拽速度驱动 [-16deg, +16deg] 旋转倾斜并在停顿或松手时弹性回正至 0deg，松手时触发径向微星粒子爆发动画，并完整支持键盘 ARIA 滑块无障碍交互（role='slider'、aria-valuemin=0、aria-valuemax=100、aria-valuenow、ArrowLeft/ArrowRight +/-5%、Shift+Arrow +/-10%、Enter/Space 触发松手庆祝）。
  - 在微星爆发、弹性滑块缩放与大众均值滑移过渡上全面遵循 @media (prefers-reduced-motion: reduce)。

## 变量
- [BRAND] — 虚构创作者或主理人名称（默认：「晴光俱乐部」）。低调呈现在磨砂投票卡片顶栏的虚构发起方或社群名称。
- [POLL_BADGE] — 投票分类胶囊标签（默认：「社群热度投票」）。与实时参与人数并排展示在卡片顶部的简短徽章。
- [POLL_QUESTION] — 投票提问标题（默认：「今晚天台合成器演出你的期待值拉到几分？」）。以清爽两行排版呈现在玻璃卡片内的俏皮提问（严禁日期或年份）。
- [LOW_LABEL] — 左侧低强度轨道标注（默认：「佛系观望」）。位于反应轨道 0% 左端下方的简短说明。
- [HIGH_LABEL] — 右侧最高强度轨道标注（默认：「直接拉满！」）。位于反应轨道 100% 右端下方的简短说明。
- [CROWD_AVG] — 初始大众均值百分比（默认：「72」）。动态大众均值标记胶囊展示的初始社群平均分（10 至 90 的整数）。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-interactive-emoji-slider-poll（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与数据；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

## 设计规范
### 色彩
- 瓷白日光展台 `#F5F7FA` — 纯净统一、零多余元素的全视口明亮展台画布
- 霜光光学玻璃 `#FFFFFF` — 半透明白色玻璃投票卡片本体（bg-white/85 backdrop-blur-xl）、悬浮读数气泡与滑块外环
- 冷雾轨道凹槽 `#E6ECF5` — 未填充滑块内凹轨道槽与克制的未选中快捷胶囊
- 荧光莓果玫红 `#FF4D8D` — 活力滑动轨道渐变核心色、微星爆发粒子点缀与激活态表情高亮
- 炽暖落日琥珀 `#FF9F1C` — 轨道渐变右端高强度暖色锚点与庆祝火花金
- 俏皮鸢尾紫 `#7C5CFF` — 轨道渐变左中段冷色锚点、大众均值标记高亮与柔和玻璃晕光
- 晴空冰青 `#38BDF8` — 清新低强度渐变起点与利落微星青色粒子
- 深岩墨字 `#0F172A` — 高对比度投票提问标题、百分比数字读数与主图标
- 柔雾石墨灰 `#5B677D` — 次级发起方名、投票总数、两端轨道标注与抽屉辅助信息

### 字体排版
- 投票提问标题、主理人徽章、强度标签、快捷预设胶囊与抽屉控件：Plus Jakarta Sans Variable (OFL)，字重 500/600/700/800
- 等宽强度百分比气泡、大众均值读数、投票人数计数与 TSX 代码检视器：JetBrains Mono (OFL)，字重 400/500/600/700

### 布局与动效
- 间距：光学居中的零干扰明亮展台构图（`min-h-screen w-full bg-[#F5F7FA] flex items-center justify-center p-4 pb-20 sm:p-6 overflow-x-hidden`）。独立磨砂玻璃投票卡片宽度为 `w-[min(396px,calc(100vw-32px))]`，内部留白 `p-6`，滑动轨道上下预留充裕垂直空间（`pt-11 pb-8`），确保滑块放大、悬浮读数气泡、径向微星粒子与大众均值标记胶囊在 0% 至 100% 任意位置绝不裁切或碰撞，在 1440x900 桌面端与 390x844 移动端均保证 >=44px 触控面积。
- 圆角：带 1px 高光白边的 32px 霜光光学玻璃投票卡片，9999px 发光渐变轨道、圆形表情滑块、悬浮强度气泡、大众均值胶囊与角落浮动控制胶囊，18px Controls/Code 向上弹层。
- 动效：拖拽指针捕获滑块时以 60fps 丝滑更新轨道填充，高光矢量表情随强度由 1.0x（0%）动态放大至 1.28x（100%，按住时额外提升 +0.08x），并按水平拖动速度在 +/-16deg 范围内顺势倾斜，停顿或松手时弹性回正至 0deg。
- 动效：滑块每跨越 20% 强度区间，矢量 SVG 表情的眼神、眉角、腮红红晕与嘴角曲线在 5 档情绪间丝滑形变，并伴随音高递升的轻脆 Web Audio 气泡音。
- 动效：松手瞬间从滑块中心径向炸开 16 枚缤纷几何微星粒子（圆点、四角星、彩纸胶囊），在 650ms 内伴随重力衰减与透明度渐隐利落散开。
- 动效：松手后即刻触发明亮磨砂的大众均值标记胶囊沿轨道在 420ms cubic-bezier(0.34, 1.45, 0.64, 1) 内弹性滑向重算后的新社群均值，同时参与票数 +1 跳动更新。
- 动效：所有微星爆发、速度倾斜与弹性滑移均遵循 prefers-reduced-motion: reduce，降级为利落即时的视觉反馈。
- 视觉素材：100% 纯代码绘制的高光 3D 质感矢量 SVG 互动表情（含多层径向渐变、镜面高光斑、动态眉形、高强度星芒双眼与连续形变微笑路径）、程序化 SVG/DOM 微星粒子以及 lucide-react 细线图标，零外部图片与依赖系统字体的位图表情。

## 页面与区块
### [BRAND] — 互动表情滑动投票 (`index.html`)
1. **零干扰霜光白日展台** — 全视口纯净明亮展台画布（#F5F7FA），画面中仅呈现光学居中的独立「移动端互动表情滑动投票」玻璃卡片与右下角 fixed bottom-4 right-4 的单一紧凑 Controls/Code 浮动胶囊。严格禁止在独立玻璃卡片外放置任何顶部导航、页面标题、说明文字、营销徽章或可见页脚（署名严格收纳于 Controls 抽屉内）。首屏即以高辨识度的活力就绪态停驻于 78% 位置，发光多段渐变轨道、光泽表情滑块、悬浮读数气泡与大众均值标记胶囊清晰可见，开箱即可拖拽互动。
   布局：min-h-screen w-full overflow-x-hidden bg-[#F5F7FA] flex items-center justify-center p-4 pb-20 sm:p-6 relative，仅在玻璃卡片正后方铺设极柔和克制的淡鸢尾紫与玫瑰粉径向柔光。
   动效：清透静谧的霜光画廊展台，零背景杂物与多余滚动条。
2. **独立磨砂玻璃表情滑动投票卡片** — 单一富有触感的霜光白日光学玻璃卡片（`w-[min(396px,calc(100vw-32px))]`），由四个轻盈均衡的视觉带组成：（1）卡片顶栏：紧凑圆形粉彩标识与 [BRAND] 名称、清透磨砂 [POLL_BADGE] 徽章，以及实时等宽参与票数（`1,428 票`，松手投票后更新为 `1,429 票`）；（2）投票提问标题：深岩墨字（#0F172A）呈现温暖醒目的两行 [POLL_QUESTION] 文案；（3）互动渐变反应滑块舞台：拥有充裕纵向留白，完整容纳（a）紧随滑块水平移动并在卡片边界内防裁切钳制的悬浮磨砂强度气泡（`78% · 超期待！`）、（b）18px 高内凹轨道槽（#E6ECF5）与发光多段渐变填充条、（c）56px 指针捕获高光矢量 SVG 表情滑块（拖动时动态缩放、速度倾斜并跨越 5 档情绪变形，松手释放 16 枚几何微星爆发）、（d）锚定在轨道下方带尖角指示点的半透明大众均值标记胶囊（`大众均值 · 72%`），投票落地后弹性滑移至融合新均值，以及（e）两端清晰的 `[LOW_LABEL]` / `[HIGH_LABEL]` 标注；（4）快捷情绪与投票反馈底栏：一排 4 枚利落快捷强度胶囊（`20%`、`50%`、`78%`、`96%`），点击即丝滑移动滑块并触发小微星爆发；下方配一行克制状态提示（「拖动并松手即可投票」，锁定后切换为「已计入投票 · 高于均值 +6%」并附紧凑重置按钮）。
   布局：w-[min(396px,calc(100vw-32px))] rounded-[32px] bg-white/85 backdrop-blur-xl border border-white shadow-[0_28px_72px_-20px_rgba(15,23,42,0.12),0_4px_16px_-4px_rgba(124,92,255,0.08),inset_0_1px_0_rgba(255,255,255,0.95)] p-6 flex flex-col gap-5。轨道容器启用 `touch-none select-none cursor-grab active:cursor-grabbing`，确保滑块在 0% 与 100% 位置放大时绝不裁切。
   动效：60fps 指针捕获滑动配速度倾斜、5 档参数化 SVG 表情变形、松手 16 粒子微星爆发以及弹性大众均值胶囊重算滑移。
3. **角落浮动 Controls 与 Code 工具胶囊** — 单一独立磨砂玻璃浮动胶囊，严格锚定在 `fixed bottom-4 right-4` 并必须挂载 HTML 属性 `data-vf-stage-chrome`，确保自动缩略图与悬停录屏将其隐藏，同时为实时访客保留完整控制。内置三项精巧控件：（1）Web Audio 气泡音效静音/开启图标键；（2）「Controls」向上弹层，提供矢量表情包切换芯片（`暖光微笑球`、`炽焰小火苗`、`星眸心动`）、轨道渐变色板芯片（`落日莓果`、`天空鸢尾`、`柑橘薄荷`）、快捷体验键（`释放微星爆发`、`重置投票`）、大众均值显示开关，并在 Controls 抽屉底部优雅收纳单行克制的 [CREDIT] 署名链接（"Template by VibeFather"）；（3）「Code」向上弹层，展示整洁自包含的 `EmojiSliderPoll` React + TypeScript 源码并配备一键「复制 TSX」按钮与「已复制！」反馈。
   布局：外层容器采用 fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 并挂载 `data-vf-stage-chrome`。弹层限制宽度为 `min(340px, calc(100vw - 32px))` 与 `max-h-[70vh] overflow-y-auto`，在 390x844 移动端严格实现 0px 横向溢出。
   动效：展开时以 160ms 不透明度与 6px 上浮利落浮现，支持按 Escape 键或点击外部关闭。

## 素材
- font: 在 src/main.tsx 中通过 @fontsource-variable/plus-jakarta-sans (OFL-1.1) 自托管 Plus Jakarta Sans Variable。
- font: 在 src/main.tsx 中通过 @fontsource/jetbrains-mono (OFL-1.1) 自托管 JetBrains Mono。
- icon: 使用 lucide-react (ISC) 图标（Sparkles、RotateCcw、Users、SlidersHorizontal、Code2、Volume2、VolumeX、Copy、Check、Flame、Heart、Smile），并 100% 纯代码手写高光矢量 SVG 互动表情与程序化微星粒子形状。

## 禁忌事项
- 严禁在独立玻璃滑块投票卡片之外渲染任何顶部导航、主标题、说明段落、营销卡片或可见页脚；全屏展台保持纯净的 #F5F7FA。
- 严禁遗漏 `fixed bottom-4 right-4` 浮动 Controls/Code 外层容器上的 `data-vf-stage-chrome` 属性，且克制的 [CREDIT]（"Template by VibeFather"）链接必须严格收纳在 Controls 抽屉底部。
- 严禁依赖系统原生 Unicode 表情字符作为核心滑块头像（不同操作系统与无头 Linux 渲染差异巨大）；必须绘制精良的参数化矢量 SVG 表情，确保每一档都在任何设备呈现博物馆级质感。
- 严禁在组件外围绘制高辨识度商用智能手机外壳、刘海、模仿社交动态顶部进度条或真实手机系统状态栏。
- 严禁在文案、代码或注释中提及任何真实社交媒体平台、即时通讯应用或受保护表情包品牌。
- 严禁在界面任何位置显示公历年份、日期或时间戳（仅显示如 `78%`、`72%` 百分比与 `1,428 票` 等参与统计）。
- 严禁发起任何外部网络请求、CDN 字体加载、远程图片请求或外部音频下载；所有滑动气泡音均由 Web Audio API 在用户手势后纯本地合成。
- 严禁在 dist/ 中输出 source map，严禁让放大滑块、读数气泡或微星粒子在 390x844 移动端或 1440x900 桌面端产生横向溢出或边缘裁切。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/mobile-interactive-emoji-slider-poll · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 授权）· 申诉移除：https://vibefather.ai/takedown
