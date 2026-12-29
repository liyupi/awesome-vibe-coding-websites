> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端弹性拨动开关组件包

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的独立零装饰（zero-chrome）移动端弹性拨动开关组件包，在纯净明亮的工作室画布（#F5F7FA）中央呈现一张精致磨砂玻璃移动端设置卡片，用于展示 [CARD_TITLE]（[DEVICE_LABEL]）。卡片内以真实产品偏好文案呈现四款触感鲜明的弹簧物理开关——折射液态玻璃胶囊开关、精密机械定位轨开关、日/月 SVG 图标形变开关以及异步加载旋转确认开关——配合细微的 Web Audio 合成拨动声效，并在 `fixed bottom-4 right-4` 严格固定唯一紧凑的 Controls & Code 悬浮工具胶囊（标注 `data-vf-stage-chrome`）。

- 目标受众：打造触感磨砂玻璃开关与微交互体验的移动端产品设计师、前端交互工程师与设计系统建设者。
- 核心目标：以真实可复用的移动端组件比例，居中呈现单一博物馆级磨砂日光开关组件包卡片，加载即处于高对比混合激活态，零外围页面杂质并支持一键复制干净的 TSX/CSS 代码片段。
- 语气风格：折射磨砂玻璃质感、日光建筑极简、精密机械触感、灵动弹性弹簧物理与轻盈克制的微交互声学工艺。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/plus-jakarta-sans`、`@fontsource-variable/inter` 与 `@fontsource-variable/jetbrains-mono`，并在 `tailwind.config.ts` 中完成字体映射。
  - 在 `src/content.ts` 中集中维护全部可配置默认值（[BRAND]、[CARD_TITLE]、[DEVICE_LABEL]、[SYNC_STATUS]）、4 组偏好设置行定义、弹簧物理预设（利落 Crisp、弹跳 Bouncy、沉稳 Weighted）、强调色调预设以及干净可复制的 TSX 与 CSS 代码片段。
  - 在 `src/lib/hapticAudio.ts` 中实现零依赖 Web Audio API 触感声效合成器（轻柔液态气泡音、清脆机械定位咔嗒声、温润日夜轻鸣以及细腻的异步确认提示音；严格在首次指针或键盘交互后延迟初始化，并受静音状态控制）。
  - 在 `src/components/switches/` 中分别构建 4 款触感开关组件（`LiquidGlassSwitch.tsx`、`MechanicalDetentSwitch.tsx`、`SunMoonMorphSwitch.tsx`、`AsyncSpinnerSwitch.tsx`），于 `src/components/ToggleSwitchCard.tsx` 中组合呈现，并在 `src/components/StageControls.tsx` 中独立封装右下角悬浮 Controls & Code 工具栏（严格标注 `data-vf-stage-chrome`）。

## 变量
- [BRAND] — 虚构智能环境伴侣应用品牌（默认：「露玛家居」）。以极简几何徽标低调展示在卡片顶栏的虚构智能家居伴侣品牌。
- [CARD_TITLE] — 移动端设置卡片标题（默认：「空间偏好设置」）。居中移动端偏好设置卡片的主标题。
- [DEVICE_LABEL] — 当前设备副标题（默认：「桌面传感器 · 客厅」）。显示在卡片标题下方的简短虚构设备或空间副标。
- [SYNC_STATUS] — 异步开关初始状态文案（默认：「云端同步就绪」）。显示在异步加载旋转开关行下的简短状态说明。
- [CREDIT] — 在页脚（Controls 抽屉底部）保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-elastic-toggle-switch-pack（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

## 设计规范
### 色彩
- 工作室日光底 `#F5F7FA` — 纯净明亮的零装饰工作室画布，让磨砂玻璃设置卡片从容悬浮
- 磨砂瓷白卡面 `#FFFFFF` — 半透明抬升设置卡片表面（`rgba(255,255,255,0.84)` 配 `backdrop-blur-xl`）与顶部内折射高光倒角
- 玻璃细钢描边 `#E2E8F0` — 利落 1px 磨砂卡片外轮廓、行间发丝分隔线与机械轨内凹边框
- 微凹开关底槽 `#E9EEF5` — 未激活开关轨底色、精工定位槽凹陷面与柔和静音胶囊底色
- 曜墨石板字 `#0F172A` — 核心偏好标题、卡片主标、机械滑块内核与 WCAG AAA 高对比文字
- 静谧石板灰 `#64748B` — 行副标题、设备区域说明、异步状态读数与未激活标签
- 液态光学钴蓝 `#2563EB` — 折射液态玻璃胶囊激活态发光填充、通透高光渐变与主焦点环
- 日光琥珀金 `#F59E0B` — 日/月形变开关日光态轨道暖辉与放射状太阳核心图标填充
- 暮色深靛蓝 `#312E81` — 日/月形变开关月夜态深空底轨，点缀细腻闪烁星点
- 同步校验翡翠绿 `#10B981` — 异步加载旋转开关确认激活态及机械继电器状态指示灯

### 字体排印
- 卡片标题、偏好行名称与抽屉标题：Plus Jakarta Sans Variable (OFL)，字重 500/600/700
- 偏好副标题、异步状态辅助说明与舞台控件：Inter Variable (OFL)，字重 400/500/600
- 激活计数徽章、延迟数值读数与 TSX/CSS 代码片段：JetBrains Mono Variable (OFL)，字重 400/500/600

### 布局与动效
- 间距与布局：全视口居中零装饰明亮工作室舞台（390px 移动端为 `min-h-[100dvh] w-full flex items-center justify-center px-4 py-6`，1440px 桌面端为 `p-8`），严格 0px 水平溢出。独立磨砂设置卡片限宽 `w-full max-w-[396px]`，配 20px 外内边距，内含 4 行高度均不小于 64px 的均衡偏好设置行，以 1px 发丝线分隔，每个开关与顶栏静音按钮均确保不小于 44px 无障碍触控热区。
- 圆角规范：设置卡片 28px（`rounded-[28px]`），液态玻璃与异步开关轨为全胶囊圆角（9999px），机械定位轨为 12px 精工胶囊（`rounded-[12px]`）配 9px 滑块倒角，日/月胶囊全圆角（9999px），声效胶囊全圆角（9999px），右下角 Controls/Code 胶囊全圆角（9999px）。
- 动效规范：按住任意开关时，滑块沿行进方向弹性拉伸 +5px，松手后以物理 Motion 弹簧过冲回弹（默认 Crisp：stiffness 520、damping 30、mass 0.85；Bouncy：stiffness 420、damping 19；Weighted：stiffness 320、damping 34）
- 动效规范：液态玻璃胶囊滑块在轨道上滑动时，同步交叉淡化内层光学高光扫影与悬浮玻璃球体的半透明折射环阴影
- 动效规范：机械定位轨滑块以 140ms 紧致回弹越过三道微雕内凹中线刻度，利落落入定位档位并点亮内嵌 5px 指示 LED
- 动效规范：日/月图标形变开关将 SVG 图形平滑旋转 180deg，在 8 道光芒的太阳与雕塑感新月之间无缝变形，同时暮色深靛蓝轨道上渐显微光星点
- 动效规范：异步加载旋转开关在配置的提交延迟期间（默认 780ms）锁定指针输入，将滑块内核收束为顺滑 360deg 旋转的双弧 SVG 加载环，随后弹性跃入确认状态并闪现利落勾选微动效
- 动效规范：全部弹簧过冲、太阳光芒旋转、星点闪烁与加载循环均严格遵循 `prefers-reduced-motion: reduce`，降级为干净即时的状态切换
- 图像与视觉：100% 纯代码绘制的磨砂玻璃矢量界面：定制几何 [BRAND] 徽标 SVG、多层 CSS 折射高光倒角与光学内边、定制 SVG 精工定位刻度轨、带微光星点的动态日/月星象 SVG、双弧异步 SVG 加载环以及 Lucide React 图标。零位图、零外部音频文件、零外部链接。

## 页面与区块
### [BRAND] — 移动端弹性拨动开关组件包 (`index.html`)
1. **零装饰明亮工作室陈列舞台** — 纯净明亮的工作室画布（`#F5F7FA`），仅在居中卡片正后方铺设轻柔清透的日光径向环境光，严格零外围杂质：无页面大标题、无顶部导航栏、无营销介绍文字、无虚假智能手机硬件边框/刘海/系统状态栏，也无页面页脚。
   布局：全视口居中 Flex 舞台（`min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6 sm:p-8`），仅呈现居中的独立磨砂移动端设置卡片（`w-full max-w-[396px]`，在 390x844 与 1440x900 视口严格 0px 水平溢出）。
   动效：320ms 柔和背光晕随卡片激活开关状态轻微冷暖呼应。
2. **磨砂设置卡片顶栏与声效开关** — 半透明磨砂卡片内的建筑感顶栏，依次呈现 [BRAND] 极简几何 SVG 徽标、卡片标题「[CARD_TITLE]」、副标题「[DEVICE_LABEL]」，以及一枚克制紧凑且不小于 44px 的 Web Audio 静音/开启按钮（磨砂胶囊内嵌 Volume2 / VolumeX 图标），可随时开关合成拨动声效而不增加视觉负担。同时展示精致的等宽激活计数徽章（如「已开启 3 / 4」）。
   布局：均衡 Flex 顶栏，底部留白 16px 并以 1px 磨砂发丝分隔线（`#E2E8F0`）清晰区分下方四行偏好设置。
   动效：切换声效状态时触发 160ms 细腻图标缩放阻尼。
3. **第 1 行 — 折射液态玻璃胶囊开关** — 真实偏好设置行，标题为「自适应空间光感」，配动态状态副标题（开启时为「折射日光色调 · 已开启」，关闭时为「环境玻璃色调 · 已关闭」）。默认开启。采用舒展的 62x34px 磨砂折射胶囊轨道，激活时在顶部内高光弧线下透出通透的液态光学钴蓝渐变（`#2563EB` 至 `#38BDF8`），搭配内含白色折射光环与柔和高光投影的半透明悬浮玻璃滑块，按压时沿方向产生弹性形变。
   布局：横向偏好行（`min-h-[68px]`，`flex items-center justify-between gap-4`），左侧简洁图标徽章、双行文字排布，右侧对齐无障碍 `role='switch'` 按钮（不小于 44px 触控热区）。
   动效：按下时滑块弹性拉长 + 物理弹簧滑移 + Web Audio 轻柔液态气泡拨动音。
4. **第 2 行 — 精密机械定位轨开关** — 真实偏好设置行，标题为「精密静谧模式」，配动态副标题（开启时为「声学继电器 · 已吸合」，关闭时为「机械定位档 · 待机中」）。默认关闭，使阳极氧化微凹轨道、5 道微雕纵向中线刻度与精工滑块防滑棱在首屏清晰可辨，与第 1 行形成强烈材质对比。轻点或滑动即可将带 3 道微握纹的斜角滑块利落弹入对侧定位档，并点亮 5px 翡翠绿指示 LED 微孔。
   布局：横向偏好行（`min-h-[68px]`），以 1px 发丝线分隔；64x32px 精工内凹轨道（`rounded-[12px]`）配深邃内阴影与防滑棱滑块。
   动效：零拖沓的高刚度弹簧卡位回弹 + Web Audio 合成双瞬态机械微咔嗒声。
5. **第 3 行 — 日 / 月星象图标形变开关** — 真实偏好设置行，标题为「昼夜节律外观」，配动态副标题（日光开启时为「日间暖色 · 晴朗模式」，月夜关闭时为「傍晚舒缓 · 暮色模式」）。默认处于日光（开启）状态。66x34px 胶囊轨道在温暖日光琥珀金（`#F59E0B` -> `#FBBF24` 配淡雅云影）与深邃暮色深靛蓝（`#312E81` -> `#1E1B4B` 配 3 枚利落 SVG 微星）之间丝滑过渡。滑动球体内的定制矢量太阳图标顺滑旋转并形变为立体新月。
   布局：横向偏好行（`min-h-[68px]`），以 1px 发丝线分隔；全胶囊轨道内居中承载高对比动态日/月 SVG 滑块。
   动效：180deg 弹簧图标形变 + 轨道色彩与星点透明度交融 + Web Audio 温润轻鸣声。
6. **第 4 行 — 异步加载旋转确认开关** — 真实偏好设置行，标题为「加密网格同步」，配实时动态副标题（初始开启显示「[SYNC_STATUS]」 -> 旋转期间显示「正在提交状态…」 -> 完成后切换为「网格已同步 · 校验通过」或「同步已暂停 · 仅本地保存」，严格采用相对状态文案，零公历日期）。默认开启。轻点后进入利落的异步提交周期（默认 780ms，可在 Controls 中调节），期间轨道切换为沉稳石板蓝等待态、安全锁定指针交互（`aria-busy='true'`），滑块内顺滑旋转双弧 SVG 加载环，随后弹性跃入确认的翡翠绿开启态或微凹关闭态。
   布局：卡片底部横向偏好行（`min-h-[68px]`），配 62x34px 胶囊开关及副标题旁内嵌状态圆点。
   动效：异步锁定期间 360deg 双弧 SVG 顺滑旋转 + 弹簧落位微弹 + Web Audio 轻巧双音确认滴声。
7. **角落悬浮 Controls & Code 工具胶囊** — 全页唯一紧凑浅色磨砂双功能悬浮胶囊（`Controls` 与 `Code`），严格固定于 `fixed bottom-4 right-4 z-50` 并为外层容器及展开抽屉统一标注强制 HTML 属性 `data-vf-stage-chrome`，确保缩略图与悬停录屏采集时自动隐藏全部舞台控件并干净裁切出纯净开关卡片。`Controls` 抽屉支持切换弹簧物理手感（`Crisp` / `Bouncy` / `Weighted`）、开关 Web Audio 声效（`开启` / `静音`）、切换液态强调色（`钴蓝` / `翡翠绿` / `紫罗兰` / `玫瑰红`）、调节异步提交延迟（`450ms` / `780ms` / `1400ms`）、执行 `全部切换` 或 `重置默认`，并仅在抽屉底部低调内置可选 `[CREDIT]` 链接（`"Template by VibeFather"` -> `https://vibefather.ai/t/mobile-elastic-toggle-switch-pack`，绝不放在工作室画布上）。`Code` 抽屉提供带标签切换的干净可复用 `TSX` 与 `CSS` 代码片段及一键复制确认。
   布局：外层容器严格使用 `fixed bottom-4 right-4 z-50` 与 `data-vf-stage-chrome`；向上展开磨砂玻璃抽屉（Controls 宽 `w-[324px]`、Code 宽 `w-[460px]`，均限宽 `max-w-[calc(100vw-32px)]`），支持 Escape 与点击外部关闭。
   动效：以右下角为原点执行 180ms 弹簧缩放淡入展开。

## 素材
- 图标：使用 `lucide-react` (ISC) 呈现 1.75px 细线微光（sparkles）、参数滑块（sliders-horizontal）、声音开启（volume-2）、静音（volume-x）、安全校验（shield-check）、日光（sun-medium）、代码（code-2）、复制（copy）、勾选（check）、重置（rotate-ccw）与关闭（x）图标。
- 图像：完全以 React/SVG/CSS 代码绘制 [BRAND] 极简几何徽标、折射液态玻璃倒角光环、机械定位刻度轨、带微光星点的动态日/月形变图标与双弧异步加载环，零外部图片链接、零外部音频文件。
- 字体：通过 `@fontsource-variable` npm 包自托管 Plus Jakarta Sans Variable、Inter Variable 与 JetBrains Mono Variable，直接打包进 `dist/`。

## 禁忌事项
- 严禁在 `#F5F7FA` 画布居中的独立设置卡片外围添加任何页面顶栏、英雄大标题、导航条、营销介绍文字或页面页脚。
- 严禁遗漏 `fixed bottom-4 right-4` 的 Controls/Code 胶囊外层容器及展开抽屉上的 `data-vf-stage-chrome` 属性。
- 严禁在 `#F5F7FA` 工作室画布上直接放置 "Template by VibeFather" 或任何 VibeFather 署名；仅将可选 [CREDIT] 链接收置于 Controls 抽屉底部。
- 严禁在组件外围绘制虚假商用智能手机边框、刘海、灵动岛或移动操作系统状态栏。
- 严禁在设置卡片内部使用测试台或展示样板措辞（如「开关变体 1」「测试开关」「演示触感」）；全部行标题必须保持真实移动端产品偏好文案。
- 严禁在文案、代码或注释中使用任何真实硬件、操作系统、音频或智能家居品牌名。
- 严禁在前端界面任何位置显示公历年份、具体日历日期或墙钟日期时间戳。
- 严禁加载外部 `.mp3`/`.wav` 音频文件、CDN 字体或在 `dist/` 中输出 source maps；全部触感声效必须严格在用户交互后以 Web Audio API 纯代码合成，并确保在 390x844 移动端与 1440x900 桌面端严格 0px 水平溢出。

---
— 提示词由 VibeFather 原创 · https://vibefather.ai/t/mobile-elastic-toggle-switch-pack · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 授权）· 下架申诉：https://vibefather.ai/takedown
