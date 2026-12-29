> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端触感拼图校验卡片

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为 [BRAND] 构建一款纯净无多余外壳的独立「移动端触感拼图校验卡片」UI 组件（纯前端交互演示控件，无真实安全网关），居中呈现于明亮的磨砂日光展台（#F5F7FA）之上。用户拖动顺滑的触感滑块手柄，将带有柔光磨砂描边的几何拼图块水平对齐到原创程序化矢量风景画（默认为 [SCENE_NAME]）的凹陷卡槽中，落位时伴随斜向高光扫过、翡翠绿「[VERIFIED_LABEL]」徽章、Web Audio 和声提示音及一键换题按钮，并在右下角 fixed bottom-4 right-4 配备紧凑的 Controls 与 Code 浮动胶囊。

- 目标受众：构建 React + TypeScript 触感滑动对齐确认组件的前端工程师、设计工程师与移动端产品团队。
- 核心目标：交付一款博物馆级、开箱即玩的几何拼图滑块校验卡，具备精准 SVG 裁切匹配、指针捕获 1:1 拖拽同步、磁吸落位与阻尼弹簧回弹物理、合成 Web Audio 反馈以及可一键复制的 TSX 代码抽屉。
- 语气与风格：宁静、利落、磨砂建筑感清晰度与精密机械触感，零营销冗余。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 和 build: { sourcemap: false }，确保所有静态资源在任意子路径正常解析且不生成 source map。
  - 在 src/main.tsx 中引入 @fontsource/plus-jakarta-sans (500, 600, 700) 和 @fontsource/jetbrains-mono (400, 500, 600)，并在 tailwind.config.ts 中映射为 sans 与 mono。
  - 将全部默认品牌变量、提示文案、4 套程序化 SVG 矢量风景配色方案以及拼图几何路径定义统一集中在 src/content.ts。
  - 在 src/lib/tactileAudio.ts 中实现纯 Web Audio API 合成器，仅在用户首次交互后惰性启用，支持显眼静音按钮，并合成轻柔滑轨刻度滴答声、未对齐轻闷回弹音以及精准落位后的清脆双音和声。
  - 将所有 CSS 关键帧动画（滑轨文字流光、通过斜向高光扫过、未对齐微震、换题旋转）严格置于 @media (prefers-reduced-motion: reduce) 保护之下。

## 变量
- [BRAND] — 虚构工作区或产品名（默认：「微光核验」）。显示在卡片小巧几何徽章旁的简短虚构产品名，严禁使用真实安全厂商名。
- [CARD_TITLE] — 校验卡片顶部标题（默认：「触感拼图校验卡片」）。显示在独立卡片顶部的凝练组件名，严禁使用受商标保护的安全验证词。
- [PROMPT_LABEL] — 滑轨闲置提示文案（默认：「向右滑动以对齐拼图块」）。居中显示在水平滑块轨道内的简短操作指引。
- [VERIFIED_LABEL] — 对齐通过确认文案（默认：「校验通过」）。落位成功后展示在翡翠绿徽章中的正向反馈短语。
- [SCENE_NAME] — 默认程序化矢量风景主题（默认：「雪岭晨光」）。拼图视口初始展示的程序化 SVG 风景画主题。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-tactile-puzzle-verify-card（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与数据；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

## 设计规范
### 色彩
- 磨砂展台画布 `#F5F7FA` — 纯净统一、零多余元素的全视口展台底色
- 陶瓷白校验卡 `#FFFFFF` — 独立悬浮校验卡片主体，配 1px 石板细边与柔和层次展台投影
- 凹陷滑轨槽 `#EDF2F7` — 内嵌式水平滑块通道与轻量状态胶囊底色
- 静谧深石板墨 `#111C2D` — 卡片主标题、滑块图标高对比墨色与代码抽屉标题
- 柔和工作区灰 `#64748B` — 次级状态提示、闲置滑轨文案与控件标签
- 对齐钴蓝高亮 `#2563EB` — 拖拽激活轨道轨迹、移动中磨砂拼图块边缘柔光与聚焦描边
- 校验翡翠绿 `#059669` — 落位成功确认徽章、成功态轨道填充与对勾描边
- 回弹珊瑚红 `#E11D48` — 未对齐瞬间的短暂红边反馈与回弹前「差一点，再试一次」轻提示

### 字体排版
- 卡片标题、滑轨提示、徽章与抽屉控件：Plus Jakarta Sans (OFL)，字重 500/600/700
- 完成耗时秒数、像素偏移遥测与 TSX 代码检视器：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：视觉绝对居中的零干扰展台构图，无页头无页脚。独立卡片宽度为 w-[min(396px,calc(100vw-32px))]，内部留白 18px，紧凑顶栏、16:9 程序化画布与 56px 高触感滑轨之间保持 14px 垂直节奏（48px 圆形手柄内嵌 4px 轨道留边）。
- 圆角：独立校验卡片 28px，内部程序化风景画框 18px，全圆角滑轨、圆形拖拽手柄与状态徽章 9999px，右下角浮动 Controls/Code 弹层 18px。
- 动效：指针捕获滑块手柄与裁切后的悬浮几何拼图块保持 1:1 水平精准同步，启用 touch-action: none 零延迟跟随。
- 动效：闲置滑轨提示文字每 2.4s 柔和扫过一道水平磨砂微光；拖拽跨越进度里程碑时触发清脆微弱的 Web Audio 机械刻度音。
- 动效：在对齐容差（默认 8px）内松手后，拼图块在 180ms 内磁吸落位并与凹槽严丝合缝，520ms 内一道斜向镜面高光扫过矢量画布，亮起带耗时读数（如「0.9s」）的翡翠绿校验徽章，并播放轻柔双音和声。
- 动效：超出容差松手时，滑轨在 240ms 内触发利落水平微震，随后通过 requestAnimationFrame 阻尼弹簧物理将手柄与拼图块顺滑弹回 x=0。
- 动效：点击换题按钮时圆形图标旋转 180deg，画布柔和切换至下一幅原创程序化 SVG 风景画并刷新凹槽坐标。所有动画严格遵循 prefers-reduced-motion: reduce。
- 视觉素材：100% 纯代码绘制的程序化 SVG 矢量插画与 Lucide 图标，零外部图片请求。内置 4 幅通透明快的多层次矢量风景（雪岭晨光、灯塔海湾、暖室植物园、北欧沙丘），通过共享 SVG 坐标系与确定性 clip-path 几何路径（经典拼图、六边卡槽、拱形榫头）确保底图与悬浮拼图块纹丝合缝。

## 页面与区块
### [BRAND] — [CARD_TITLE] (`index.html`)
1. **零干扰磨砂日光展台** — 全视口纯净磨砂日光画布（#F5F7FA），画面中仅呈现居中放置的独立「移动端触感拼图校验卡片」组件以及角落独立的 Controls/Code 浮动胶囊。严格禁止在独立卡片之外放置任何顶部导航、页面大标题、说明段落、特性清单或可见页脚。首屏渲染即以大方舒展的真实移动卡片比例光学居中，拼图块稳落左侧起点，凹陷卡槽在程序化风景中一目了然。
   布局：min-h-screen w-full overflow-x-hidden bg-[#F5F7FA] flex items-center justify-center p-4 relative，仅在卡片正后方铺设极轻的非交互日光柔晕。
   动效：沉稳安静的展台背景，无分散注意力的漂浮粒子或页面滚动条。
2. **独立触感拼图校验卡片** — 精致温润的陶瓷白卡片（w-[min(396px,calc(100vw-32px))]），由三个紧密咬合的区块构成：（1）紧凑卡片顶栏：展示 [BRAND] 小巧拼图盾几何 SVG 标识、利落标题「[CARD_TITLE]」、动态微状态胶囊（「待对齐」「对齐中…」「[VERIFIED_LABEL] · 0.9s」或「差一点，再试一次」——严禁出现任何公历日期/年份！）以及 36px 圆形换题按钮，点击切换新风景与随机卡槽坐标；（2）程序化矢量风景与拼图交互画布（响应式 16:9 SVG 视口）：展示所选原创多图层风景（默认 [SCENE_NAME]）、位于随机 (targetX, targetY) 处带内阴影深度与虚线柔光引导圈的凹陷拼图卡槽，以及裁切自同一画面并随滑块实时水平平移的柔光磨砂悬浮拼图块——对齐后严丝合缝落位，伴随斜向流光与翡翠绿校验通过徽章；（3）56px 高触感水平滑块轨道：内嵌轨道槽（#EDF2F7）、跟随手柄延伸的钴蓝至翡翠绿进度条、拖拽即柔和淡出的居中流光提示「[PROMPT_LABEL]」，以及带触感握持纹理的 48px 陶瓷拉丝圆形拖拽手柄（同时完整支持键盘 ArrowLeft/ArrowRight 与 Enter/Space 操控，通过后呈现紧凑「下一题」重玩按钮）。
   布局：w-[min(396px,calc(100vw-32px))] rounded-[28px] bg-white border border-[#E2E8F0] shadow-[0_24px_64px_-20px_rgba(15,23,42,0.12),0_4px_12px_-4px_rgba(15,23,42,0.05)] p-[18px] flex flex-col gap-[14px]。画布容器采用 aspect-[16/9] rounded-[18px] overflow-hidden relative select-none。滑块轨道采用 h-[56px] rounded-full bg-[#EDF2F7] p-1 border border-[#DCE4EE] relative overflow-hidden touch-none select-none。
   动效：滑块手柄与 SVG 拼图块 1:1 指针捕获同步、容差内磁吸落位、通过态斜向高光扫过、失手阻尼弹簧回弹及细腻 Web Audio 音效反馈。
3. **角落浮动 Controls 与 Code 工具胶囊** — 单一独立悬浮磨砂胶囊容器，严格固定在 fixed bottom-4 right-4 并必须添加 HTML 属性 data-vf-stage-chrome，确保自动缩略图与悬停录屏隐藏该工具条而真实访客可随时交互。胶囊内包含三枚紧凑按钮：（1）音效静音/开启图标按钮；（2）「Controls」开关，向上展开紧凑磨砂弹层，提供 4 套矢量风景主题切换芯片（「雪岭晨光」「灯塔海湾」「植物暖室」「北欧沙丘」）、拼图形状切换（「经典拼图」「六边卡槽」「拱形榫头」）、对齐容差滑块（4px 至 14px，默认 8px）、「自动对齐演示」与「换一题」操作按钮，并在 Controls 抽屉最底部优雅收纳单行克制的 [CREDIT] 署名；（3）「Code」开关，展开清爽代码面板展示完整自包含的 TactilePuzzleVerifyCard React + TypeScript 源码并配备一键「复制 TSX」按钮。
   布局：外层容器使用 fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 并挂载 data-vf-stage-chrome。弹层抽屉宽度限制为 min(340px, calc(100vw - 32px))、max-h-[70vh] overflow-y-auto，确保 390x844 手机端 0px 横向溢出。
   动效：打开 Controls 或 Code 面板时以 160ms 不透明度与 6px 上浮利落浮现，支持 Escape 键与点击外部关闭。

## 素材
- font: 通过 @fontsource/plus-jakarta-sans (OFL-1.1) 在 src/main.tsx 直接自托管 Plus Jakarta Sans。
- font: 通过 @fontsource/jetbrains-mono (OFL-1.1) 在 src/main.tsx 直接自托管 JetBrains Mono。
- icon: 使用 lucide-react (ISC) 图标（RotateCw、Check、SlidersHorizontal、Code2、Volume2、VolumeX、Copy、Sparkles、ArrowRight），并用纯代码手写 4 幅程序化矢量风景与确定性拼图 SVG 裁切路径。

## 禁忌事项
- 严禁在独立校验卡片之外渲染任何顶部导航、主标题、介绍段落、营销卡片或可见页脚；全屏展台画布保持纯净的 #F5F7FA。
- 严禁遗漏 fixed bottom-4 right-4 浮动 Controls/Code 容器上的 data-vf-stage-chrome 属性（且将克制的 [CREDIT] 链接严格收纳在 Controls 抽屉内）。
- 严禁在任何可见标题、文案、代码标签或徽章中出现真实安全/反爬厂商商标或受限验证品牌词——始终称之为「触感拼图校验卡片」（Tactile Puzzle Verify Card）。
- 严禁在组件外围绘制商用智能手机外壳、刘海、灵动岛或系统状态栏。
- 严禁在界面任何位置显示公历年份、完整日期或版权年份（仅允许展示如「0.9s」的对齐耗时秒数）。
- 严禁发起任何外部网络请求、外部图片链接、CDN 字体加载或真实后端安全接口调用；4 幅风景与拼图裁切全部以确定性 SVG 代码绘制，音效完全由 Web Audio API 本地合成。
- 严禁在 dist/ 中输出 source map，严禁在 390x844 移动端或 1440x900 桌面端产生横向溢出。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/mobile-tactile-puzzle-verify-card · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 授权）· 申诉移除：https://vibefather.ai/takedown
