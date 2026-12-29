> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 应用卖点气泡弹出展示动效

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为 [BRAND]（「[HEADLINE]」）打造一款纯展台 60fps 确定性移动端应用卖点弹出动效工作室，暴露 renderAt(t) 与 window.__VF_RENDER_AT__(t)。在通透的霜光白日玻璃画布之上，斜角极简磨砂玻璃移动端展示框在 t=0.4s-0.5s 即已清晰锐利地居中呈现，四周四枚动态功能卖点徽章（[BULLET_1]、[BULLET_2]、[BULLET_3]、[BULLET_4]）携弹簧勾勒的翠绿对勾在无缝 6.0 秒循环中依次弹出。内置实时可编辑主标题与卖点气泡、16:9 与 9:16 画面比例切换、霜光白日 / 深空石板 / 透明 Alpha 底色切换、无水印本地 60fps WebM 与 2x PNG 导出，以及收纳于右下角紧凑 data-vf-stage-chrome 浮动胶囊内的 Web / HyperFrames / Remotion 代码导出标签页。

- 目标受众：移动产品创始人、独立应用开发者、产品营销人员与动效工程师，用于制作利落的新品发布卖点视频、更新日志宣传片与透明底叠加动效片段。
- 核心目标：交付一款确定性 60fps 高清 Canvas 2D 应用卖点展示动效工作室，确保斜角玻璃视口与主标题在 t=0.4s-0.8s 已清晰明亮（零空白首帧），在 1440px 桌面端与 390px 移动端均响应式利落无裁切、无胶囊重叠，支持真透明通道 WebM/2x PNG 导出且零外部请求。
- 语气与风格：霜光白日建筑级光学玻璃融合极简北欧清透感：明亮瓷白光影、利落半透明立体玻璃板、精准翠绿对勾以及轻盈富有弹性的物理编排。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false, target: 'es2020' }。
  - 在 src/main.tsx 中引入 @fontsource-variable/plus-jakarta-sans、@fontsource-variable/inter 与 @fontsource-variable/jetbrains-mono，并在首次画布绘制前等待 document.fonts.ready。
  - 将全部默认变量（[BRAND]、[HEADLINE]、[BULLET_1]、[BULLET_2]、[BULLET_3]、[BULLET_4]）、主色芯片（钴蓝玻璃 #2563EB、薄荷信号 #10B981、鸢尾光晕 #6366F1、珊瑚亮色 #F43F5E）、底色预设（'daylight'、'dark'、'transparent'）、画幅比例（'16:9'、'9:16'）以及程序化移动界面指标（严禁公历日期或年份）集中维护在 src/content.ts。
  - 在 src/engine/renderFeatureShowcaseFx.ts 中构建确定性 HTML5 Canvas 2D 动效渲染器，导出 renderAt(ctx, width, height, tSeconds, config) 且严禁任何 Math.random() 调用，并在挂载时注册 window.__VF_RENDER_AT__ = (t: number) => void，便于自动化验收或时间轴拖拽精准重绘任意秒帧。
  - 按视口自动匹配默认响应式画幅（window.innerWidth >= 768 时默认 '16:9'，< 768 时默认 '9:16'，直至用户手动切换），并基于画布尺寸 (width, height) 结合 ctx.measureText 动态计算所有徽章位置、字号与安全留白，确保在 1440x900 桌面端与 390x844 移动端零文案裁切、零元素碰撞。
  - 在 src/engine/sound.ts 中通过 Web Audio API 合成轻柔玻璃弹簧弹出音与细腻对勾提示音，默认静音且仅在用户主动交互后解锁。
  - 在 src/engine/codeExport.ts 中构建与当前参数实时同步的 Web（Canvas/HTML）、HyperFrames（确定性 6.0s 循环）与 Remotion（60fps TSX 合成）代码生成器。

## 变量
- [BRAND] — 虚构移动应用名称（默认：「清流记」）。展示在悬浮眉标胶囊与玻璃视口顶栏中的简短虚构应用名。
- [HEADLINE] — 首屏发布主标题（默认：「打造从容移动端体验」）。居中展示在斜角玻璃视口上方的精炼 3–5 词核心展示标题。
- [BULLET_1] — 功能卖点徽章 1（默认：「离线优先秒级同步」）。左上（或首位）带动态对勾的磨砂卖点浮动胶囊。
- [BULLET_2] — 功能卖点徽章 2（默认：「零延迟手势导航」）。右上（或次位）带动态对勾的磨砂卖点浮动胶囊。
- [BULLET_3] — 功能卖点徽章 3（默认：「自适应玻璃排版」）。左下（或第三位）带动态对勾的磨砂卖点浮动胶囊。
- [BULLET_4] — 功能卖点徽章 4（默认：「一键隐私加密锁」）。右下（或第四位）带动态对勾的磨砂卖点浮动胶囊。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/app-feature-bullet-pop-showcase-fx（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与数据；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

## 设计规范
### 色彩
- 霜光白日薄雾 `#F3F6FB` — 默认明亮极简展台画布背景，叠加克制的半透明环境光晕
- 光学霜白玻璃 `#FFFFFF` — 斜角磨砂玻璃移动端展示板、浮动卖点徽章与 Studio 控件表面
- 玻璃高光细边 `#D9E2F1` — 利落 1px 镜面玻璃边缘描边、虚线牵引线与内部微卡片边框
- 日光钴蓝主色 `#2563EB` — 默认核心主色，驱动品牌眉标胶囊、动态折线图、连接锚点与高亮扫光
- 翠绿弹簧对勾 `#10B981` — 每枚弹出卖点徽章内的弹簧勾勒对勾圆徽与校验状态圆点
- 鸢尾晴空微光 `#6366F1` — 克制的次级环境光晕色与内部移动图表渐变色停
- 深岩标题墨色 `#0F172A` — 高对比度主标题排版、卖点徽章文案与内部视口核心数值
- 冷雾石墨辅灰 `#526077` — 克制的次级微说明、时间码读数与抽屉标签文字
- 深空石板暗底 `#0B1120` — 可选暗色光学玻璃展台预设，适合高对比暗黑模式宣传导出

### 字体排版
- 首屏展示主标题、品牌胶囊与内部视口标题：Plus Jakarta Sans Variable (OFL)，字重 600/700/800
- 功能卖点徽章、内部应用卡片与 Studio 控件：Inter Variable (OFL)，字重 400/500/600
- 指标芯片、时间轴进度时间码与代码导出标签页：JetBrains Mono Variable (OFL)，字重 500/600

### 布局与动效
- 间距：全视口锁定零滚动展台画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`）。桌面端（1440x900）16:9 模式下，主体展示构图干净居中覆盖 86%+ 展台视野并保留充裕外围安全留白，确保顶部主标题、中央斜角玻璃视口与四周 4 枚卖点徽章绝不碰撞或裁切。9:16 竖屏模式及 390x844 移动端下，品牌胶囊与主标题利落排布于居中斜角玻璃视口上方，4 枚错落卖点徽章整齐排列其下，保证 >= 14px 横向安全边距及距底部浮动控制胶囊 >= 72px 净空。
- 圆角：32px 极简建筑感磨砂玻璃移动视口板（纯平面几何玻璃板配立体侧边倒角，零实体手机刘海或侧键），18px 浮动功能卖点徽章配 9999px 圆形翠绿对勾章，9999px 品牌胶囊与右下角浮动控制栏，16px Studio 向上弹层抽屉。
- 动效：确定性 60fps renderAt(ctx, width, height, tSeconds, config) 无缝 6.0 秒循环并同步挂载至 window.__VF_RENDER_AT__(t)。实时加载默认从 t = 1.60s 顺滑起播（4 枚卖点徽章均已清晰环绕于发光斜角玻璃视口周围，首帧即呈完整成片质感）。核心保障：t = 0.0s–0.5s 期间主标题、品牌胶囊与斜角磨砂玻璃视口已全清晰明亮居中呈现（杜绝空白起帧与断层循环缝！），同时徽章 1 于 t = 0.15s–0.45s、徽章 2 于 t = 0.40s–0.72s、徽章 3 于 t = 0.70s–1.02s、徽章 4 于 t = 1.00s–1.32s 依次利落弹出，确保 t = 0.4s–0.8s 始终饱满生动。启用 prefers-reduced-motion 时静态定格于 t = 2.40s。
- 动效：连续无缝呼吸漂浮：全程 0.0s–6.0s 斜角磨砂玻璃移动视口沿柔和正弦波（`sin(2 * PI * t / 6.0)`）轻盈悬浮，保持克制的 -6.5deg 建筑感透视倾角、立体半透明玻璃侧缘、柔和落地投影以及周期性斜向掠过板面的白色镜面扫光。
- 动效：动态卖点弹出编排：4 枚磨砂卖点徽章各自从视口锚点出发以精准弹性过冲弹出（`scale 0.72 -> 1.04 -> 1.0`，配利落径向锚点圆心），紧接着在 220ms 内丝滑勾勒翠绿路径对勾并漾开柔和绿晕光环。
- 动效：同步流光高亮波（t = 1.8s 至 5.2s）：一束明亮钴蓝边框微光与轻微浮升依次掠过徽章 1 -> 2 -> 3 -> 4，并与玻璃移动 UI 内的动态进度环及折线脉动精准联动，随后丝滑回落衔接 t = 6.0s = 0.0s，零跳变、零白屏。
- 视觉素材：100% 程序化高清 HTML5 Canvas 2D 霜光白日玻璃动效画面：极简柔和瓷白钴蓝环境光晕、带立体倒角的斜角半透明磨砂玻璃移动展示板（纯建筑几何形态——零商用手机摄像头挖孔、刘海、灵动岛或系统状态栏）、利落内部矢量移动应用界面（流程卡、平滑面积折线图、激活开关行、进度环）、4 枚带弹簧勾勒翠绿对勾与精细牵引线的半透明玻璃卖点徽章，零外部图片。

## 页面与区块
### [BRAND] — 应用卖点气泡弹出展示动效 (`index.html`)
1. **全视口磨砂玻璃应用卖点动效展台** — 铺满 100vw x 100dvh 的清透极简霜光白日画布（#F3F6FB，衬以轻盈钴蓝与鸢尾环境微光；支持切换至深空石板 #0B1120 或透明 Alpha 棋盘格预览，并在导出的 WebM 与 2x PNG 中保留真实透明通道）。以全 devicePixelRatio 渲染确定性 60fps HTML5 Canvas 2D 展示动效，包含：（1）顶部简洁品牌眉标胶囊（`[BRAND]`）与粗体编辑感主标题（`[HEADLINE]`），行高精准、绝无裁切；（2）居中斜角极简磨砂玻璃移动展示板，呈现立体半透明玻璃边框、斜向掠过的镜面高光、柔和多层投影以及内部实时矢量应用预览界面（活跃任务流卡片、发光平滑指标曲线、清爽实时开关胶囊，严禁日期/年份/系统时钟）；（3）四枚半透明磨砂玻璃功能卖点徽章（`[BULLET_1]`、`[BULLET_2]`、`[BULLET_3]`、`[BULLET_4]`），以弹簧过冲丝滑弹出，配合动态翠绿对勾笔触绘制及柔和发光锚点牵引线连接视口。16:9 横屏下，徽章整齐分列斜角视口两侧（左二右二）绝无重叠；9:16 竖屏及 390x844 移动端下，徽章以均衡 2x2 或紧凑纵排优雅承接在斜角玻璃视口下方，四周留白充裕、绝无截断。点击画布切换播放/暂停。挂载时注册 `window.__VF_RENDER_AT__(t)` 以支持确定性帧验收。
   布局：锁定全视口居中展台（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`）。在 1440x900 桌面端与 390x844 移动端均严格保证 0px 横向溢出与零胶囊重叠。
   动效：60fps requestAnimationFrame 时间轴按 `t = (t + dt * speed) % 6.0` 推进，首次实时加载从 `t = 1.60s` 流畅起播，同时确保 `t = 0.4s-0.8s` 已清晰呈现斜角视口、主标题与弹出的卖点徽章；用户主动取消静音后，每枚徽章弹出同步奏响柔和 Web Audio 弹簧气泡音。
2. **角落浮动控制胶囊与可折叠 Studio 抽屉** — 整体收纳于单一右下角容器并强制挂载 `data-vf-stage-chrome` 属性，确保自动缩略图与悬停录屏呈现纯净无遮挡的动效展台，同时为实时访客保留完备的工作室控制。默认折叠态为一条通透磨砂玻璃浮动胶囊栏，集成：播放/暂停键、紧凑时间轴滑块与等宽时间码（`01.6s / 06.0s`）、快捷 `16:9` / `9:16` 画幅切换、底色循环键（`白日` / `深空` / `透明`）、Web Audio 静音/开启键，以及 `Studio` 抽屉开关。展开 Studio 抽屉后自右下角向上浮现磨砂面板（390px 移动端限制 `max-h-[70vh] overflow-y-auto` 与 `min(360px, calc(100vw - 24px))`），内置三个清晰标签页：（1）`Customize` — `[BRAND]`、`[HEADLINE]`、`[BULLET_1]`、`[BULLET_2]`、`[BULLET_3]`、`[BULLET_4]` 实时编辑输入框、4 枚精选主色芯片（`#2563EB`、`#10B981`、`#6366F1`、`#F43F5E`）、画幅切换（`16:9` / `9:16`）、底色选择（`霜光白日` / `深空石板` / `透明 Alpha`）、倍速调节（`0.75x` / `1x` / `1.25x`）与重置按钮；（2）`Export` — 无水印 `Export 60fps WebM`（基于 `canvas.captureStream(60)` + `MediaRecorder` 导出完整确定性 0.0s–6.0s 循环，带实时进度条，透明模式下保留真实 Alpha 通道）与 `Export 2x PNG`（即刻导出保留透明通道的 2x 高清 PNG）；（3）`Code` — 随参数实时同步的 `Web`、`HyperFrames` 与 `Remotion` 代码标签页，配一键 `Copy` 与复制成功反馈。克制的可选 `[CREDIT]` 署名链接（`'Template by VibeFather'` -> `https://vibefather.ai/t/app-feature-bullet-pop-showcase-fx`）严格收纳在展开态 Studio 抽屉页脚。
   布局：桌面端锚定 `fixed bottom-4 right-4 z-30`，390x844 移动端适配 `fixed bottom-3 right-3 left-3 sm:left-auto z-30`，配利落磨砂描边、不换行紧凑排布与严格 0px 横向溢出。
   动效：200ms cubic-bezier(0.22, 1, 0.36, 1) 向上弹层浮现；胶囊按钮具备轻盈按压缩放反馈。

## 素材
- font: 通过 @fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource-variable/inter (OFL-1.1) 与 @fontsource-variable/jetbrains-mono (OFL-1.1) 自托管并打包进 dist/。
- icon: 角落浮动控制胶囊与 Studio 抽屉的极简图标均来自 lucide-react（ISC 协议）。
- image: 100% 程序化高清 HTML5 Canvas 2D 霜光玻璃画面：立体斜角几何玻璃视口、矢量移动预览界面、4 枚浮动卖点徽章、弹簧勾勒对勾与镜面扫光（零外部图片）。

## 禁忌事项
- 严禁在 t = 0.0s 或 t = 0.4s-0.8s 出现空白、空洞或淡出隐藏的画面；确保主标题、品牌胶囊与斜角磨砂玻璃视口贯穿全程始终清晰明亮居中，并在 t = 0.4s-0.8s 即清晰展现早期卖点徽章弹出。
- 严禁绘制高辨识度商用智能手机硬件外观轮廓、摄像头刘海、灵动岛、实体侧键或真实手机系统状态栏/时钟。
- 严禁遗漏 `window.__VF_RENDER_AT__(t)` 或 `renderAt(ctx, width, height, tSeconds, config)`，严禁在 `renderAt(t)` 中调用非确定性的 `Math.random()`。
- 严禁在 1440x900 桌面端或 390x844 移动端出现主标题裁切、卖点徽章截断、气泡重叠或与角落控制胶囊撞车。
- 严禁在全视口动效展台之外添加常驻侧边栏、外围顶栏、营销说明段落或可见页脚。
- 严禁遗漏右下角控制胶囊外层容器及可折叠 Studio 抽屉上的 `data-vf-stage-chrome` 属性，且 `[CREDIT]`（"Template by VibeFather"）仅可收纳在 Studio 抽屉底部。
- 严禁在文案、代码或注释中提及任何真实应用品牌、应用商店、手机厂商或竞品名称。
- 严禁在视口界面或工作室控件中展示任何公历年份、发布日期或系统时间戳。
- 严禁在用户明确手势前自动播放 Web Audio；默认静音并提供清晰的静音/取消静音开关。
- 严禁输出 source map（`build.sourcemap: false`）、破坏相对路径（`base: './'`）或发起任何外部 CDN/网络请求。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/app-feature-bullet-pop-showcase-fx · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 授权）· 申诉移除：https://vibefather.ai/takedown
