> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端扇形展开悬浮操作菜单

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为 [BRAND] 构建一款纯净零多余外壳的独立「移动端边角四分之一弧形悬浮菜单（Quarter-Arc Speed-Dial FAB）」UI 组件（工作区标题「[BOARD_TITLE]」，状态副标「[ITEMS_META]」），居中呈现于明亮的日光磨砂展台画布（#F5F7FA）之上。首屏即以高辨识度的展开四分之一弧形态打开：触感加号悬浮主按钮顺滑旋转 45 度，沿优雅的 90 度圆弧弹性错峰展开 4 枚磨砂快捷操作气泡（[PRIMARY_ACTION] / 语音 / 笔记 / 相机），配备清晰的悬浮胶囊标签、带撤销功能的轻盈「[TOAST_PREFIX]」选中确认提示条，以及可选的合成 Web Audio 弹性气泡音效；右下角 fixed bottom-4 right-4 仅保留单一紧凑的日光磨砂 Controls 与 Code 浮动胶囊，并挂载 data-vf-stage-chrome。

- 目标受众：移动端产品设计师、创意前端工程师以及在 React 与 TypeScript 中构建日光磨砂玻璃微交互与扇形快捷操作菜单的设计系统团队。
- 核心目标：以真实移动端比例交付一款博物馆级日光磨砂四分之一弧形悬浮菜单组件，无外围页面杂项，具备流畅的三角几何弹簧错峰物理动效、真实快捷采集反馈以及可一键复制的自包含 TSX/CSS 代码片段。
- 语气与风格：通透日光磨砂玻璃质感、灵动轻快的弹簧物理手感、纯净瓷白通透亮度、鲜活微点缀色彩与愉悦的微交互工艺。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 和 build: { sourcemap: false, target: 'es2020' }，确保静态资源在任意子路径下干净解析且零 source map。
  - 在 src/main.tsx 中直接引入 @fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)，并在 tailwind.config.ts 中映射 sans 与 mono。
  - 将全部默认变量（[BRAND]、[BOARD_TITLE]、[ITEMS_META]、[PRIMARY_ACTION]、[TOAST_PREFIX]）、4 枚扇形快捷操作定义（扫描、语音、笔记、相机，分别搭配柔和玻璃图标色调与真实新建条目模板）、初始 3 条日光速记卡片（严格使用「2 分钟前」「14 分钟前」「1 小时前」等相对时间——严禁公历日期/年份）、弧半径与弹簧预设以及整洁可复制的 TSX 与 CSS 代码片段集中在 src/content.ts 中管理。
  - 在 src/lib/fabAudio.ts 中实现零外部依赖的 Web Audio API 轻快气泡弹音合成器，仅在用户首次手势后惰性启用并遵守静音状态：展开扇弧时奏响清脆上扬的 4 音五声音阶玻璃气泡连音，收起时发出柔和下沉归位音，选中操作时奏出轻快确认清响。
  - 通过精确三角函数（`x = Math.cos(rad) * radius`、`y = Math.sin(rad) * radius`）在 4 个均匀角度（如右下角锚定采用 -95deg、-121deg、-148deg、-175deg，切换至左下角锚定时自动镜像对称）计算四分之一圆弧坐标，确保每枚 50px 磨砂气泡及其悬浮胶囊标签 100% 落于卡片边界内，零重叠、零裁切。
  - 在 `@media (prefers-reduced-motion: reduce)` 下妥善保护所有弹簧过冲、微弱轨道虚线过渡与提示条弹跳。

## 变量
- [BRAND] — 虚构轻量速记应用品牌名（默认：「鹅卵速记」）。低调呈现在预览卡片顶栏的亲和移动端工具品牌。
- [BOARD_TITLE] — 采集工作区卡片标题（默认：「灵感速采」）。展示在日光磨砂移动端卡片展台内的真实场景标题。
- [ITEMS_META] — 已存条目数量副标（默认：「3 条速记 · 已同步」）。位于卡片标题下方的简短状态行（触发操作新增条目时动态更新）。
- [PRIMARY_ACTION] — 弧形首位快捷操作标签（默认：「扫描」）。最上方径向快捷操作气泡的标签（与语音、笔记、相机并列）。
- [TOAST_PREFIX] — 选中操作提示条前缀（默认：「已采集」）。点击任意扇形快捷操作后，浮现在轻盈确认提示条前的利落前缀。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-radial-speed-fab-menu（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与文案；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

## 设计规范
### 色彩
- 瓷白日光展台 `#F5F7FA` — 纯净明亮、零干扰的全视口展台底色，承托独立移动端组件
- 磨砂云白卡片 `#FFFFFF` — 悬浮半透明日光预览卡片表面（`bg-white/88 backdrop-blur-2xl`）与悬浮操作胶囊标签
- 浅雾建筑细边 `#E2E8F0` — 1px 建筑感卡片描边、柔和速记条目分隔线与磨砂胶囊轮廓
- 深岩板主墨色 `#0F172A` — 卡片主标题、扇形操作悬浮胶囊文字与高对比度 WCAG AAA 正文
- 清冷板岩次色 `#64748B` — 相对时间戳（「2m ago」）、卡片元信息与克制抽屉提示
- 亮钴蓝主按钮 `#4F46E5` — 旋转触感加号/关闭主 FAB 渐变核心（`from-[#3B82F6] to-[#4F46E5]`）与焦点光环
- 清新薄荷扫描 `#10B981` — 扫描气泡图标主题色与采集确认光点
- 灵动紫罗兰语音 `#8B5CF6` — 语音气泡图标主题色与迷你 SVG 声波指示条
- 暖阳琥珀笔记 `#F59E0B` — 笔记气泡图标主题色与速记分类胶囊
- 活力珊瑚相机 `#F43F5E` — 相机气泡图标主题色与灵动快门徽章

### 字体排版
- 工作区标题、扇形悬浮标签、速记标题、轻盈操作提示条与抽屉控件：Plus Jakarta Sans (OFL)，字重 400/500/600/700
- 相对时间戳（「2m ago」）、Controls 中的弧角/半径遥测读数与 TSX/CSS 代码检视器：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：光学居中的纯净明亮零干扰展台（`min-h-[100dvh] w-full bg-[#F5F7FA] flex items-center justify-center p-4 py-8 overflow-x-hidden`），无外围顶栏、主视觉标题或可见页脚。独立日光磨砂移动端工作区卡片尺寸为 `w-[min(392px,calc(100vw-32px))] h-[584px] max-h-[82dvh] relative overflow-hidden`，内边距 22px，速记条目垂直间距 12px，`60px` 圆形主 FAB 锚定于 `bottom-6 right-6`，4 枚 `50px` 磨砂快捷气泡以 `132px` 半径舒展排列，在 390x844 移动端与 1440x900 桌面端均零重叠、零溢出。
- 圆角：日光磨砂预览卡片 32px（`rounded-[32px]`），内部速记条目卡片 20px，主 FAB 与 4 枚径向气泡全圆（`9999px`），悬浮标签、轻盈操作提示条与右下角 Controls/Code 胶囊采用全胶囊圆角（`9999px`），向上弹层 18px。
- 动效：点击 60px 亮钴主 FAB 时，利落的 Plus 图标以弹性弹簧（`stiffness: 420, damping: 24`）旋转 45 度（`rotate: 45`），同时柔和淡入日光磨砂遮罩层（`bg-[#F5F7FA]/58 backdrop-blur-[5px]`）与精致虚线四分之一圆弧轨道导引线。
- 动效：4 枚磨砂快捷操作气泡（[PRIMARY_ACTION]、语音、笔记、相机）从 FAB 圆心沿三角四分之一圆弧向量以 42ms 错峰顺势弹射展开，具备灵动过冲弹簧质感（灵动回弹模式 `stiffness: 380, damping: 22`，或干脆利落模式 `stiffness: 540, damping: 32`）。
- 动效：每枚径向气泡旁的悬浮磨砂胶囊标签伴随淡入轻滑 6px 精准对齐，确保不与相邻标签或卡片边界碰撞。
- 动效：点选任意快捷操作触发细腻轻弹反馈，将 4 枚气泡顺滑收回旋转中的主 FAB，同时以柔和入场动效在实时速记列表顶部新增对应真实条目，并浮起带交互式「撤销」按钮的磨砂确认提示条。
- 动效：所有弹簧过冲、FAB 旋转、遮罩淡入与提示条浮现均遵循 `prefers-reduced-motion: reduce`，提供利落清晰的即时切换。
- 视觉素材：100% 纯代码绘制的日光磨砂玻璃几何、定制 [BRAND] 圆润鹅卵石几何 SVG 标识、轻盈虚线径向四分之一弧 SVG 轨道线、语音条目内的极简内联声波 SVG 微图形以及 Lucide 1.85px 细线图标——零外部图片链接。

## 页面与区块
### [BRAND] — 移动端扇形展开悬浮操作菜单 (`index.html`)
1. **零干扰日光磨砂展台** — 纯净明亮的瓷白日光展台画布（#F5F7FA），仅在居中卡片正后方铺设极克制的晴空与丁香紫环境柔光，画面中只呈现独立日光磨砂采集卡片（含展开态边角四分之一弧悬浮菜单）以及严格固定在 fixed bottom-4 right-4 的单一紧凑 Controls/Code 浮动胶囊。严格禁止放置外围导航栏、页面大标题、说明文案、假手机外壳/刘海/状态栏，或在 Controls 抽屉之外展示可见页脚。
   布局：min-h-[100dvh] w-full overflow-x-hidden bg-[#F5F7FA] flex items-center justify-center p-4 py-8 relative。
   动效：通透沉静的明亮展台衬托亮钴主 FAB 与磨砂玻璃操作气泡的立体轻盈感。
2. **独立磨砂采集卡片与四分之一弧悬浮菜单** — 通透日光磨砂移动端卡片容器（`w-[min(392px,calc(100vw-32px))] h-[584px] max-h-[82dvh] rounded-[32px] bg-white/88 backdrop-blur-2xl border border-[#E2E8F0] relative overflow-hidden`），由三个有机融合的层次构成：
1. **极简日光采集画布**：紧凑顶栏展示 [BRAND] 灵动鹅卵石 SVG 标识、`[BOARD_TITLE]`（「灵感速采」）、动态 `[ITEMS_META]` 计数以及利落状态徽章（「快速添加」）。下方纵向排布 3 张真实日光速记卡片（1.「画室票据 · 纸质扫描」配薄荷标签与「2m ago」；2.「走廊灵感 · 语音备忘」配紫罗兰标签、迷你 SVG 声波与「14m ago」；3.「色板比例 · 快速笔记」配琥珀标签与「1h ago」——严禁任何公历日期/年份）。通过扇形 FAB 新增的条目会干净插入顶部。
2. **默认展开的边角四分之一弧悬浮菜单**：锚定于 `bottom-6 right-6`（也可在 Controls 中一键镜像切换至 `bottom-6 left-6`）。首次渲染即处于展开态，访客开箱即可欣赏浮于半透磨砂遮罩（`bg-[#F5F7FA]/55 backdrop-blur-[5px]`）与柔和虚线 SVG 轨道线之上的四分之一弧气泡群：
   - **主触感 FAB（`60px`）**：亮钴靛蓝圆形按钮（`bg-gradient-to-br from-[#3B82F6] to-[#4F46E5]`）配顶部高光细边；清晰的 `Plus` 图标展开时顺滑旋转 `45deg` 化为关闭 `×`，支持点击或按 `Escape` 键开合切换。
   - **4 枚弹簧错峰磨砂快捷气泡**：沿平滑四分之一圆弧均匀分布（默认半径 `132px`，零边缘裁切、零标签碰撞）：
     - **[PRIMARY_ACTION]**（`ScanLine`，清新薄荷 `#10B981` 点缀）+ 清晰悬浮磨砂胶囊标签
     - **语音**（`Mic`，灵动紫罗兰 `#8B5CF6` 点缀）+ 清晰悬浮磨砂胶囊标签
     - **笔记**（`FilePenLine`，暖阳琥珀 `#F59E0B` 点缀）+ 清晰悬浮磨砂胶囊标签
     - **相机**（`Camera`，活力珊瑚 `#F43F5E` 点缀）+ 清晰悬浮磨砂胶囊标签
   每枚气泡均保证 >=48px 触控直径、通透磨砂景深（`bg-white/92 backdrop-blur-xl border border-white shadow-[0_12px_28px_-8px_rgba(15,23,42,0.16)]`）、悬停轻浮抬升与完整键盘焦点支持。
3. **轻盈选中确认提示条**：点击 4 枚径向快捷操作中的任意一枚后，圆弧顺滑收拢，实时向列表顶部插入对应的真实条目，并在卡片中上方浮现清透白玻璃确认胶囊（如「[TOAST_PREFIX] · 语音备忘已就绪」配对应彩色光点与可点击的「撤销」按钮，一键撤回刚添加条目）。
   布局：w-[min(392px,calc(100vw-32px))] h-[584px] max-h-[82dvh] rounded-[32px] bg-white/88 backdrop-blur-2xl border border-[#E2E8F0] shadow-[0_30px_76px_-26px_rgba(15,23,42,0.14),inset_0_1px_0_rgba(255,255,255,0.95)] p-5 flex flex-col relative overflow-hidden。
   动效：45 度弹簧 FAB 旋转、42ms 错峰三角四分之一圆弧过冲弹射、磨砂遮罩模糊淡入以及轻盈提示条弹入。
3. **角落浮动 Controls 与 Code 工具胶囊** — 单一独立日光磨砂浮动胶囊，严格固定于 `bottom-4 right-4 z-50`（`bg-white/88 backdrop-blur-xl border border-[#CBD5E1]/90 text-[#0F172A] shadow-[0_12px_32px_-10px_rgba(15,23,42,0.16)]`）并在外层容器与展开弹层上强制挂载 HTML 属性 `data-vf-stage-chrome`，确保 Smart Camera 采图自动隐藏工具栏并干净裁切至明亮独立组件。内置三枚精巧控件：（1）Web Audio 气泡弹音静音/开启图标按钮；（2）向上展开的 `Controls` 弹层，支持展开态切换（「展开」/「收起」）、边角锚点镜像（「右下角」/「左下角」）、弧半径预设（「紧凑」/「均衡」/「舒展」）、弹簧手感（「灵动回弹」/「干脆利落」）、悬浮标签显示模式（「常显」/「悬停显示」）、一键重置，以及严格收纳于 Controls 抽屉底部的单行克制 `[CREDIT]` 署名链接（`"Template by VibeFather"` -> `https://vibefather.ai/t/mobile-radial-speed-fab-menu`）；（3）向上展开的 `Code` 弹层，分 `TSX` 与 `CSS` 双标签提供整洁的 `RadialSpeedFabMenu` 源码及一键 `Copy` 确认按钮。
   布局：fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 并挂载 data-vf-stage-chrome。Controls 弹层限宽 min(340px, calc(100vw - 32px))、Code 弹层限宽 min(440px, calc(100vw - 32px))，max-h-[72dvh] overflow-y-auto，在 390x844 移动端保持严格 0px 横向溢出。
   动效：锚定右下角 160ms 上浮淡入/微缩放展开，支持 Escape 键或点击外部收起。

## 素材
- font: 在 src/main.tsx 中通过 @fontsource/plus-jakarta-sans (OFL-1.1) 自托管 Plus Jakarta Sans。
- font: 在 src/main.tsx 中通过 @fontsource/jetbrains-mono (OFL-1.1) 自托管 JetBrains Mono。
- icon: 使用 lucide-react (ISC) 1.85px 细线图标（Plus、ScanLine、Mic、FilePenLine、Camera、Undo2、Sparkles、SlidersHorizontal、Code2、Volume2、VolumeX、Copy、Check、RotateCcw、X），并搭配纯手写 SVG 鹅卵石标识、虚线四分之一弧轨道导引线与迷你声波图形。

## 禁忌事项
- 严禁在 #F5F7FA 展台画布上的独立日光磨砂卡片外渲染任何顶部导航、主视觉标题、说明段落、营销卡片或可见页脚。
- 严禁遗漏 fixed bottom-4 right-4 Controls/Code 浮动胶囊外层与展开弹层上的 data-vf-stage-chrome 属性，且 [CREDIT]（'Template by VibeFather'）必须严格收纳于 Controls 抽屉底部。
- 严禁在组件外围绘制商用智能手机边框、刘海、灵动岛或系统状态栏。
- 严禁让 4 枚径向快捷气泡或其悬浮胶囊标签在 390x844 移动端或 1440x900 桌面端互相重叠或超出卡片边界裁切。
- 严禁使用测试工装占位文案（如 'FAB Demo'、'Action 1'、'Sample Item'）；每处文案均需贴合真实日光磨砂快采工具。
- 严禁在文案、代码或注释中出现任何真实操作系统、相机、扫描仪或笔记应用品牌名称。
- 严禁在画面任何位置显示公历年份（如 2024、2025、2026、2027）或完整公历日期——仅使用如「2m ago」「14m ago」「1h ago」的简短相对时间。
- 严禁发起外部网络请求、CDN 字体加载或远程图片/音频下载；所有轻快弹簧弹音均需在用户首次手势后由 Web Audio API 纯本地合成，且严禁在 dist/ 中输出 source map。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/mobile-radial-speed-fab-menu · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 授权）· 申诉移除：https://vibefather.ai/takedown
