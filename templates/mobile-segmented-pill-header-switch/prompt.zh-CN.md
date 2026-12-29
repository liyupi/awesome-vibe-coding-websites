> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端磨砂分段胶囊顶部切换器

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的独立无装饰（zero-chrome）磨砂玻璃移动端分段胶囊顶部切换组件，居中陈列于纯净画布舞台之上。支持跨四个视图模式（[SEGMENT_LABELS]）的弹簧滑动半透明胶囊滑块、细腻的激活态图标形变、可交互未读脉冲圆点、集成式浅色磨砂/烟熏深色表面切换、可选 Web Audio 机械轻触音效，以及固定在右下角的紧凑型 Controls & Code 浮动胶囊。

- 目标受众：需要检视或直接复用高质感移动端导航原语的产品设计师、前端工程师与设计系统维护者。
- 核心目标：以舒展的陈列比例呈现单一可复用的触感 UI 组件，提供即时的交互反馈、实时弹簧参数调节与一键代码复制。
- 语气风格：利落、富有触感、精密雕琢、沉静克制、零冗余干扰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 以及 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/plus-jakarta-sans` 与 `@fontsource-variable/jetbrains-mono`。
  - 将所有可编辑变量默认值、分段元数据与预览条目集中保存在 `src/content.ts`，以便修改变量后自动同步全部文案。
  - 将 Web Audio 轻触音效合成器独立封装于 `src/lib/sound.ts`，纯使用 `AudioContext` 振荡器与滤波噪声脉冲实现，且仅在用户首次手势后解锁。
  - 将独立可复用组件清晰封装于 `src/components/SegmentedPillHeader.tsx`，并在 `src/components/StageControls.tsx` 中提供对应的干净可复制 TSX/CSS 代码片段。

## 变量
- [BRAND] — 应用品牌名（默认：「青序」）。显示在紧凑顶栏与代码片段中的原创简短工作区或应用名。
- [SEGMENT_LABELS] — 四个分段标签名称（默认：「收件, 专注, 脉动, 保险箱」）。逗号分隔的四个简短视图模式名称，用于分段胶囊切换器。
- [ACCENT_COLOR] — 主激活强调色 HEX（默认：「#2563EB」）。用于激活态图标高亮、焦点描边与交互指示徽标的清冽强调色。
- [UNREAD_BADGE_COLOR] — 未读指示圆点 HEX（默认：「#F43F5E」）。用于首个分段未读状态提醒的高饱和脉冲圆点色。
- [DEFAULT_TAB] — 默认激活分段（默认：「收件」）。必须与 SEGMENT_LABELS 中的四个标签之一完全一致。
- [CREDIT] — 在 Controls 抽屉底部保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-segmented-pill-header-switch（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

## 设计规范
### 色彩
- 瓷白舞台底 `#F5F6F8` — 日间模式下零装饰组件陈列舞台的默认纯净背景
- 光学磨砂白 `#FFFFFF` — 半透明玻璃顶栏外壳与滑动激活胶囊滑块（76%–92% 透明度配合背景虚化）
- 磨砂轨道槽 `#E9EDF4` — 滑动半透明胶囊滑块后方的微凹分段轨道底槽
- 墨岩深灰 `#0F172A` — 主激活态标签文字、锐利图标与高对比度标题
- 雾岩次灰 `#5B6578` — 非激活分段标签与柔和次级元数据
- 冰川钴蓝 `#2563EB` — 主激活态图标着色、焦点外框与交互模式徽标
- 珊瑚脉冲红 `#F43F5E` — 呼吸动画未读提醒圆点与实时关注指示器
- 烟熏曜石暗底 `#090A0E` — 组件主题切换至烟熏深色模式时的暗色玻璃舞台画布

### 字体排印
- 组件界面与分段标签：Plus Jakarta Sans Variable (OFL)，字重 500/600/700
- 代码抽屉与数值遥测：JetBrains Mono Variable (OFL)，字重 400/500

### 布局与动效
- 间距与布局：视口居中单舞台弹性布局（`min-h-[100dvh]`，390px 移动端 `p-4`，1440px 桌面端 `p-8`），零页面滚动。主组件整体限宽 `max-w-[440px] w-full`；胶囊轨道高度 52px、内边距 4px，每个分段触控高度不低于 44px，与下方紧凑上下文预览托盘保持 14px 垂直间距。
- 圆角规范：外层磨砂顶栏胶囊 28px（`rounded-[28px]`），分段轨道全胶囊圆角（9999px），滑动滑块全胶囊圆角（9999px），紧凑预览卡片 22px，角落悬浮工具胶囊全胶囊圆角（9999px）。
- 动效规范：激活胶囊滑块采用 Motion `layoutId` 弹簧过渡（默认利落档 Snappy：stiffness 460、damping 34、mass 0.78；Controls 中可切换柔滑 Silky 与清脆 Crisp 预设），落定瞬间伴随细腻的高光掠过
- 动效规范：每个分段图标切入激活态时执行 180ms 弹簧缩放与描边形变（1.0 -> 1.12 -> 1.0，伴随线宽微调与柔和内填显露）
- 动效规范：未读脉冲圆点呈柔和呼吸态（2200ms 周期内光环由 1.0 扩至 1.25），当预览条中所有未读条目被点击已读时以 200ms 弹簧收束消失
- 动效规范：表面主题切换在 260ms 内平滑过渡背景底色、玻璃着色、边框亮度与阴影层次，同时完成太阳/月亮图标形变
- 动效规范：全部动效严格遵循 `prefers-reduced-motion`，在减弱动效偏好下自动降级为干脆利落的瞬时透明度切换
- 图像与视觉：100% 纯代码绘制的玻璃拟态材质、精密多层 CSS 阴影、镜面高光边缘渐变、锐利内联/Lucide 矢量图标，以及紧凑预览托盘内的轻量 SVG 微型折线图。零位图与零外部文件。

## 页面与区块
### [BRAND] — 移动端磨砂分段胶囊顶部切换器 (`index.html`)
1. **零装饰纯净陈列舞台** — 纯净 `#F5F6F8` 实体陈列底色（切换烟熏深色模式时平滑过渡为 `#090A0E`），仅在居中组件正后方铺设一层极克制的径向光学微光晕（`#2563EB` 8% 透明度与 `#F43F5E` 6% 透明度），让磨砂背景虚化真实折射出柔和日光质感，而舞台外围始终保持纯粹干净。绝无外层导航栏、页面大标题、营销说明段落或页面页脚。
   布局：全视口居中 Flex 舞台（`min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6`），仅展示居中陈列的移动端分段胶囊顶栏组件主体，保持舒展比例（桌面端通过最大 440px 响应式宽度呈现约 1.08 倍舒展尺度，390px 移动端撑满且两侧保留 16px 呼吸边距，严格 0px 水平溢出）。
   动效：在浅色磨砂日光与烟熏深色玻璃表面之间切换时，背景底色与光学微光晕以 260ms 平滑过渡。
2. **磨砂移动端分段胶囊顶栏** — 为 [BRAND] 打造的精致悬浮移动端顶栏：上方集成紧凑工具条（左侧为克制品牌图形标志与品牌名，右侧为可交互 Web Audio 轻触音效静音/开启按钮与浅色/深色磨砂模式切换按钮），下方无缝衔接核心 4 分段胶囊切换轨道（[SEGMENT_LABELS]，默认「收件、专注、脉动、保险箱」）。每个分段配有一枚锐利矢量图标（收件托盘、星芒/目标、脉动波形、盾牌/锁具）与紧致的 13px 半粗体标签。首个分段带有动态珊瑚脉冲红（`#F43F5E`）未读圆点（带未读数量提示与圆点态），可通过点击已读条目消除或在 Controls 中重新触发。完整支持方向键（Left/Right/Home/End）与 ARIA tablist 无障碍语义。
   布局：单一悬浮磨砂玻璃胶囊（`max-w-[440px] w-full`、`backdrop-blur-2xl`、顶部高光边缘线与柔和环境悬浮阴影）。内部 4 标签分段轨道采用等宽 4 列 CSS Grid（`min-h-[46px]`、`p-1`、`rounded-full`），确保每项触控区高度超过 44px，在 390px 宽度下不换行、不溢出。
   动效：由 Motion 弹簧物理驱动的滑动半透明胶囊滑块在点击、轻触或键盘切换时即时跟随激活分段，伴随图标微形变以及音频开启时的柔和 Web Audio 合成机械轻触音（1.8kHz 带通滤波瞬态脉冲，18ms 衰减）。
3. **同步紧凑磨砂视图预览条** — 作为精致的伴随磨砂卡片贴附于顶栏胶囊下方 12px 处（同宽 440px），实时响应激活分段而不膨胀成整页应用：「收件」展示 3 条可点击的紧凑通知行（如「设计令牌已同步 · 2m」「弹簧曲线评审 · 9m」「构建校验已通过 · 24m」），点击未读行即标为已读并在全部已读后动态消除顶栏未读圆点；「专注」展示 25:00 深度专注圆环胶囊并带实时开始/暂停计时开关；「脉动」展示锐利内联 SVG 延迟折线图与 3 枚遥测芯片（`99.98% uptime`、`14ms p50`、`4 active`）；「保险箱」展示 3 条支持即时上锁/解锁切换的快捷密钥条目。全部文案随 [BRAND] 与 [SEGMENT_LABELS] 自动适配。
   布局：固定紧凑高度（约 176px）的磨砂玻璃卡片，与顶栏圆角及高光描边完全匹配，确保在桌面端与 390px 移动端切换分段时零垂直跳动。
   动效：根据分段索引方向执行方向感知水平滑入与透明度交叉淡变（180ms cubic-bezier 或弹簧，向右切则左滑，向左切则右滑）。
4. **角落悬浮 Controls & Code 工具胶囊** — 极简紧凑的悬浮双按钮胶囊（带 Sliders 图标的 `Controls` 与带 Code2 图标的 `Code`），严格固定于右下角并添加 HTML 属性 `data-vf-stage-chrome`，确保自动缩略图与录屏采集时自动隐藏而在线演示中完全可交互。Controls 抽屉包含：弹簧手感切换（Snappy / Silky / Crisp）、表面主题切换（Frosted Daylight / Smoked Glass）、未读圆点状态（Armed / Cleared）、Web Audio 轻触音效开关（On / Muted）、伴随预览条显隐开关（Shown / Pill Only），并在 Controls 抽屉底部以细分隔线承接可选的 [CREDIT] 链接（"Template by VibeFather" -> https://vibefather.ai/t/mobile-segmented-pill-header-switch）。Code 抽屉提供可复用 `SegmentedPillHeader` 组件的清晰 TSX 与 CSS 标签页代码片段及一键复制按钮。
   布局：外层容器严格使用 `fixed bottom-4 right-4 z-50` 并附带 `data-vf-stage-chrome` 属性。悬浮抽屉自胶囊上方展开（Controls 宽 `w-[340px]`、Code 宽 `w-[460px]`，均限宽 `max-w-[calc(100vw-32px)]`），采用清晰磨砂样式并支持按 Escape 或点击外部关闭。
   动效：抽屉以右下角为原点平滑展开（scale 0.96 -> 1.0，translateY 8px -> 0，180ms 弹簧）并干净卸载。

## 素材
- 图标：直接从 `lucide-react` (ISC) 引入矢量图标，用于分段图形、昼夜主题切换、音量/静音图标及 Controls/Code 工具按钮。
- 字体：通过 `@fontsource-variable/plus-jakarta-sans` (OFL-1.1) 与 `@fontsource-variable/jetbrains-mono` (OFL-1.1) 自托管并打包进 `dist/`，零外部字体请求。

## 禁忌事项
- 禁止在组件陈列舞台外围添加任何页面大标题、顶部导航栏、营销介绍段落、功能列表或可见页脚，始终保持纯净零装饰陈列舞台。
- 禁止遗漏 `fixed bottom-4 right-4` 的 Controls/Code 胶囊及其展开抽屉上的 `data-vf-stage-chrome` 属性。
- 禁止在陈列画布上直接放置任何 VibeFather 标识或署名；仅将 [CREDIT] 链接置于可收起的 Controls 抽屉内部。
- 禁止在组件外绘制虚假手机边框、刘海、状态栏时间或商业硬件外壳。
- 禁止在文案、代码注释或标签中出现任何真实品牌名、操作系统名称或竞品名称。
- 禁止在前端界面任何位置显示日历日期或年份。
- 禁止加载外部字体、CDN 脚本、远程音频文件或发起外部网络请求——所有 UI 轻触音必须由 Web Audio API 本地合成，所有字体通过 Fontsource 本地打包。
- 禁止在生产构建中输出 source maps，并确保在 390x844 移动端与 1440x900 桌面端均为 0px 水平溢出。

---
— 提示词由 VibeFather 原创 · https://vibefather.ai/t/mobile-segmented-pill-header-switch · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 授权）· 下架申诉：https://vibefather.ai/takedown
