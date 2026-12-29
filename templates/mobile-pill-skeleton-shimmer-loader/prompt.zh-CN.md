> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端丝滑流光骨架屏渐显卡片

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的独立无装饰（zero-chrome）移动端高精度流光骨架屏与内容平滑交叉渐显组件，居中陈列于清爽的磨砂日光（#F5F7FA）陈列舞台。呈现一张精致移动信息流卡片与附属动态胶囊行，支持在丝滑斜向高光扫光骨架屏与清晰真实 UI 内容之间自由切换或自动循环，采用逐槽错落透明度与微虚化渐清显影动效，内置卡片顶部 Skeleton / Auto / Content 切换与 Reload 触发器、可选 Web Audio 玻璃轻音，以及固定于 `fixed bottom-4 right-4` 的紧凑 Controls & Code 工具胶囊（含 Reload Demo 与速度调节）。

- 目标受众：打造零布局抖动（zero-CLS）流光骨架占位与触感内容渐显过渡的前端工程师、设计系统团队与移动产品设计师。
- 核心目标：以舒展平衡的视觉留白呈现单一博物馆级精度的可复用移动端流光骨架渐显卡片，在 1440x900 桌面端与 390x844 移动端均严格零布局偏移。
- 语气风格：静谧工作台清透感、磨砂日光精度、轻盈极简与丝滑光学动效。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 以及 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/plus-jakarta-sans`、`@fontsource-variable/inter` 与 `@fontsource-variable/jetbrains-mono`。
  - 将全部可配置默认值（[BRAND]、[CATEGORY_LABEL]、[CARD_HEADLINE]、[AUTHOR_NAME]、[COMPANION_TITLE]）、信息流示例文案、速度预设（0.6x / 1.0x / 1.6x）、流光样式、舞台主题及可复制 TSX/CSS 代码片段集中维护在 `src/content.ts`。
  - 在 `src/index.css` 中清晰定义 28 度斜向珠光玻璃扫光骨架关键帧与减弱动效降级样式。
  - 将纯 Web Audio API 轻柔触感点击与磨砂玻璃显影轻音合成逻辑独立封装在 `src/lib/sound.ts`，仅在用户首次手势后初始化并在静音时保持静默。
  - 在 `src/components/ShimmerFeedCard.tsx` 中构建像素级对齐的骨架到内容交叉渐显槽位，在 `src/components/StageControls.tsx` 中构建右下角悬浮 Controls & Code 胶囊（含 Reload Demo 与速度控制）。

## 变量
- [BRAND] — 虚构工作台或应用名称（默认：「织光笔记」）。细腻展示于信息流卡片顶部微型状态栏的原创静谧工作台名称。
- [CATEGORY_LABEL] — 信息流分类徽章文案（默认：「设计系统」）。填充态主信息流卡片内简洁的 1–2 词分类胶囊标签。
- [CARD_HEADLINE] — 填充态信息流卡片主标题（默认：「光学栅格令牌 v4」）。流光扫过后顺滑显影的精炼主标题。
- [AUTHOR_NAME] — 虚构作者姓名（默认：「林晚澄」）。填充态卡片中展示于几何头像徽章旁的原创作者名。
- [COMPANION_TITLE] — 附属动态胶囊行标题（默认：「组件规范巡检就绪」）。紧随主卡片之后交叉渐显的次级紧凑动态行标题。
- [CREDIT] — 在页脚（Controls 抽屉底部）保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-pill-skeleton-shimmer-loader（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

## 设计规范
### 色彩
- 日光轻雾 `#F5F7FA` — 纯净零装饰陈列画布背景，营造通透静谧的中性日光基调
- 瓷白玻璃 `#FFFFFF` — 悬浮主信息流卡片与附属动态胶囊行表面
- 冷骨骨架灰 `#E8EDF4` — 胶囊骨架基础填充色调，兼顾日间清晰层次与轻盈视觉重量
- 珠光扫光白 `#F9FBFF` — 沿骨条斜向滑过的丝滑珠光玻璃高光扫带
- 霜雾细描边 `#E2E8F0` — 1px 建筑感卡片描边、分段切换槽轮廓与细腻分隔线
- 深岩板墨 `#0F172A` — 高对比度填充态标题、激活切换标签与锐利主图标墨色
- 钴蓝聚焦 `#2563EB` — 静谧工作台主强调色，用于分类胶囊、矢量封面亮点、活跃进度细线与收藏激活态
- 薄荷就绪绿 `#10B981` — 加载完成态实时指示点与附属巡检通过徽章
- 静默岩灰 `#64748B` — 次级摘要文案、作者角色信息与未激活切换标签

### 字体排印
- 卡片标题、工作台微标题与分段切换器：Plus Jakarta Sans Variable (OFL)，字重 500/600/700
- 摘要正文、作者姓名、附属动态行文案与抽屉控件：Inter Variable (OFL)，字重 400/500/600
- 速度读数、令牌计数、阶段标签与代码片段：JetBrains Mono Variable (OFL)，字重 400/500/600

### 布局与动效
- 间距与布局：全视口居中零装饰陈列舞台（`min-h-[100dvh] w-full flex items-center justify-center px-4 py-6` 于 390px 移动端，`p-8` 于 1440px 桌面端），严格 0px 水平溢出。独立组件堆叠宽度 `w-full max-w-[396px]`，总高度紧凑克制（约 540px–590px），确保主信息流卡片与附属动态行在 1440x900 桌面端与 390x844 移动端均舒展居中且零裁切。
- 圆角规范：外层主信息流卡片 24px（`rounded-[24px]`），附属动态胶囊卡 20px（`rounded-[20px]`），矢量封面图块 16px（`rounded-[16px]`），骨架条与分类徽章全胶囊圆角（9999px），分段模式控件 12px（`rounded-[12px]`），角落 Controls/Code 胶囊全胶囊圆角（9999px）。
- 动效规范：丝滑斜向高光扫光骨架通过 GPU 加速 `transform translateX` 驱动倾斜 28 度的多段半透明珠光渐变（`#E8EDF4 -> #F9FBFF -> #E8EDF4`），使所有骨架胶囊保持同频相位联动，宛如同一束柔和光带斜掠而过
- 动效规范：默认 Auto-Cycle 自动循环模式开场即呈现流畅扫光（约 0.95s），随后通过 6 阶错落透明度与微虚化渐清显影（`opacity 0 -> 1`、`filter blur(6px) -> blur(0px)`、`translateY 4px -> 0px`，以 55ms 依次错落显影作者栏、矢量封面、主标题、双行摘要、底部互动芯片与附属动态行）平滑过渡为清晰 UI 内容，稳定停留 3.2s 后伴随底部细线阶段进度条优雅循环
- 动效规范：每一对骨架槽位与填充内容槽位均严格复用同一 CSS 网格单元格（`col-start-1 row-start-1`），确保骨架与内容切换全程严格 0px 布局抖动（CLS = 0）
- 动效规范：卡片顶部内置分段切换器（`Skeleton` / `Auto` / `Content`）采用共享布局 Motion 弹簧指示器（stiffness 520、damping 36），点击行内 Reload 按钮时刷新图标旋转 360deg 并立即重播一轮干净利落的流光渐显交叉过渡
- 动效规范：全部扫光、虚化渐清与图标旋转严格尊重 `prefers-reduced-motion`，在减弱动效偏好下退化为克制的静态透明度轻呼吸与 120ms 平滑交叉淡入淡出，无模糊滤镜抖动或位移
- 图像与视觉：100% 纯代码绘制的磨砂日光 UI 表面、GPU 加速 CSS 斜向流光骨架胶囊，以及填充态卡片内置的原创内联 SVG 光学几何艺术封面（柔和叠层半透明钴蓝/晴空光学栅格、同心透镜圆环与精密坐标刻度）。零位图照片与零外部链接。

## 页面与区块
### [BRAND] — 移动端丝滑流光骨架屏渐显卡片 (`index.html`)
1. **零装饰磨砂日光陈列舞台** — 纯净统一的磨砂日光（`#F5F7FA`）画布，仅在居中卡片栈后方铺陈极微弱的冷晴空径向氛围光晕。绝无外层页面大标题、顶部导航栏、营销说明段落、虚假手机边框或状态栏以及页面页脚。
   布局：全视口居中 Flex 画布（`min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6 sm:p-8`），仅呈现居中陈列的独立移动端流光骨架渐显组件（`w-full max-w-[396px]`，在 390x844 与 1440x900 视口严格 0px 水平溢出）。
   动效：在 Controls 抽屉切换画布主题时，背景色以 220ms 平滑过渡。
2. **卡片内置微型顶栏与模式切换器** — 紧凑顶栏自然嵌套于居中 `max-w-[396px]` 组件簇的主卡片正上方。左侧展示精炼的 [BRAND]（「织光笔记」）工作台状态微标与实时脉冲圆点（骨架扫光时显示钴灰「同步中…」，填充完成时亮起薄荷就绪绿 `#10B981`「已同步」）；中间为精致三段式胶囊切换器（`Skeleton` / `Auto` / `Content`）配弹簧滑移纯白激活滑块；右侧配备触感圆形 `Reload` 按钮（44x44px 触控热区），轻点即刻重播骨架扫光至内容显影动画。
   布局：位于主卡片正上方的水平弹性行（`items-center justify-between gap-2 mb-3`），在 390px 移动端亦紧凑不换行。
   动效：模式切换时的共享布局弹簧滑移、点击 Reload 时的 360 度弹簧旋转，以及可选细腻 Web Audio 玻璃轻击声。
3. **主信息流流光渐显卡片与附属动态胶囊行** — 两张纵向叠放的磨砂日光 `#FFFFFF` 卡片，配锐利 `1px` `#E2E8F0` 描边与轻柔日光投影，全部槽位采用严格零偏移 CSS 网格叠放（`col-start-1 row-start-1`），确保每根骨架胶囊与填充态元素像素级吻合。主卡片由 5 个错落显影槽位构成：（1）作者头部行——36px 圆形头像骨块过渡至精致字母徽章头像 + [AUTHOR_NAME]（「林晚澄」）+ 角色微标（「设计负责人」）+ 右侧柔钴蓝 [CATEGORY_LABEL]（「设计系统」）胶囊；（2）16:8 视觉封面区——大圆角斜向扫光骨块过渡至原创内联 SVG 光学栅格几何艺术画（叠层晴空与钴蓝半透明光学网线、同心透镜环与精致 `v4.2` 规范角标）；（3）主标题栏——宽胶囊骨条过渡至加粗 [CARD_HEADLINE]（「光学栅格令牌 v4」）；（4）双行摘要——100% 与 76% 错落胶囊骨条过渡至清晰双行简介（「校准间距节奏、磨砂玻璃纵深层次与光学字重平衡，赋能精致响应式移动界面。」）；（5）底部互动芯片行——3 枚胶囊骨块过渡至可点击点赞胶囊（`48`，点击实时递增轻弹）、阅读耗时芯片（`4 分钟阅读`）以及可切换钴蓝填充态的收藏胶囊按钮。主卡片下方紧接附属动态胶囊卡（`rounded-[20px]`，第 6 个错落槽位）：圆形图标骨块 + 双条细文字骨块 + 右侧胶囊骨块，平滑交叉显影为薄荷就绪绿勾选徽章、[COMPANION_TITLE]（「组件规范巡检就绪」）、简洁说明（`12 项令牌已校验`）与精致箭头。主卡片底缘内嵌一根 2px 极细阶段进度光条，顺滑呈现 Auto-Cycle 循环进度。
   布局：居中 `max-w-[396px]` 容器内的纵向弹性栈（`gap-3 w-full`）；骨架态与内容态高度像素级严格锁定，交叉过渡期间绝无纵向跳动。
   动效：加载期同频 28 度斜向珠光玻璃扫光；切换至内容时执行 6 槽位错落透明度（`0 -> 1`）+ 虚化渐清（`blur(6px) -> blur(0px)`）+ 微抬落位（`y: 4px -> 0px`）；点击 Reload 或进入循环时柔和淡回骨架扫光。
4. **角落悬浮 Controls & Code 工具胶囊** — 单一紧凑双功能悬浮胶囊（`Controls` 与 `Code`），严格固定于 `fixed bottom-4 right-4 z-50`，且在外层容器及展开抽屉统一添加强制 HTML 属性 `data-vf-stage-chrome`，确保缩略图与预览视频自动隐藏而在线访问者可自由调试。Controls 抽屉提供：醒目的 `Reload Demo` 重播按钮、`Speed` 三档速度分段控制（`0.6x Slow` / `1.0x Normal` / `1.6x Snappy`，实时缩放扫光与错落显影速度）、`Shimmer Style` 样式切换（`Diagonal Sweep` / `Soft Pulse`）、`Stage Surface` 舞台画布预设（`Daylight Mist` `#F5F7FA` / `Pure Porcelain` `#FFFFFF` / `Slate Dusk` `#0F172A`）、`Tactile Audio` 音效开关（`On` / `Muted`）、一键重置按钮，并在抽屉底部低调放置可选 [CREDIT] 署名链接（"Template by VibeFather" -> https://vibefather.ai/t/mobile-pill-skeleton-shimmer-loader）。Code 抽屉提供随当前速度与流光样式同步生成的 `TSX` 与 `CSS` 双标签代码片段及一键复制。
   布局：外层容器严格使用 `fixed bottom-4 right-4 z-50` 与 `data-vf-stage-chrome`；向上展开磨砂悬浮抽屉（Controls 宽 `w-[320px]`、Code 宽 `w-[450px]`，均限宽 `max-w-[calc(100vw-32px)]`），支持 Escape 与点击外部关闭。
   动效：以右下角为原点执行 180ms 弹簧缩放展开。

## 素材
- 图标：采用 `lucide-react` (ISC) 图标表现重载刷新箭头、收藏、点赞、勾选徽章、右箭头、音效开关、参数调节、代码、复制与关闭控件。
- 字体：通过 `@fontsource-variable/plus-jakarta-sans` (OFL-1.1)、`@fontsource-variable/inter` (OFL-1.1) 与 `@fontsource-variable/jetbrains-mono` (OFL-1.1) 自托管并直接打包至 `dist/`。

## 禁忌事项
- 禁止在居中独立流光骨架信息流卡片外围添加任何页面大标题、顶部导航栏、英雄区说明文案、营销段落或页面页脚。
- 禁止遗漏 `fixed bottom-4 right-4` 的 Controls/Code 胶囊外层容器及展开抽屉上的 `data-vf-stage-chrome` 属性。
- 禁止在 `#F5F7FA` 陈列画布上直接放置任何 VibeFather 标识或署名；仅将可选 [CREDIT] 链接置于 Controls 抽屉底部。
- 禁止在组件外围绘制虚假智能手机边框、刘海、灵动岛或移动操作系统状态栏。
- 禁止在流光骨架与填充态 UI 内容之间切换时出现任何纵向布局跳动（CLS）。
- 禁止在文案、注释或代码中提及任何真实社交应用、工作台 SaaS 产品、新闻媒体或竞品名称。
- 禁止在卡片或界面任何位置显示日历日期、年份或时钟时间戳。
- 禁止加载外部字体、图片、CDN 脚本、远程音频文件或调用后端 API——字体通过 Fontsource 本地打包，封面图使用内联 SVG 绘制，可选音效通过 Web Audio API 本地合成。
- 禁止在生产构建中输出 source maps（`build.sourcemap: false`），并确保在 390x844 移动端与 1440x900 桌面端严格 0px 水平溢出。

---
— 提示词由 VibeFather 原创 · https://vibefather.ai/t/mobile-pill-skeleton-shimmer-loader · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 授权）· 下架申诉：https://vibefather.ai/takedown
