> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端三步引导卡片轮播指示器

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的独立无装饰（zero-chrome）移动端三屏动态引导欢迎卡片组件，居中陈列于澄澈柔雾日光舞台（`#F5F6F8`）。支持跨三页功能介绍的水平滑动/拖拽/点击切换，内置原创动态几何 SVG 插画、变形胶囊进度点、在第三页由圆形进度环「下一步」按钮丝滑形变为全胶囊 [FINAL_CTA] 按钮的动效、庆祝完成态与柔和可选 Web Audio 轻触音效。

- 目标受众：打造亲和首次启动引导流程的消费级移动端设计师、前端产品工程师与设计系统建设者。
- 核心目标：以舒展的日光舞台比例呈现单一可复用的触感移动端引导卡片原语，兼具流畅滑屏物理、原创矢量动效、进度环按钮变形与一键代码复制。
- 语气风格：明亮通透、触感明快、亲和富有表现力、清晰克制。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 以及 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/plus-jakarta-sans` 与 `@fontsource-variable/jetbrains-mono`。
  - 将全部可配置引导文案、分屏元数据、色调方案与完成态文案集中维护在 `src/content.ts`。
  - 在 `src/components/SlideArtworks.tsx` 中构建三幅原创动态内联 SVG 几何插画。
  - 在 `src/components/OnboardingCarouselCard.tsx` 中构建独立可滑动卡片、变形胶囊圆点与进度环 CTA 按钮，在 `src/lib/sound.ts` 中独立封装可选 Web Audio 轻触音效，并在 `src/components/StageControls.tsx` 中放置悬浮 Controls/Code 胶囊。

## 变量
- [BRAND] — 应用品牌名（默认：「微澜」）。精炼展示于卡片顶条与完成态的虚构消费级应用名称。
- [SLIDE_ONE_TITLE] — 第 1 页主标题（默认：「轻触即刻捕捉灵感」）。首屏功能页的精炼 4-6 词主标题。
- [SLIDE_TWO_TITLE] — 第 2 页主标题（默认：「编排从容日常节律」）。第二屏功能页的精炼 4-6 词主标题。
- [SLIDE_THREE_TITLE] — 第 3 页主标题（默认：「跨端实时顺滑同步」）。最终功能页的精炼 4-6 词主标题。
- [FINAL_CTA] — 第 3 页主行动按钮文案（默认：「立即开启」）。圆形下一步按钮在第 3 页变形展开后显示的简短行动标签。
- [CREDIT] — 在 Controls 抽屉底部保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-onboarding-card-carousel-dots（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

## 设计规范
### 色彩
- 柔雾日光舞台 `#F5F6F8` — 纯净零装饰清爽浅色陈列舞台背景
- 瓷白卡片底面 `#FFFFFF` — 独立引导卡片机身底色，配柔和多层陈列投影
- 霜灰凹槽 `#EEF2F7` — 非激活进度点轨道、插画浅底托与次级胶囊底色
- 细霜描边 `#E2E8F0` — 1px 精密卡片边缘与细腻内部分隔线
- 钴蓝绽放 `#2563EB` — 第 1 页情绪主色、激活胶囊圆点与进度环描边
- 杏橘跃动 `#F97316` — 第 2 页暖调主色、几何色带填充与激活点高亮
- 翡翠焕活 `#10B981` — 第 3 页完成态强调色、同步星轨脉动与对勾描边
- 曜墨正文 `#0F172A` — 高对比度分屏标题、下一步/立即开启主按钮填充与锐利图标
- 岩灰次文 `#526077` — 分屏说明正文、跳过链接与轻巧等宽步骤计数

### 字体排印
- 分屏主标题、说明正文、标签胶囊与行动按钮文案：Plus Jakarta Sans Variable (OFL)，字重 400/500/600/700
- 步骤指示器（01 / 03）与代码片段抽屉：JetBrains Mono Variable (OFL)，字重 400/500/600

### 布局与动效
- 间距与布局：全视口居中弹性陈列舞台（`min-h-[100dvh]`，390px 移动端 `px-4 py-6`，1440px 桌面端 `p-8`），严格 0px 水平溢出。独立引导卡片限宽 `max-w-[392px] w-full`，内边距 22px，插画舞台高 244px，底部控制行高 60px，进度点、跳过、返回与下一步/CTA 控件触控热区均不小于 44px。
- 圆角规范：引导卡片外框 32px（`rounded-[32px]`），色调插画舞台 24px（`rounded-[24px]`），功能标签胶囊全胶囊圆角（9999px），变形进度圆点与胶囊全胶囊圆角（9999px），圆形下一步 / 立即开启 CTA 按钮全胶囊圆角（9999px），角落 Controls/Code 胶囊全胶囊圆角（9999px）。
- 动效规范：水平滑动拖拽与点击切换采用带方向感知的弹簧物理（stiffness 340、damping 30、mass 0.85），SVG 插画较文字领先 35ms 位移以营造柔和视差层次
- 动效规范：每屏原创 SVG 插画以 60fps 持续运行轻柔环境几何循环（悬浮磨砂卡片栈、律动滑动胶囊条、流动 stroke-dashoffset 同步光弧）
- 动效规范：激活态进度指示点通过 Motion 布局弹簧由 8x8px 圆点丝滑拉伸为 32x8px 对应当前分屏主色的胶囊条
- 动效规范：圆形 SVG 进度环沿 33% -> 66% -> 100% 平滑插值 `strokeDashoffset`（380ms `cubic-bezier(0.22, 1, 0.36, 1)`），随后在第 3 页将 56px 圆形按钮通过布局弹簧无缝形变为 152px 宽的 [FINAL_CTA] 胶囊按钮
- 动效规范：全部切换与环境插画循环严格遵循 `prefers-reduced-motion`，在减弱动效偏好下将连续循环切换为干脆利落的即时透明度与色彩状态
- 图像与视觉：100% 纯代码绘制的原创动态 SVG 几何编辑插画，嵌套于柔雾色调舞台中，搭配层叠半透明玻璃卡片、精密 SVG 进度环与 Lucide 矢量图标。零位图与零外部文件。

## 页面与区块
### [BRAND] — 移动端三步引导卡片轮播指示器 (`index.html`)
1. **零装饰柔雾日光陈列舞台** — 纯净清爽的 `#F5F6F8` 柔雾日光背景，绝无外层页面大标题、顶部导航栏、营销说明文字或页面页脚。仅居中陈列独立引导欢迎卡片并配精致多层柔和投影。
   布局：全视口居中 Flex 舞台（`min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6`），仅展示居中引导卡片（`max-w-[392px] w-full`，在 390x844 与 1440x900 视口均严格 0px 水平溢出）。
   动效：卡片周围柔和环境投影色温随当前分屏情绪主色轻柔呼应。
2. **卡片顶条与动态 SVG 几何插画舞台** — 卡片顶部集成紧凑信息条，展示极简 [BRAND] 几何徽标、实时等宽步骤计数（`01 / 03`）以及轻巧的「跳过」按钮（点击直达第 3 页；在第 2、3 页切换为紧凑返回箭头）。正下方是 24px 圆角柔雾色调插画框，背景微晕随分屏柔和过渡（钴蓝轻雾 -> 杏橘柔晕 -> 翡翠霜光），并渲染三幅风格各异的原创动态 SVG 几何构图：第 1 页为带微光焦点的同心悬浮捕捉卡组；第 2 页为带旋转刻度弧的交错日常节律胶囊；第 3 页为带流动光脉冲轨迹与验证盾徽的三节点同步星图。支持触控/鼠标水平拖拽滑屏与自然左右边缘阻尼。
   布局：全宽 244px 高插画框，配 1px 霜光内缘高光、`overflow-hidden rounded-[24px]`、`touch-pan-y` 指针拖拽层，跨屏切换零布局抖动。
   动效：带速度吸附的方向弹簧滑屏、新插画细腻微缩放显现与持续 60fps 柔和 SVG 矢量律动。
3. **引导文案、变形胶囊进度点与进度环 CTA** — 插画下方为锁定高度的文案区（分类标签胶囊、以 [SLIDE_ONE_TITLE] 初始化的 24px 锐利主标题以及每屏凝练的 2 行说明句；第 2、3 页对应使用 [SLIDE_TWO_TITLE] 与 [SLIDE_THREE_TITLE]）。卡片底缘锚定标志性底部控制行：左侧为 3 枚可交互变形胶囊进度点（点击任意圆点直达对应分屏，激活点平滑拉长为 32px 色调胶囊）；右侧为外圈包裹动态 SVG 进度轨道的 56px 圆形「下一步」按钮（第 1 页 33%、第 2 页 66%），进入第 3 页时平滑加宽形变为带箭头图标的全胶囊 [FINAL_CTA] 按钮。点击 [FINAL_CTA] 后在卡内丝滑展开「[BRAND] 已准备就绪」庆祝完成态，内置动态 SVG 对勾描边、轻盈几何礼花微粒与「重新体验」按钮。
   布局：锁定最小高度 118px 的文案区防止跨屏高度跳动，下方以 `flex items-center justify-between` 排布底部控件，触控热区不小于 44px 并完整支持 `ArrowLeft` / `ArrowRight` / `Enter` 键盘操作。
   动效：带错峰方向感淡入滑动的文案切换、弹簧布局点转胶囊拉伸、连续 SVG `strokeDashoffset` 进度环插值，以及圆形到胶囊 CTA 形变（可选柔和 Web Audio 轻触音）。
4. **角落悬浮 Controls & Code 工具胶囊** — 紧凑双功能悬浮胶囊（`Controls` 与 `Code`），严格固定于 `fixed bottom-4 right-4` 并添加 HTML 属性 `data-vf-stage-chrome`，确保缩略图与录屏采集时自动隐藏而在线访问者可自由测试全部状态。Controls 抽屉支持直跳第 1 页 / 第 2 页 / 第 3 页 / 完成态、切换色调主题（`Daylight Spectrum` / `Nordic Indigo` / `Warm Clay`）、开关自动轮播预览（`Off` / `Auto`）、开关 Web Audio 轻触音效（`On` / `Muted`）、从第 1 页重播引导，并在抽屉底部低调提供可选 [CREDIT] 链接（"Template by VibeFather" -> https://vibefather.ai/t/mobile-onboarding-card-carousel-dots）。Code 抽屉提供带标签页切换的干净 TSX 与 CSS 代码片段及一键复制。
   布局：外层容器严格使用 `fixed bottom-4 right-4 z-50` 与 `data-vf-stage-chrome`；向上展开日光磨砂悬浮抽屉（Controls 宽 `w-[336px]`、Code 宽 `w-[460px]`，均限宽 `max-w-[calc(100vw-32px)]`），支持 Escape 与点击外部关闭。
   动效：以右下角为原点执行 180ms 弹簧缩放与淡入展开。

## 素材
- 图标：直接从 `lucide-react` (ISC) 引入右箭头、左返回箭头、对勾、重播旋转、音量开关、参数滑块、代码、关闭与复制图标。
- 字体：通过 `@fontsource-variable/plus-jakarta-sans` (OFL-1.1) 与 `@fontsource-variable/jetbrains-mono` (OFL-1.1) 自托管并直接打包至 `dist/`。

## 禁忌事项
- 禁止在居中引导卡片外围添加任何页面大标题、顶部导航栏、英雄区说明文案、营销段落或页面页脚。
- 禁止遗漏 `fixed bottom-4 right-4` 的 Controls/Code 胶囊及其展开抽屉上的 `data-vf-stage-chrome` 属性。
- 禁止在日光陈列画布上直接放置任何 VibeFather 标识或署名；仅将可选 [CREDIT] 链接置于 Controls 抽屉底部。
- 禁止在引导卡片外围绘制虚假智能手机边框、刘海、状态栏或硬件外壳。
- 禁止在文案、注释或代码中提及任何真实移动操作系统、应用商店、效率软件或竞品品牌名称。
- 禁止在前端界面任何位置显示日历日期或年份。
- 禁止加载外部字体、位图照片、CDN 脚本、远程音频文件或调用外部网络 API——全部插画通过内联 SVG 纯代码绘制，可选轻触音通过 Web Audio API 本地合成。
- 禁止在生产构建中输出 source maps，并确保在 390x844 移动端与 1440x900 桌面端严格 0px 水平溢出。

---
— 提示词由 VibeFather 原创 · https://vibefather.ai/t/mobile-onboarding-card-carousel-dots · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 授权）· 下架申诉：https://vibefather.ai/takedown
