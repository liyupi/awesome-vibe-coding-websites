> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 浏览器标签推镜切换转场动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血利落黑曜石板（`#080B12`）60fps 确定性 SaaS 产品演示浏览器标签推镜切换转场动效，呈现一扇悬浮于画心的锐利磨砂玻璃浏览器窗口，内置 3 枚利落标签页（[TAB_1]、[TAB_2]、[TAB_3]，默认 `Analytics`、`Automations`、`Deployments`）以及实时同步变形的 URL 地址栏（`[APP_DOMAIN]/analytics` → `/automations` → `/deployments`）。在 `t = 0.00s` 首帧，磨砂玻璃浏览器窗口即以 `1.00x` 原比例锐利居中，当前激活标签 1（`Analytics`）且内部深色微缩 Bento 仪表盘完整呈现数学一致的核心指标、面积曲线与渠道柱条——绝非空白、淡入或骨架屏。在 `window.__vfSeek(t)` 驱动的 7.5 秒确定性无缝循环中，每次切页时虚拟镜头顺滑推近（`1.00x` 至 `1.18x`）且四边圆角始终完整留在视口内，发光激活标签胶囊以弹簧物理顺滑滑移，URL 地址栏精准过渡变形，每个标签独有的微缩 Bento 布局（Analytics 指标曲线、Automations 三节点实时工作流、Deployments 健康发布清单）随弹性弹簧水平交叉滑切。首屏加载时仅展示居中占据 >= 82% 视觉焦点的实时 60fps 浏览器动效舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：SaaS 创始人、产品营销团队、开发者工具团队与独立开发者，用于高效制作锐利丝滑的功能演示与产品发布短片。
- 目标：在 `t = 0.00s` 首帧即刻交付清晰锐利的 60fps SaaS 浏览器标签推镜切换转场，支持 `window.__vfSeek(t)` 确定性逐帧定位、`1.00x` 至 `1.18x` 丝滑推镜、弹簧滑移激活标签指示器、同步变形 URL 地址栏、三套独特微缩 Bento 仪表盘弹性交叉滑切、带静音开关的手势触发柔和 UI 标签点击 Web Audio 声效、实时自定义域名与标签名输入、3 套玻璃摄影棚主题、时间轴拖轨、真实浏览器离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：极简高工艺现代 SaaS 产品演示质感——黑曜石板深邃氛围、纤细磨砂玻璃窗框、克制的电光靛蓝/天青/翡翠工作流强调色以及丝滑弹性触感物理。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/inter/400.css`、`500.css`、`600.css`、`700.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`），并在 `src/index.css` 中通过 `@theme` 定义无衬线与等宽字体令牌。绘制 Canvas 2D 浏览器界面前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧界面文字锐利清晰。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/browserZoom.ts`、`src/engine/springMath.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/browserChromeLayer.ts`、`src/engine/layers/tabViewsLayer.ts`、`src/engine/layers/ambientGlowLayer.ts`、`src/audio/tabClickSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/BrowserZoomStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderBrowserZoomFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 7.5)` 驱动（450 帧 = 7.5s 60fps 无缝循环，支持 0.5x–2.0x 变速；以纯时间解析函数计算临界阻尼与轻欠阻尼弹性弹簧曲线，驱动 `1.00x -> 1.18x` 推镜缩放、标签胶囊滑移、URL 路径过渡与微缩 Bento 水平交叉滑切，对 `window.__vfSeek(t)` 100% 确定可复现），并在 `window` 上暴露 `window.__vfSeek`、`window.__vfDuration = 7.5` 与 `window.__vfPlay`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[APP_DOMAIN]、[TAB_1]、[TAB_2]、[TAB_3]）、3 套 SaaS 演示预设（Meridian Ops、Veloce Cloud、Signal Desk）、3 套玻璃摄影棚主题（默认 Obsidian Slate `#080B12`、Midnight Cobalt `#070C18`、Porcelain Glass `#EEF2F7`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 显示于微缩工作区顶部的虚构 SaaS 产品名（默认：「子午云」）。展示于浏览器微缩仪表盘内并用作导出 WebM/PNG 文件名前缀的简短虚构 SaaS 品牌名。
- [APP_DOMAIN] — 显示于动态变形 URL 地址栏的虚构产品域名（默认：「app.meridian.io」）。不含协议前缀的简洁虚构域名，每个标签页自动追加对应小写路径段。
- [TAB_1] — 第一个浏览器标签名称（Analytics 数据概览 Bento）（默认：「Analytics」）。开场视图的简短 SaaS 工作区标签名。
- [TAB_2] — 第二个浏览器标签名称（Automations 工作流节点图）（默认：「Automations」）。第二推镜视图的简短 SaaS 工作区标签名。
- [TAB_3] — 第三个浏览器标签名称（Deployments 发布状态清单）（默认：「Deployments」）。第三视图的简短 SaaS 工作区标签名。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/browser-tab-zoom-transition-motion（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有标签名称、域名路径、仪表盘品牌与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

## 设计规范
### 配色
- 黑曜石板深幕 `#080B12` — 全出血 100dvh 利落黑曜石板摄影棚背景，辅以柔和环境光晕
- 磨砂玻璃窗壳 `#101624` — 悬浮玻璃浏览器窗口主体、顶部标签栏以及精致悬浮投影
- 微缩 Bento 卡片面 `#161E31` — 锐利微缩仪表盘 KPI 磁贴、曲线卡片、工作流节点与发布列表行
- 玻璃发丝描边 `#27334C` — 精密 `1px` 磨砂浏览器外框、地址栏描边与微缩 Bento 卡片分割线
- 电光靛蓝 `#6366F1` — 标签 1（Analytics）激活指示强调色、平滑趋势曲线描边及控制弹层主高亮
- 澄澈天青蓝 `#38BDF8` — 标签 2（Automations）工作流连线、实时信号光点与激活标签光泽
- 信号翡翠绿 `#10B981` — 标签 3（Deployments）健康在线状态徽章、可用率标签与代码抽屉复制确认色
- 极净雪白 `#F8FAFC` — 高对比度激活标签文字、微缩仪表盘核心 KPI 数值与工作区标题
- 沉静石板灰 `#94A3B8` — 未激活标签文字、URL 域名前缀、坐标轴刻度与次级指标说明

### 字体
- 浏览器标签名、仪表盘 KPI、卡片标题与控制弹层：Inter (OFL)，字重 400/500/600/700
- 动态变形 URL 地址栏、提交哈希、延迟读数与代码抽屉：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：全出血 `100vw x 100dvh` 黑曜石板（`#080B12`）舞台，零页面滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端悬浮磨砂玻璃浏览器窗口在 `1.00x` 基准缩放下居中占据约 74% 宽 × 70% 高，确保在 `1.18x` 戏剧性推镜缩放时（约 87% 宽 × 83% 高）四角圆润窗框、全部标签文字、URL 地址栏与微缩 Bento 卡片依然 100% 完整落在视口内零裁边。9:16 与 390x844 竖屏移动端自适应为利落竖版应用浏览器卡片（`1.00x` 约 90% 宽 × 72% 高，窄屏推镜上限平滑钳制在 `1.07x` 确保标签与卡片零横向裁切），清晰呈现 3 枚等宽标签（`>= 12px`）、紧凑 URL 地址栏、两列 KPI 卡片与核心 Bento 模块，并在悬浮胶囊上方预留 `>= 72px` 安全净空。右下角唯一折叠态悬浮操作胶囊距视口边缘 16px（高度 `<= 40px`）。
- 圆角：悬浮浏览器外框采用 `18px` 利落圆角并配 `1px` 顶部高光棱；滑移激活标签胶囊与 URL 地址栏采用 `10px` 圆角；微缩 Bento 仪表盘卡片采用 `12px` 圆角；状态徽章与右下角悬浮操作胶囊采用 `999px` 全胶囊圆角；深色磨砂玻璃控制/导出弹层采用 `16px` 圆角。
- 动效：严格由流逝秒数 `t` 驱动的确定性 60fps 7.5 秒无缝循环（450 帧，支持 0.5x–2.0x 变速），经由 `renderBrowserZoomFrame(ctx, w, h, t, config)` 纯函数计算并对外暴露 `window.__vfSeek(t)`，运用解析临界阻尼与轻欠阻尼弹性弹簧曲线令每次推镜、标签胶囊滑移与视图交叉滑切丝滑且 100% 可复现。
- 动效：关键第 0 帧即刻丰满清晰（0.00s–1.55s）：绝不允许开场空白或缩放过远！在 `t = 0.00s` 首帧，悬浮磨砂玻璃浏览器窗口即以 `1.00x` 比例锐利居中，清晰展示 3 枚标签（`Analytics` 激活、`Automations`、`Deployments`）、同步 URL 地址栏（`app.meridian.io/analytics`）以及完整的微缩 Analytics Bento 仪表盘（3 张数据一致的 KPI 卡片 + 平滑电光靛蓝曲线图 + 3 行获客渠道柱条）。
- 动效：推镜拉近与切换 1 —— Analytics 至 Automations（1.55s–2.65s）：虚拟镜头顺滑由 `1.00x` 推近至 `1.18x` 聚焦浏览器舞台（竖屏移动端自动限制在 `1.07x`），同时发光激活标签指示器以弹性曲线滑向 `Automations`，URL 地址栏路径精准过渡变形（`/analytics` → `/automations`），Automations 微缩 Bento 视图（3 节点实时工作流 `Webhook Trigger -> Enrich Lead -> Sync CRM` + 数据一致的 `99.94% Success` 与 `14 Active Flows` 卡片）自右侧以 `<= 2%` 弹性过冲顺滑切入。
- 动效：Automations 停留与切换 2 —— Automations 至 Deployments（2.65s–5.20s）：2.65s–4.10s 期间 Automations 清晰定格展示，天青色信号光点沿节点连线顺滑穿梭同时镜头轻柔回缓至 `1.12x`；4.10s–5.20s 镜头利落再次推至 `1.18x`，激活标签滑移至 `Deployments`，URL 变形为 `/deployments`，Deployments 微缩 Bento 视图（`v2.8.4 · Production Live`、`Build 18s`、`24 / 24 Regions` 以及 3 行绿色健康发布记录配短提交哈希且零公历日期）弹性滑入画面。
- 动效：Deployments 停留与无缝回环至 Analytics（5.20s–7.50s）：5.20s–6.45s 期间 Deployments 清晰定格并舒缓回拉至 `1.06x`；6.45s–7.50s 镜头顺滑退回 `1.00x`，标签胶囊滑回 `Analytics`，URL 恢复 `/analytics`，标签 1 Bento 仪表盘精准落位至 `t = 0.00s` 初帧实现无缝循环。遵循 `prefers-reduced-motion: reduce` 时确定性定格于 `t = 0.00s`（`1.00x` 居中 Analytics 浏览器窗），同时直接点击画布标签、拖轨、自定义输入与导出保持完全可用。
- 视觉风格：100% 程序化高 DPI HTML5 Canvas 2D 黑曜石板（`#080B12`）悬浮磨砂玻璃 SaaS 浏览器窗口：随当前激活标签柔和变幻的顶部环境光晕（靛蓝/天青/翡翠）、`1px` 顶部镜面玻璃高光、3 枚极简圆点窗控、带滑移玻璃胶囊的 3 标签栏、实时变形等宽 URL 地址栏以及三套细节考究的深色微缩 Bento 仪表盘（Analytics 面积曲线、Automations 节点工作流、Deployments 发布清单）。零真实浏览器商标、零商用笔记本硬件轮廓、零外部截图。

## 页面与区块
### 浏览器标签推镜切换转场动效 (`index.html`)
1. **全出血黑曜石板浏览器标签推镜舞台** — 视口在 100dvh 下直接展开为全出血利落黑曜石板舞台（`#080B12`），首屏绝无常驻顶栏、绝无常驻侧栏、绝无重型底部时间轴，也无页面页脚。在 1440x900 桌面端与专属竖屏 390x844 移动端均居中占据 >= 82% 视觉焦点，运行由 `window.__vfSeek(t)` 驱动的确定性 60fps HTML5 Canvas 2D 引擎 `renderBrowserZoomFrame(ctx, w, h, elapsedSec, config)`：（1）`ambientGlowLayer.ts` 绘制深邃黑曜石板氛围景深与克制的顶部径向柔光，随当前激活标签强调色丝滑过渡（电光靛蓝 `#6366F1` → 澄澈天青蓝 `#38BDF8` → 信号翡翠绿 `#10B981`；Alpha 导出模式下窗体投影外严格转为 `alpha=0` 真透明）；（2）`browserChromeLayer.ts` 绘制受虚拟镜头平滑缩放（桌面端 `1.00x -> 1.18x`，移动端 `1.00x -> 1.07x`）的锐利悬浮磨砂玻璃窗壳（`#101624`），配备极简柔和圆点窗控、呈现 [TAB_1]（`Analytics`）、[TAB_2]（`Automations`）、[TAB_3]（`Deployments`）的 3 标签条与弹簧滑移激活胶囊，以及同步锁图标 URL 地址栏精准过渡变形 `[APP_DOMAIN]/analytics` → `/automations` → `/deployments`，零文字重叠或路径滞后；（3）`tabViewsLayer.ts` 在裁切精准的浏览器视口内以阻尼弹性弹簧水平交叉滑切三套数学一致的微缩 SaaS Bento 仪表盘：标签 1（Analytics）呈现 `[BRAND] Overview`、3 张不重复 KPI 卡片（`Active Users 48.2K`、`Conversion 6.4%`、`P95 Latency 42ms`）、平滑发光电光靛蓝面积曲线图与 3 行流量分布卡；标签 2（Automations）呈现 3 节点工作流画布（`Webhook Trigger` → `Enrich Lead` → `Sync CRM`）配天青流动信号脉冲及 `14 Active Flows` 与 `99.94% Success` 指标卡；标签 3（Deployments）呈现绿色发布列表（`v2.8.4 · Live · 18s build`、`v2.8.3 · Archived · 21s build`、`v2.8.2 · Archived · 19s build`）配 `24 / 24 Edge Regions` 与 `99.99% Uptime` Bento 卡片，严禁出现公历日期或年份。点击画布内任意 3 枚标签即丝滑跳转至对应标签展示帧，空格键切换播放/暂停。
   布局：固定 `100vw x 100dvh` 黑曜石板（`#080B12`）容器（`overflow-hidden`），居中承载 DPR 缩放 HTML5 Canvas 并占据 >= 82% 视觉焦点，1440x900 桌面端与 390x844 竖屏移动端（利落竖版浏览器卡片，3 等宽标签 `>= 12px`，推镜零横向裁切，悬浮胶囊上方预留 `>= 72px` 安全净空）全程零滚动。
   动效：加载即自动播放由 `window.__vfSeek(t)` 控制的 60fps 确定性 7.5s 浏览器标签推镜循环，第 0 帧 `1.00x` 清晰聚焦标签 1，含丝滑 `1.18x` 推镜、弹簧标签胶囊滑移、同步 URL 变形、弹性水平 Bento 交叉滑切、点击切标签与空格键播放/暂停。
2. **右下角折叠悬浮微型操作胶囊** — 首屏加载时唯一可见的常驻 UI 控件，是固定于右下角的一枚极简折叠态磨砂石板胶囊（高度 36px–40px，严格 `<= 40px`），外层固定包裹节点带有 `data-vf-stage-chrome` 属性以便自动缩略图与悬停视频保持纯粹产品画面，同时实时访客保持完全可交互。采用深色磨砂玻璃材质（`rgba(16,22,36,0.90)`、`backdrop-blur-xl`、`1px rgba(148,163,184,0.22)` 细描边、`#F8FAFC` 文字），内置 5 枚 Lucide 控件（sm+ 桌面端图标 + 短标签，`< 480px` 移动端纯图标紧凑排布宽度 `<= 210px`）：（1）Play / Pause 播放暂停（`Space` 快捷键）；（2）Audio Mute / Unmute 音效开关（手势触发的程序化柔和 UI 标签点击与清脆玻璃滑动轻响，配 `Volume2`/`VolumeX` 指示）；（3）Controls 控制（切换悬浮控制与时间轴弹层）；（4）Export 导出（直达画幅与 60fps WebM / 2x PNG 导出区）；（5）Code 代码（滑出右侧多引擎代码抽屉）。激活按钮以电光靛蓝（`#6366F1`）配纯白字高亮。页面任意位置严格零出现 `VibeFather` 或 `Template by VibeFather` 字样。
   布局：`fixed bottom-4 right-4 z-30` 包裹 `data-vf-stage-chrome`，`inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full`，高度严格 `<= 40px`，390x844 移动端紧凑纯图标布局且零横向溢出。
   动效：130ms 清脆弹簧按压回弹（`scale 0.97`）配靛蓝聚焦光晕。
3. **按需玻璃主题、标签文案与导出弹层** — 初始加载严格关闭。点击 Controls 或 Export 在右下角胶囊上方展开深色磨砂玻璃弹层（`w-[360px] max-w-[calc(100vw-24px)]`、`max-h-[min(80dvh,640px)]` 内部纵向滚动，支持关闭按钮、外部点击或 `Esc` 关闭，整体包裹于 `data-vf-stage-chrome` 内）。包含：（1）画幅切换器——`16:9`（1920x1080）、`9:16`（1080x1920）、`1:1`（1080x1080）与 `Alpha`（1920x1080 透明外画布便于后期合成）；（2）玻璃摄影棚主题选择器——3 套精选配色（默认 `Obsidian Slate` `#080B12`、`Midnight Cobalt` `#070C18`、`Porcelain Glass` 浅色摄影棚 `#EEF2F7` 配清透白玻璃窗）；（3）自定义 SaaS 浏览器文案编辑器——实时更新 60fps 画布与 URL 栏的 [BRAND]（`子午云`）、[APP_DOMAIN]（`app.meridian.io`）、[TAB_1]（`Analytics`）、[TAB_2]（`Automations`）与 [TAB_3]（`Deployments`）输入框，附 3 套一键产品演示预设（Meridian Ops、Veloce Cloud、Signal Desk）与快捷跳转标签芯片（Tab 1、Tab 2、Tab 3）；（4）时间轴、倍速与镜头推近深度——确定性时间轴拖轨滑块（0.00s–7.50s，实时显示如 `F150 / 450` 帧号，直连 `window.__vfSeek`）、倍速滑块（0.5x–2.0x）以及镜头推近幅度滑块（1.05x–1.24x）；（5）手势触发 Web Audio 标签点击音效开关（「UI Tab SFX: Off / On」），严格在用户点击后初始化 `AudioContext`，纯代码合成柔和清脆的高 Q 触感 UI 标签点击与玻璃微滑声并精准同步每次切页时刻（零外部音频文件，暂停自动静音）；（6）真实浏览器离线导出——主按钮「Export 60fps WebM」（离屏 `HTMLCanvasElement` + `captureStream(60)` + `MediaRecorder` VP9/VP8 渲染完整 7.5s 450 帧循环，带进度条并按 [BRAND] 自动下载 `.webm`）与「Export 2x PNG」（2 倍分辨率捕获当前确定性帧，Alpha 模式下保留 `alpha=0` 真透明）。
   布局：`fixed bottom-16 right-4 z-40` 深色玻璃面板（`bg-[#101624]/96 backdrop-blur-2xl border border-[#94A3B8]/20 rounded-2xl p-4 shadow-2xl text-[#F8FAFC]`），包裹于 `data-vf-stage-chrome` 内，触控热区 >= 36px。
   动效：以右下角为原点，200ms `cubic-bezier(0.22, 1, 0.36, 1)` 顺滑展开。
4. **按需多引擎右侧滑出代码抽屉** — 初始加载严格关闭。点击右下角胶囊中的 Code 按钮，自右侧滑出深石板代码抽屉（`w-[520px] max-w-[100vw]`、`z-40`，支持关闭键、遮罩点击或 `Esc` 关闭，标注 `data-vf-stage-chrome`），提供三个与当前 [BRAND]、[APP_DOMAIN]、[TAB_1]、[TAB_2]、[TAB_3]、玻璃摄影棚主题、推镜幅度、倍速与画幅实时同步的一键复制标签页：（1）`React / Motion`——模块化 React + `motion/react` + Canvas 2D 悬浮浏览器标签推镜切换组件，内置确定性时间属性与弹性弹簧滑切；（2）`GSAP`——绑定 `window.__vfSeek(t)` 的确定性 GSAP 时间轴 + Canvas 2D 镜头缩放与 URL 变形模块，采用本地 ES 模块导入（零外部 CDN 链接）；（3）`Plain HTML`——完全自包含的单文件原生 HTML + CSS + Canvas 2D 浏览器标签推镜切换转场，内置确定性寻帧引擎且零外部脚本或 CDN URL。采用清晰 JetBrains Mono 等宽排版并配「Copy Code」→「Copied」信号翡翠绿（`#10B981`）勾选确认。
   布局：`fixed inset-y-0 right-0 z-40 flex flex-col bg-[#0B101C]/97 backdrop-blur-2xl border-l border-[#94A3B8]/18 text-[#F8FAFC]`，配备吸顶标签栏与独立滚动 JetBrains Mono 代码视口。
   动效：220ms `cubic-bezier(0.22, 1, 0.36, 1)` 水平滑入并叠加柔和黑曜遮罩。

## 素材
- font：通过 `@fontsource/inter` 与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管 Inter（400/500/600/700）与 JetBrains Mono（400/500）。零外部字体 CDN 链接。
- icon：安装 `lucide-react`（ISC）用于悬浮胶囊、控制弹层与代码抽屉中的 Play、Pause、Volume2、VolumeX、SlidersHorizontal、Download、Code2、Copy、Check、X、Globe 与 Layers 图标。
- image：100% 程序化高 DPI HTML5 Canvas 2D 悬浮磨砂玻璃浏览器窗、滑移激活标签胶囊、动态变形 URL 栏及三套深色微缩 SaaS Bento 仪表盘（Analytics 面积曲线、Automations 节点工作流、Deployments 发布清单）。零外部截图、零浏览器商标、零商用笔记本硬件轮廓。
- video：100% 客户端离线导出，通过离屏 `HTMLCanvasElement`、`captureStream(60)` 与 `MediaRecorder`（VP9/VP8 WebM）及 2x PNG `toBlob()` 在浏览器本地生成并下载。

## 禁忌事项
- 首屏加载时绝不允许出现常驻顶部标题栏、常驻侧栏、常驻重型底部时间轴或页面页脚；全出血黑曜石板（#080B12）100dvh 舞台必须将悬浮浏览器窗口居中占据 >= 82% 视觉焦点，且仅保留右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 <= 40px）。
- 严禁在 `t = 0.00s–0.80s` 出现空白窗框、骨架屏或尚未淡入的空舞台：悬浮玻璃浏览器窗口、3 枚利落标签（`Analytics`、`Automations`、`Deployments`）、同步 URL 地址栏以及完整的 Analytics 微缩 Bento 仪表盘必须在第 0 帧即清晰锐利呈现。
- 严禁让 `1.18x` 推镜缩放在 1440x900 桌面端或 390x844 移动端将标签页、URL 文字或圆角外框裁出视口外（窄屏竖版移动端推镜平滑钳制于 `<= 1.07x`），并确保 URL 地址栏路径与激活标签指示器始终与当前 Bento 视图 100% 同步且零重复或矛盾指标。
- 界面、悬浮胶囊、画布、弹层与可复制代码片段中严格零出现 `VibeFather` 或 `Template by VibeFather` 字符串（本纯动效舞台视觉上省略 [CREDIT]），且任何位置禁止出现 `Vibe Motion` 措辞。
- 严禁使用真实浏览器品牌、真实 SaaS 公司名称或高辨识度商用笔记本电脑硬件外观轮廓，且严禁在仪表盘时间戳或发布行中显示任何公历日期或年份。
- 禁止任何后端接口、远程 API 端点、统计脚本或运行时外部 HTTP 请求。
- 严禁在 `index.html`、TypeScript 源码或可复制的 `React / Motion`、`GSAP`、`Plain HTML` 代码标签页中出现任何外部 CDN URL（禁止 fonts.googleapis、fonts.gstatic、unpkg、jsdelivr 或 cdnjs 链接）。
- 严禁在任何位置使用 `href='./'` 或裸目录链接；交互操作仅使用 `<button>` 元素或 `href='#'`。
- 生产构建禁用 Source Map（在 `vite.config.ts` 中配置 `build.sourcemap: false`），并保持 `dist/` 体积远低于 20 MB。
- 严禁在首屏加载时自动播放 Web Audio；必须在用户显式点击音频静音/开启按钮后才初始化 `AudioContext`，且禁止加载外部 `.mp3`/`.wav` 文件。
- 严禁结合 `clip-path: inset(...)` 与 `IntersectionObserver` 隐藏元素；确保 1440x900 桌面端与 390x844 竖屏移动端均零控制台报错、移动端呈现利落竖版浏览器卡片（标签与 URL 字号 `>= 12px`、悬浮胶囊上方预留 `>= 72px` 安全净空）且零横向溢出。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/browser-tab-zoom-transition-motion · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
