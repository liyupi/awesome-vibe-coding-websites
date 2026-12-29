> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端形变底部标签栏

请严格按照下方规范构建该页面。用你自己的业务内容替换所有 [VARIABLES] 变量，其余视觉、布局与动效细节保持不变。

## 简介
这是一个零外围装饰的独立 UI 组件展示舞台，在纯净的磨砂日光画布（#F5F6F8）中央居中呈现 [BRAND] 移动端形变底部标签栏。这款宽度约 376px 的圆角磨砂玻璃悬浮底栏包含 4 个主导航标签（[TAB_LABELS]），配备基于真实弹簧物理的滑行激活胶囊高亮、消息标签上的呼吸脉冲未读角标、居中抬升并可旋转 45deg 扇形展开 3 个快捷新建操作（[QUICK_ACTIONS]）的「+」悬浮主球、浅色/深色底栏主题切换，以及程序化 Web Audio 机械轻触音效。所有调试控件、可复制的 TSX 源码与可选署名链接均收纳于右下角带有 `data-vf-stage-chrome` 属性的紧凑悬浮 Controls & Code 胶囊内。

- 目标受众：构建触感导航栏与精细微交互的前端开发者、设计工程师与移动 Web 创作者。
- 目标：以零外围页面干扰的博物馆级展示方式，呈现即开即交互、60fps 弹簧动力学驱动且附带可复制 React + Tailwind 源码的移动端形变底部标签栏原语。
- 语气与气质：利落、富有触感、精密工程化的磨砂日光工作室质感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 项目配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态构建产物在任意相对路径下均可正常运行且不输出 Source Map。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/plus-jakarta-sans` 与 `@fontsource/jetbrains-mono`，并在 Tailwind 的 `fontFamily` 中配置 `sans` 与 `mono` 字体栈。
  - 将全部默认文案、[BRAND]、[TAB_LABELS]、[QUICK_ACTIONS]、[ACCENT_HEX]、弹簧预设参数及代码抽屉模板源码统一集中在 `src/content.ts` 中。
  - 在 `src/lib/spring.ts` 中实现基于 `requestAnimationFrame` 的轻量阻尼谐振弹簧物理 Hook，支持多种刚度/阻尼预设（利落 Snappy、弹跳 Bouncy、丝滑 Silk），并在检测到 `prefers-reduced-motion` 时立即无延迟落位。
  - 在 `src/lib/audio.ts` 中实现程序化 Web Audio 合成引擎（仅在首次指针或键盘交互后延迟创建 `AudioContext`），合成柔和滤波机械轻触点击音、扇形展开/收起轻音及未读清除提示音，零外部音频文件。
  - 将页面 `<title>` 设为 `[BRAND] — 移动端形变底部标签栏`，并在 `index.html` 中内置极简几何内联 SVG 网站图标。

## 变量
- [BRAND] — 应用或设计系统名称（默认：「弧光」）。用于页面标题、无障碍 `aria-label` 与代码抽屉中生成的 TSX 代码片段默认属性。
- [TAB_LABELS] — 四个主导航标签名称，英文逗号分隔（默认：「首页, 发现, 消息, 我的」）。恰好 4 个简短标签，分布在居中悬浮「+」操作球两侧的第 1、2、4、5 槽位。
- [QUICK_ACTIONS] — 三个扇形快捷新建操作名称，英文逗号分隔（默认：「新建笔记, 语音备忘, 快速抓拍」）。3 个简短操作，以平衡弧形扇状展开于居中「+」悬浮球正上方。
- [ACCENT_HEX] — 主强调色 HEX 值（默认：`#2563EB`）。驱动居中悬浮主球渐变高光、激活标签图标/文字着色与弹簧滑行胶囊光晕。
- [CREDIT] — 在控件抽屉底部保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-morphing-bottom-tab-bar（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。当你替换变量值时，请按相同字数密度、语气与结构同步重写对应标题、标签与提示文案，同时保持布局、配色、字体与动效不变。
请将全部文案、配置项与链接集中存放在单一内容文件（如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可一键替换内容。

## 设计规范
### 配色
- 工作室日光画布 `#F5F6F8` — 覆盖全视口的纯净统一零外围装饰舞台背景
- 磨砂浅色底栏 `#FFFFFF` — 浅色底栏模式下的半透明磨砂玻璃胶囊（`rgba(255,255,255,0.88)` 叠加 20px 背景模糊）与扇形快捷操作胶囊填充色
- 磨砂曜石底栏 `#121622` — 切换为深色底栏模式时的半透明深色玻璃胶囊底色（`rgba(18,22,34,0.92)` 叠加 20px 背景模糊）
- 电光钴蓝 `#2563EB` — 主强调色（[ACCENT_HEX]），用于居中「+」悬浮球渐变起点、激活滑行胶囊描边与激活态标签图标及文字
- 深邃靛蓝 `#4F46E5` — 居中「+」按钮渐变终点色，营造光学宝石纵深感与镜面微光
- 信号珊瑚红 `#F43F5E` — 消息标签的动态脉冲未读计数角标，以及语音备忘扇形快捷操作的图标点缀色
- 青碧薄荷 `#0D9488` — 新建笔记扇形快捷操作的图标强调色，以及操作确认浮标的对勾高亮色
- 石板墨黑 `#0F172A` — 浅色界面高对比度主标签文字与激活态图标墨色
- 柔和石板灰 `#64748B` — 未选中标签图标、精致微标签与控件抽屉辅助说明文字

### 字体排印
- 界面展示与标签：Plus Jakarta Sans Variable (OFL)，字重 500/600/700
- 角标数字与代码片段：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：视口铺满 `100svh` 的纯净 `#F5F6F8` 画布，采用居中 Flex 布局与 16px 水平安全内边距（`px-4`），确保 376px 宽底栏在 390px 移动视口下 0px 水平溢出。底栏高度 76px，内部左右内边距 10px，5 列均衡网格（`1fr 1fr 72px 1fr 1fr`）。扇形快捷操作弧线悬浮于居中主球上方 82px 处，各胶囊间保留 12px 呼吸间距。
- 圆角：底栏外框胶囊 28px（`rounded-[28px]`），弹簧滑行高亮胶囊 20px（`rounded-[20px]`），居中「+」主球 9999px（正圆），扇形快捷操作胶囊 9999px（全胶囊），右下角 Controls & Code 悬浮条 9999px，折叠抽屉卡片 20px。
- 动效：弹簧滑行激活标签高亮胶囊通过 `ResizeObserver` 结合 `offsetLeft` / `offsetWidth` 实时测量目标槽位几何尺寸，并使用真实阻尼谐振弹簧求解器插值驱动水平位移 `x`、宽度 `w` 及高速滑行时的轻微水平弹性拉伸（默认利落 Snappy：刚度 420、阻尼 30；弹跳 Bouncy：刚度 340、阻尼 19；丝滑 Silk：刚度 240、阻尼 28）。
- 动效：居中「+」主球平滑旋转 0deg 至 45deg，按下时具备清脆触感缩放（`pointerdown` 时缩放 0.92），同时将 3 个扇形快捷新建胶囊从主球圆心以 40ms 错峰弹簧与透明度渐显展开至对称弧位（左 `-102px/-72px`、中 `0px/-96px`、右 `+102px/-72px`）。
- 动效：未读通知角标（“3”）带有持续而克制的同心珊瑚红脉冲波纹（`2.2s ease-out infinite`），用户点击消息标签时触发清脆缩放消失动画。
- 动效：浅色/深色底栏主题切换在 `260ms cubic-bezier(0.22, 1, 0.36, 1)` 内平滑过渡表面底色、细微描边与图标文字墨色。
- 动效：当系统开启 `prefers-reduced-motion: reduce` 时，所有弹簧动画与脉冲循环均退化为利落的即时状态切换。
- 视觉呈现：100% 纯代码精绘的光学磨砂玻璃质感、多层次环境柔和投影、顶部发丝级高光描边与锐利 Lucide 矢量图标。零照片、零外部位图、零手机硬件边框。

## 页面与区块
### [BRAND] — 移动端形变底部标签栏 (`index.html`)
1. **纯净工作室舞台与形变底部标签栏** — 极度纯净的零外围装饰 `#F5F6F8` 工作室画布，屏幕正中仅呈现可交互的移动端形变底部标签栏组件（无页面主标题、无顶部导航栏、无介绍段落、无手机外壳框、无画布底栏）。组件首屏直接以高辨识度招牌激活态打开：第 1 个标签（「首页」）处于钴蓝微光弹簧高亮胶囊中，第 4 个标签（「消息」）带有持续呼吸脉冲的珊瑚红未读角标（“3”），居中抬升的钴蓝-靛蓝「+」主球呈 45deg 旋转展开态，正上方平衡扇形悬浮着 3 个快捷新建胶囊（「新建笔记」配青碧 `FilePlus2` 图标、「语音备忘」配珊瑚红 `Mic` 图标、「快速抓拍」配钴蓝 `Camera` 图标）。4 个主导航槽位均采用 20px 锐利 Lucide 图标（`Home`、`Compass`、`Bell`、`User`）搭配下方 11px 中等字重微标签（[TAB_LABELS]），触控热区不小于 44px。点击任意标签，弹簧高亮胶囊即丝滑滑行并形变包裹目标槽位，选中图标轻弹回正，若扇形菜单已展开则自动收起，并在音频解锁后播放柔和的程序化机械轻触点击音；点击「消息」标签时清除未读角标，并在底栏上方克制浮现一枚 1.6s 自动消失的微提示芯片（「消息已全部已读」）。点击居中主球可配合 40ms 错峰弹簧与柔和升降调 Web Audio 轻音展开或收起 3 个扇形快捷新建胶囊。点击任意快捷新建胶囊触发触感反馈并收起扇形菜单，同时展示自动消失的轻确认提示芯片（如「已开始新建笔记」）。支持完整键盘快捷操作：数字键 1–4 切换标签、`Space` 展开/收起居中「+」扇形菜单、`D` 切换浅色/深色底栏主题、`M` 切换音效开关。
   布局：全视口 `min-h-screen w-full bg-[#F5F6F8] flex items-center justify-center px-3 sm:px-6 overflow-x-hidden`。居中舞台容器采用 `max-w-[376px] w-full pt-28 pb-6 relative flex flex-col items-center justify-center`，确保扇形展开的 3 个快捷操作胶囊（总跨度约 344px，严格收纳于 390px 移动视口内且 0px 水平溢出）与 76px 高的磨砂玻璃底栏共同构成视觉居中、比例均衡的雕塑感构图。底栏骨架采用 `grid-cols-[1fr_1fr_68px_1fr_1fr] items-center relative h-[76px] rounded-[28px] px-2.5`，底层放置 `pointer-events-none` 的绝对定位弹簧滑行胶囊，正中为向上抬升（`-translate-y-3.5`）的 54px 悬浮主球，带有一圈贴合底栏质感的表面光环与多层钴蓝环境发光阴影。
   动效：60fps `requestAnimationFrame` 阻尼弹簧驱动的激活胶囊滑行及速度关联微拉伸；3 个扇形快捷操作胶囊 40ms 错峰弧形展开与收起；居中主球 45deg 旋转与 `pointerdown` 触感压缩（`scale 0.92`）；未读角标持续珊瑚红雷达脉冲波纹；在 `prefers-reduced-motion` 下自动切为即时落位。
2. **右下角控件与代码悬浮胶囊（data-vf-stage-chrome）** — 严格固定于视口右下角（`fixed bottom-4 right-4 z-50`）的极简悬浮外围容器，必须携带 `data-vf-stage-chrome` 属性以便缩略图与预览视频自动隐藏外围控件，同时保证实时演示中 100% 可交互。胶囊内并排提供两个紧凑触发按钮：「控件（Controls）」（`SlidersHorizontal` 图标）与「代码（Code）」（`Code2` 图标），首屏默认均处于折叠关闭状态，确保画布纯净无遮挡。点开「控件」在胶囊正上方弹出磨砂浮层抽屉，内含：(1) 底栏主题分段切换（「浅色 Light」/「深色 Dark」），在保持舞台纯净的同时将底栏平滑切换于磨砂日光白与磨砂曜石黑之间；(2) 扇形菜单开关（「展开 Open」/「收起 Closed」），与居中主球状态双向同步；(3) 弹簧手感分段选择器（「利落 Snappy」/「弹跳 Bouncy」/「丝滑 Silk」），实时调整弹簧刚度与阻尼参数；(4) 未读角标快捷测试按钮（「+1 未读」与「重置为 3」）；(5) 强调色快捷色板（`#2563EB` 电光钴蓝、`#0D9488` 青碧薄荷、`#7C3AED` 鸢尾紫、`#EA580C` 信号琥珀橙）；(6) Web Audio 音效开关（「音效开启」/「已静音」）配动态音量图标；(7) 控件抽屉最底部由一条极细分隔线隔开的克制可选 [CREDIT] 链接（"Template by VibeFather" → https://vibefather.ai/t/mobile-morphing-bottom-tab-bar）。点开「代码」弹出深色半透明等宽代码抽屉，内附可用的「复制 TSX」按钮（含已复制对勾反馈），实时输出反映当前 [BRAND]、标签文案、强调色与主题模式的独立 React + Tailwind TSX 源码。
   布局：外层固定定位容器位于 `fixed bottom-4 right-4 z-50` 并标注 `data-vf-stage-chrome`。紧凑水平磨砂悬浮胶囊高 40px、`rounded-full`、`px-1.5`、带柔和投影与 1px 细描边。弹出抽屉锚定于胶囊正上方（`absolute bottom-12 right-0`），响应宽度分别为控件抽屉 `w-[min(328px,calc(100vw-32px))]` 与代码抽屉 `w-[min(460px,calc(100vw-32px))]`，最大高度 `max-h-[72vh] overflow-y-auto`，确保 390px 移动端宽度下 0px 水平溢出。点击外部空白或按 `Escape` 键即可干净收起当前抽屉。
   动效：抽屉以右下角为缩放锚点（`origin-bottom-right`），在 180ms 内平滑完成缩放（0.96 → 1）、位移（`translateY` 6px → 0）与透明度过渡。

## 素材
- icon：通过 npm 本地安装并打包的 `lucide-react` (ISC) 图标：`Home`、`Compass`、`Bell`、`User`、`Plus`、`FilePlus2`、`Mic`、`Camera`、`SlidersHorizontal`、`Code2`、`Volume2`、`VolumeX`、`Sun`、`Moon`、`Check`、`Copy`、`X`、`RotateCcw`
- font：通过 npm 本地安装并在 `src/main.tsx` 直接引入的 `@fontsource-variable/plus-jakarta-sans` (OFL-1.1) 与 `@fontsource/jetbrains-mono` (OFL-1.1)；零远程字体外链

## 禁忌事项
- 严禁在右下角紧凑 `data-vf-stage-chrome` 悬浮胶囊及折叠控件抽屉之外添加任何页面顶栏、大标题、营销说明段落、常驻侧边栏、面包屑或画布页脚。
- 严禁绘制仿真手机边框、硬件外壳、灵动岛、状态栏时间、电量图标，或出现任何专有移动操作系统品牌名称与商业硬件标识。
- 必须将悬浮 Controls & Code 胶囊严格置于 `fixed bottom-4 right-4`，并在其最外层容器上精确标注 `data-vf-stage-chrome` 属性，且首屏加载时两个抽屉均默认保持关闭。
- 可选的 [CREDIT] 署名链接必须严格放在折叠控件抽屉最底部（处于 `data-vf-stage-chrome` 容器内部），绝不直接暴露在工作室舞台画布上。
- 严禁包含后端服务、外部 API、CDN 脚本或样式表、远程字体链接与外部音频文件；全部轻触点击与提示音效均须在首次用户手势后通过 Web Audio API 本地程序化合成。
- 严禁在界面可见文案或展示给用户的代码注释中出现任何公历日期或年份。
- 严禁在文案、代码或元数据中出现任何竞品名称或提及。
- 生产构建禁止生成 Source Map（`build.sourcemap: false`），且必须配置相对资源路径（`base: './'`）。
- 必须确保 1440×900 桌面端与 390×844 移动端视口均严格实现 0px 水平溢出，且全部组件元素在首屏立即可见，不依赖 `IntersectionObserver` 触发显隐。
- 所有弹簧动画、扇形展开动效与未读角标脉冲均须严格遵守 `prefers-reduced-motion` 系统偏好。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-morphing-bottom-tab-bar · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
