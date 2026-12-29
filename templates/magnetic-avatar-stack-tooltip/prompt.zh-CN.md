> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 磁吸头像堆叠悬浮卡片

请严格按照以下规范构建此页面。将文中的 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程约束保持不变。

## 简介
这是一个纯白极简展台风格的独立原子 UI 组件工作室，在全屏 100dvh 纯白画布（`#FFFFFF`）中央呈现一套供 [BRAND] 使用的雕塑感 5 人重叠头像堆叠组件：鼠标悬停或键盘聚焦时触发物理弹簧扇形展开与磁吸抬升效果；内置带径向棚拍光泽的原创几何 SVG 肖像（零真实照片与外部图片链接）；顶部滑出随水平移动速度动态倾斜的瓷白磨砂玻璃资料悬浮卡，集成在线呼吸脉冲与可交互的 [PING_VERB] 微动作；右下角仅保留一枚默认收起的半透明悬浮胶囊，点开后可呼出统一控制面板（4 套材质表面、实时弹簧参数滑块、手势解锁 Web Audio 音效开关）与一键复制独立 TSX 代码的侧边抽屉。

- 目标受众：需要即插即用、零照片依赖、具备物理弹簧手感和可复制 React 19 + Tailwind CSS 4 源码的多人在线协作头像组件的 [AUDIENCE]。
- 核心目标：首屏即呈现画廊级纯净纯白展台，不放置顶部导航栏、常驻控制面板或页脚，让单一雕塑感头像堆叠占据约 60% 的视觉主导焦距，使访问者第一时间直观感受弹簧扇形展开、速度倾斜玻璃卡片与轻拍波纹反馈，随后按需展开调参或一键复制自包含 TSX 代码。
- 设计气质：画廊般纯粹、触感细腻、瓷白通透且具物理分量——如同置于日光画室白纸上的精密建筑器物。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态产物至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`@tailwindcss/vite` 插件以及 `build.sourcemap: false`，确保所有静态资源使用相对路径解析且不生成 source map。
  - 在 `src/main.tsx` 中导入本地自托管的 `@fontsource/plus-jakarta-sans`（字重 500、600、700）、`@fontsource/inter`（字重 400、500、600）和 `@fontsource/jetbrains-mono`（字重 400、500）；严禁在 `index.html` 中添加任何外部字体 CDN 链接。
  - 将项目组织为至少 17 个职责清晰的模块化 TypeScript 与 CSS 文件：`src/content.ts`、`src/types/avatar.ts`、`src/lib/finishes.ts`、`src/lib/springPhysics.ts`、`src/lib/portraitData.ts`、`src/lib/soundEngine.ts`、`src/lib/codeHighlight.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/hooks/useSpringFan.ts`、`src/components/GeometricPortrait.tsx`、`src/components/PorcelainTooltipCard.tsx`、`src/components/MagneticAvatarStack.tsx`、`src/components/FloatingCornerPill.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx` 和 `src/index.css`。
  - 将 `src/components/MagneticAvatarStack.tsx`（及其纯组件依赖 `GeometricPortrait.tsx`、`PorcelainTooltipCard.tsx`，或在 `exportTsx.ts` 中整合为干净单文件）与演示外壳（`FloatingCornerPill`、`ControlsPopover`、`CodeDrawer`）实现 100% 隔离，确保开发者可直接复制粘贴该独立 TSX 模块到任意 React 19 + Tailwind CSS 4 项目。
  - 在 `src/index.css` 中通过根节点的 `[data-finish]` 属性将 4 套展台材质表面（`studio-white`、`warm-alabaster`、`cool-mist`、`obsidian-studio`）全部映射为 CSS 自定义属性，实现纯色全屏画布、瓷白镂空外环、磨砂玻璃卡片底色、细描边、主文字与强调色的原子级同步切换，绝不出现重复的主题开关。
  - 在 `useSpringFan.ts` 内运行单一 `requestAnimationFrame` 阻尼胡克定律弹簧循环，逐帧计算每个头像的水平扇形位移、抬升偏移、磁吸指针牵引、悬浮卡水平 X 轴滑行位置及由水平速度衍生的倾斜角度（`-9deg` 至 `+9deg`），避免每帧触发 React 状态重渲染。
  - 在 `src/index.css` 中编写 `@media (hover: none), (pointer: coarse)` 规则，在触屏设备上自动隐藏所有键盘快捷键角标和悬停提示（`.kbd-hint`）；在移动端提供清晰的点按选中与点击画布空白处收起交互，并完整落实 `@media (prefers-reduced-motion: reduce)` 降级方案。
  - 将所有虚构团队成员资料、角色徽章、在线状态、工作区文案及默认变量统一集中在 `src/content.ts` 中，确保替换 [BRAND]、[WORKSPACE_NAME]、[PING_VERB] 或 [STATUS_SUMMARY] 时，实时预览组件与导出的 Copy TSX 源码同步更新。

## 变量
- [BRAND] — 工作室 / 团队品牌名称（默认值：「素笺工坊」）。用于页面标题、成员资料元信息及导出 TSX 头部注释的虚构设计或产品团队品牌名。
- [WORKSPACE_NAME] — 活跃工作区名称（默认值：「锻光画布」）。显示在头像堆叠下方克制在线提示中的简短协作空间名。
- [PING_VERB] — 悬浮卡微动作按钮文案（默认值：「轻拍」）。显示在倾斜资料悬浮卡内可交互微动作按钮上的单个干脆动词。
- [STATUS_SUMMARY] — 堆叠下方紧凑在线摘要（默认值：「5 位成员在线 · 锻光画布」）。位于头像堆叠正下方、概括实时团队协作状态的单行克制文案。
- [AUDIENCE] — 目标开发者受众（默认值：「前端工程师与设计系统团队」）。用于简介与组件注释中描述面向的开发者群体。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/magnetic-avatar-stack-tooltip 的小号 "Template by VibeFather" 署名链接（默认：yes；删除此行即可移除）

「页面与区块」中的示例文案按默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与描述；布局、配色、字体与动效规范保持不变。
将全部文案、资源路径与链接统一存放在单个内容文件（如 `src/content.ts`）中并按区块索引，方便后续无需改动组件代码即可替换内容。

## 设计规范
### 色彩系统
- 纯净棚拍白 `#FFFFFF` — 默认全屏 100dvh 纯白展台背景，以及头像外环利落的镂空隔断描边
- 瓷白深墨 `#0F172A` — 浅色材质下的成员姓名、激活图标与高对比度主排版色（WCAG AAA >16:1）
- 棚拍冷灰 `#64748B` — 次级角色元信息、在线摘要文案及克制的滑块标签色（在 `#FFFFFF` 上对比度 >4.6:1）
- 钴蓝聚焦强调 `#2563EB` — 核心「轻拍」交互按钮高亮、键盘聚焦外环与同心扩散波纹色
- 祖母绿在线脉冲 `#10B981` — 实时在线状态脉冲圆点与活跃成员柔和呼吸光环
- 珊瑚橘几何肖像 `#EA580C` — 暖陶土珊瑚色系，用于成员几何肖像矢量造型与次级状态点缀
- 电光靛蓝肖像 `#4F46E5` — 深邃电光靛蓝建筑感矢量色调，平衡 5 人几何肖像群组的色彩对比
- 暖雪花石膏表面 `#F6F3EC` — 备选暖调档案纸展台材质，搭配 `#1C1917` 深墨字色与 `#D97706` 赭石琥珀强调色
- 清透晨雾表面 `#EFF3F8` — 备选日光建筑雾灰展台材质，搭配 `#0F172A` 主字色与 `#0284C7` 光学天蓝强调色
- 黑曜石展台表面 `#090B0E` — 备选深色棚拍检视材质，搭配 `#F8FAFC` 高亮白字、`#141821` 磨砂玻璃悬浮卡与 `#38BDF8` 晴空强调色

### 字体排版
- 成员姓名与角色标题：Plus Jakarta Sans（OFL），字重 500/600/700
- 悬浮卡元信息与控件文案：Inter（OFL），字重 400/500/600
- 物理参数读数与 TSX 代码：JetBrains Mono（OFL），字重 400/500

### 间距、圆角与动效
- 间距系统：全屏 100dvh 单展台构图，桌面端 1440×900 下居中雕塑主体占据约 60% 的视觉主导焦距（四周留出 220px 以上纯净纯白呼吸留白）；头像圆环尺寸采用 `clamp(62px, 7.6vw, 108px)`，静止时以 -22% 交叠，悬停扇形展开时平滑增距 +18px 至 +36px；右下角悬浮胶囊距视口边缘 20px；390×844 移动端保持 12px 安全左右边距与 0px 横向溢出。
- 圆角规范：5 枚雕塑感头像圆环与右下角悬浮胶囊采用全圆角（`9999px`）；倾斜瓷白玻璃资料卡片与浮动控制面板采用 `22px` 雕塑圆角；轻拍微动作胶囊与材质色块按钮采用 `14px`；代码侧边抽屉左侧边缘采用 `16px`。
- 动效：弹簧扇形展开物理机制：阻尼胡克定律积分器（默认刚度 `stiffness 290`、阻尼 `damping 24`、质量 `mass 1`）在任意成员被悬停、聚焦或点按时，平滑驱动全部 5 枚头像对称水平分离，左右相邻头像自然让位同时保持整体视觉居中。
- 动效：磁吸抬升与指针微牵引：悬停目标头像沿 Y 轴抬升 `-14px`、缩放至 `1.12x`、层级干净跃居同级之上，并在精细指针设备上以 `0.16` 线性插值平滑跟随指针偏移（X 轴 `±7px` / Y 轴 `±4px`）。
- 动效：速度耦合倾斜瓷白玻璃悬浮卡：单个持久定位的悬浮卡容器随弹簧插值水平滑行至当前激活头像正上方，其 `rotateZ` 旋转倾角与水平滑行速度成正比（限幅 `-9deg` 至 `+9deg`），卡片内资料在 `140ms` 内无闪烁平滑过渡。
- 动效：同心轻拍波纹与微反馈：触发「轻拍」微动作时，当前头像外环向外扩散一道持续 `620ms`、线宽 `2px` 的钴蓝同心光环波纹，按钮执行 `0.94→1.0` 弹簧按压回弹、本地轻拍计数递增，并在首次用户手势后通过 Web Audio 合成清脆柔和的双谐波提示音。
- 动效：减弱动效与触屏一致体验：在 `prefers-reduced-motion: reduce` 下，弹簧过冲与速度倾斜收敛为利落的 `120ms` 透明度与描边切换；在粗指针触屏设备上，轻触头像锁定显示倾斜资料卡，轻触画布空白处收起。
- 视觉与图像风格：100% 原创代码绘制的几何 SVG 角色肖像与 CSS 光学玻璃表面——零真实照片、零图库图片、零外部图片 URL。5 位团队成员各自拥有专属多层 SVG 肖像，融合柔和径向棚拍背景渐变、受包豪斯启发的雕塑感几何头肩剪影、克制的极简眼镜或建筑领口造型、细腻圆顶玻璃高光弧线与微质感点阵光泽，确保在纯白展台上呈现出高度一致的画廊级美学质感。

## 页面与区块
### [BRAND] — 磁吸头像堆叠悬浮卡片（`index.html`）
1. **纯净棚拍白画布与雕塑感 5 人头像堆叠** — 一块沉静克制的画廊级全屏 100dvh 纯白画布（`#FFFFFF`），无顶部导航栏、无常驻展开控制条、无展开代码栏、无页脚，也不在界面中显示任何 VibeFather 文案。画面正中央呈现 [BRAND] 的 5 人重叠头像堆叠主体，对应 5 位虚构团队成员：林晚舟（设计系统，当前在线 · 原型打磨，电光靛蓝几何肖像 `#4F46E5`/`#DBEAFE`）、高桥健司（动效物理，当前在线 · 弹簧调校，陶土珊瑚肖像 `#EA580C`/`#FFEDD5`）、苏岚（核心运行时，评审中 · 渲染图谱，翠绿青瓷肖像 `#059669`/`#D1FAE5`）、德文·奥卡福（音频交互，当前在线 · 合成器调音，深紫罗兰肖像 `#7C3AED`/`#EDE9FE`）以及沈知遥（视觉质检，离开 4 分钟 · Token 巡检，玫瑰绯红肖像 `#E11D48`/`#FFE4E6`）。每枚圆形头像均配有利落的 `4px` 纯白镂空外框、`1px` 半透明高光内环、右下角克制的实时状态圆点（在线为呼吸绿点、评审中为琥珀点、离开为冷灰点）以及柔和的多层画廊接触阴影。头像堆叠正下方仅放置一行克制的在线摘要（[STATUS_SUMMARY]，附一枚微小呼吸绿点及触屏自动隐藏的悬停/聚焦微提示）。
   布局：全屏 100dvh 居中弹性容器，纯白 `#FFFFFF` 背景（随根节点 `[data-finish]` 切换）。展台在头像上方预留约 `180px` 垂直净空，确保倾斜瓷白玻璃悬浮卡在 1440×900 桌面端与 390×844 移动端均不被顶部裁切。桌面端头像直径 `104px`（静止交叠 `-24px`，悬停扇形间距平滑展宽至 `+24px`）；390px 移动端平滑缩放至 `62px` 直径（静止交叠 `-14px`，展开间距 `+6px`），确保全部 5 枚圆环与居中悬浮卡严格落在 390px 视口内，实现 0px 横向溢出。
   动效：全部 5 枚头像在首屏加载即保持完全可见，严禁使用隐藏态等待滚动触发。鼠标悬停、Tab/方向键聚焦或触屏点按任意头像时，立即激活胡克定律弹簧扇形展开与磁吸抬升，并在首次用户手势后通过 Web Audio 播放柔和的瓷质轻敲音。
2. **速度倾斜瓷白玻璃资料悬浮卡** — 悬浮于当前激活头像正上方的雕塑感瓷白磨砂玻璃卡片（`rgba(255,255,255,0.84)` 搭配 `backdrop-filter: blur(20px) saturate(160%)`、`1px` 光学高光描边、多层柔和棚拍投影与顶部细微捕光高光）。卡片内部结构精炼：顶部横向排列 44px 规格的成员专属 SVG 肖像（背衬柔和径向光泽）、Plus Jakarta Sans 600 姓名、角色胶囊徽章及带动态呼吸光点的状态副文；中段为极细发丝分割线；底部操作条左侧显示本地时区偏移或专注标签（不含任何公历日期或年份），右侧安置具备触感反馈的 [PING_VERB] 按钮（图标 + 文案，点击后在 1.8 秒内切换为「已轻拍 ✓」并递增实时轻拍计数徽章）。
   布局：锚定在头像行上方的单一持久绝对定位悬浮容器（桌面宽 `296px`，390px 移动端宽度为 `min(296px, calc(100vw - 24px))` 并自动约束在视口安全边界内），底部配有一枚精确水平追踪当前头像圆心的菱形指针尖角，并在卡片底部预留隐形指针桥接区，方便鼠标从头像平滑移入「轻拍」按钮而不误收起卡片。
   动效：通过弹簧插值平滑水平滑行追踪当前头像中心，并叠加实时速度耦合倾斜（`rotateZ` 随水平位移速率变化，受「悬浮卡倾角」滑块倍率调节，到位后柔和回正至 `0deg`）。点击「轻拍」按钮后，对应头像外环绽放 `620ms` 钴蓝同心扩散波纹并响起柔和触感提示音。
3. **右下角默认收起的精巧悬浮胶囊** — 首屏仅在右下角低调停靠一枚紧凑的半透明磨砂玻璃胶囊（高度 `38px`，严格 `<= 40px`），内含两个以 `1px` 发丝竖线分隔的精炼按钮：「控制」（`SlidersHorizontal` 图标）与「代码」（`Code2` 图标）。首屏默认完全收起，让 98% 以上的展台空间保持纯粹雕塑留白。
   布局：`fixed bottom-5 right-5 z-30 inline-flex h-[38px] items-center rounded-full` 玻璃胶囊，在浅色表面使用 `bg-white/75 backdrop-blur-xl` 与柔和投影 `shadow-[0_8px_28px_rgba(15,23,42,0.08)]`，切换至黑曜石表面时无缝自适应暗色玻璃材质。在保持高度 `<= 40px` 的同时保证舒适的点击命中区。
   动效：悬停时呈现 `160ms` 细腻描边提亮与 `0.97` 按压微沉手感；当控制浮层或代码抽屉打开时对应按钮呈现清晰激活态。
4. **浮动玻璃控制面板** — 点击右下角「控制」后在胶囊正上方展开一枚精致的悬浮磨砂玻璃浮层（首屏默认关闭）。面板包含：（1）唯一统一的 4 套材质表面切换器（纯净棚拍白 `#FFFFFF`、暖雪花石膏 `#F6F3EC`、清透晨雾 `#EFF3F8`、黑曜石展台 `#090B0E`，全站绝无重复主题开关）；（2）3 组实时物理滑块并配等宽数字读数：扇形间距（`8px–44px`，默认 `24px`）、弹簧刚度（`140–480`，默认 `290`）与悬浮卡倾角（`0x–1.8x`，默认 `1.0x`）；（3）手势解锁的 Web Audio 音效开关（开启/静音，配 `Volume2`/`VolumeX` 图标，驱动轻敲与轻拍提示音）；（4）克制的「重置默认」按钮。
   布局：`fixed bottom-[68px] right-5 z-40 w-[308px] max-w-[calc(100vw-24px)] rounded-[22px] p-4 border backdrop-blur-2xl shadow-[0_24px_60px_rgba(15,23,42,0.14)]`。按 `Escape` 键或点击外部区域均可干净收起。
   动效：以右下角为锚点的 `180ms cubic-bezier(0.22, 1, 0.36, 1)` 弹簧缩放淡入；拖动任意滑块即刻无抖动更新头像堆叠的实时物理表现。
5. **一键复制 TSX 代码侧边抽屉** — 点击右下角「代码」后滑出简洁的代码检视抽屉，展示独立组件 `MagneticAvatarStack` 完整、自包含、零 CDN 的 React 19 + Tailwind CSS 4 TSX 源码（实时同步当前弹簧刚度、扇形间距、倾角倍率、材质 Token 与 [BRAND] 成员配置）。抽屉顶部提供醒目的一键「复制 TSX」按钮（点击即切换为「已复制 TSX ✓」确认态）、「独立 TSX · 零 CDN」标签，以及纯前端轻量级语法高亮代码视图。
   布局：`fixed right-0 top-0 bottom-0 z-50 w-full max-w-[540px] flex flex-col border-l backdrop-blur-2xl`，背衬轻柔半透明遮罩层；顶部栏显示文件名 `MagneticAvatarStack.tsx`、一键复制按钮与关闭按钮，下方为可纵向滚动的等宽代码区。
   动效：右侧 `240ms` 平滑滑入配合 `180ms` 遮罩淡入；按 `Escape` 或点击遮罩流畅关闭。

## 素材
- image：100% 原创代码绘制的多层几何 SVG 角色肖像，实现于 `src/components/GeometricPortrait.tsx`，附带径向棚拍光泽渐变与建筑几何造型——零外部照片、零图库 URL、零位图文件下载。
- icon：通过 npm 本地安装的 `lucide-react`（ISC 协议），用于精简界面图标（`SlidersHorizontal`、`Code2`、`BellRing`、`Check`、`Copy`、`X`、`Volume2`、`VolumeX`、`RotateCcw`）。
- font：通过 `@fontsource/plus-jakarta-sans`（OFL-1.1）、`@fontsource/inter`（OFL-1.1）与 `@fontsource/jetbrains-mono`（OFL-1.1）在 `src/main.tsx` 中本地自托管加载；零外部字体 CDN 链接。

## 禁忌事项
- 严禁在展台上渲染任何全宽顶部导航栏、工作室顶栏、常驻展开的多行控制/预设面板、常驻展开的代码栏或页脚。
- 严禁在页面可见 UI 的任何位置渲染「VibeFather」或「Template by VibeFather」文字、徽章或署名链接——本纯展台原子组件不渲染 [CREDIT]。
- 严禁设置重复的主题或深浅色切换按钮——全站仅在默认收起的「控制」浮层中保留唯一一套 4 材质表面切换器。
- 严禁使用任何真实人物照片、图库网站图片、Gravatar/DiceBear/Unsplash/Pexels 链接或外部图片 URL；每个头像必须完全以原创内联几何 SVG 绘制。
- 严禁在文案或数据中出现任何真实商业品牌名、真实人物姓名、高辨识度商用硬件外观轮廓，或任何公历日期与版权年份。
- 严禁加载任何外部 CDN 样式表、脚本、统计埋点或远程字体；所有字体必须通过 Fontsource 自托管，并使用 Vite `base: './'` 与 `build.sourcemap: false` 打包为纯本地静态产物。
- 严禁在交互元素上使用真实外部跳转 URL；交互触发优先采用原生 `<button>`，如确需使用 `<a>` 则仅限 `href="#"`。
- 严禁在首次用户点击或键盘手势之前自动初始化或播放 Web Audio，且绝不引入外部 `.mp3` 或 `.wav` 音频文件。
- 严禁在触屏设备上展示键盘快捷键角标或纯悬停提示——必须通过 `@media (hover: none), (pointer: coarse)` 隐藏 `.kbd-hint`。
- 严禁在 390×844 移动端或 1440×900 桌面端产生任何横向溢出，也绝不可用滚动或 IntersectionObserver 将核心头像堆叠默认隐藏为透明状态。
- 严禁将演示外壳（`FloatingCornerPill`、`ControlsPopover`、`CodeDrawer`）的依赖或代码混入独立 `MagneticAvatarStack` 组件及其导出的 Copy TSX 源码中。
- 严禁包含任何后端代码、外部 API 请求、source map 或受限第三方商用 UI 套件源码。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/magnetic-avatar-stack-tooltip · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
