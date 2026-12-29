> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 支付成功小票动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血暖调亚麻纸（`#F6F3EC`）60fps 确定性金融科技支付成功确认动效，呈现原创精密拉丝石墨读卡槽外壳（`#1E2126`）、律动翡翠绿感应波纹环（`#0F9D6E`），以及一张从槽口顺滑向下滑出的锯齿状热敏纸质小票（`#FFFDF8`），逐步展开逐项消费明细、授权编码、程序化条形码，并利落盖下带弹簧纸张微回弹的倾斜翡翠绿橡皮印章（[STAMP_TEXT]，默认 `PAID · VERIFIED`）。在 `t = 0.00s` 首帧，精密拉丝读卡槽、翡翠状态指示灯以及印有 [BRAND]（默认 `科瓦烘焙`）与醒目等宽总额 [AMOUNT] · [STATUS_LABEL]（默认 `$148.00 · APPROVED`）的清晰热敏小票即已居中定格、饱满锐利——绝不以空白画布开场。在 `window.__vfSeek(t)` 驱动的 7.5 秒确定性无缝循环中，非接触波纹脉冲律动、细腻步进式热敏走纸将小票向下推展至完整明细，双线复古印章利落盖于右下角伴随微幅纸张回弹，最后通过双纸衔接无痕回到第 0 帧且全程无空白间隙。首屏加载时仅展示占据 >= 82% 视觉焦点的实时 60fps 小票舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：金融科技创始人、结账流产品设计师、电商团队、独立 SaaS 开发者以及追求温润触感支付确认体验的动效导演。
- 目标：在 `t = 0.00s` 首帧即刻交付极具触感与博物馆级精度的 60fps 支付成功小票动效，支持 `window.__vfSeek(t)` 确定性逐帧寻帧、翡翠非接触感应环脉冲、锯齿热敏小票顺滑出纸、带微回弹的橡皮印章 `PAID · VERIFIED` 落印、带静音开关的手势触发热敏打印与和弦叮咚 Web Audio 声效、实时自定义商户/金额/明细输入、3 套触感纸面配色、时间轴拖轨、真实浏览器离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：温润触感金融精密美学——典藏织纹亚麻底面、精密铣削石墨金属槽口、锯齿撕裂边棉质热敏纸、深邃翡翠核验油墨与克制的机械温度。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/plus-jakarta-sans/500.css`、`600.css`、`700.css`、`800.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义展示体、无衬线体与等宽字体令牌。绘制 Canvas 2D 小票排版前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧等宽数字锐利清晰。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/receipt.ts`、`src/engine/linenTexture.ts`、`src/engine/timeline.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/readerSlotLayer.ts`、`src/engine/layers/receiptPaperLayer.ts`、`src/engine/layers/inkStampLayer.ts`、`src/audio/receiptSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/ReceiptStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderReceiptFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 7.5)` 驱动（450 帧 = 7.5s 60fps 无缝循环，支持 0.5x–2.0x 变速；在 `linenTexture.ts` 中一次性预生成精微确定性织纹亚麻与纸纤维离屏瓦片，确保渲染稳锁 60fps 且对 `window.__vfSeek(t)` 100% 可复现），并在 `window` 上暴露 `window.__vfSeek`、`window.__vfDuration = 7.5` 与 `window.__vfPlay`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[AMOUNT]、[STATUS_LABEL]、[STAMP_TEXT]、[RECEIPT_CODE]）、默认 3 条消费明细（单品意式浓缩礼盒 $76.00、手作陶瓷手冲壶 $54.00、保温随行咖啡杯 $18.00）、3 套结账场景预设（科瓦烘焙 $148.00、素陶器物 $264.00、迅影工坊 Pro $89.00）、3 套触感纸面配色（默认 Warm Linen `#F6F3EC`、Porcelain Studio `#F7F7F5`、Graphite Night `#14161A`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 印制于热敏小票顶部的虚构商户名称（默认：「科瓦烘焙」）。展示于小票顶部并用作导出 WebM/PNG 文件名前缀的简短虚构商户或工坊名。
- [AMOUNT] — 以粗体等宽货币数字展示的主支付金额（默认：「$148.00」）。从第 0 帧即醒目呈现的格式化交易总额（如 `$148.00` 或 `¥148.00`）。
- [STATUS_LABEL] — 紧邻金额展示的精炼支付状态词（默认：「APPROVED」）。展示于翡翠绿确认胶囊内的简短核验词（如 `APPROVED`、`已支付`、`核验通过`）。
- [STAMP_TEXT] — 蚀刻于倾斜橡皮印章内的核验印文（默认：「PAID · VERIFIED」）。核验落印阶段盖于热敏纸面的清晰印章文字。
- [RECEIPT_CODE] — 脱敏终端授权编码与卡号尾号行（默认：「AUTH #8492-KV · CARD •••• 4019」）。虚构交易授权码与后四位脱敏卡号（严禁包含公历日期或年份）。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/animated-payment-success-receipt（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有商户名、金额、明细、印章与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

## 设计规范
### 配色
- 暖调亚麻画布 `#F6F3EC` — 全出血 100dvh 舞台底色，带精微程序化织纹亚麻纤维质感
- 热敏棉质纸白 `#FFFDF8` — 利落哑光锯齿小票纸面，带顶部出纸口真实投射暗影与细腻纸纹
- 暖纸投影米灰 `#E7E0D3` — 柔和纸边环境漫射色调、虚线撕纸孔与折痕微高光
- 拉丝石墨读卡槽 `#1E2126` — 精密铣削极简读卡器外壳，带细腻金属倒角高光
- 槽口深腔墨黑 `#0D0F12` — 内凹热敏出纸槽口，在滑出的小票顶缘投下真实接触阴影
- 翡翠核验印墨 `#0F9D6E` — 非接触脉冲波纹环、支付通过徽章、清晰勾选图标与倾斜橡皮印章 `PAID · VERIFIED`
- 薄荷微光晕 `#34D399` — 柔和内层感应波纹高光与终端就绪 LED 呼吸光晕
- 意式深烘墨黑 `#181715` — 醒目等宽支付总额（`$148.00`）、商户字标、清晰明细数字及右下角操作胶囊外壳
- 热敏柔和石板灰 `#6B675E` — 小票辅助元信息、明细项目描述、小计/税费标签与等宽授权编码

### 字体
- 主支付金额与商户字标：Plus Jakarta Sans (OFL)，字重 600/700/800
- 消费明细描述、控制弹层输入框与胶囊标签：Inter (OFL)，字重 400/500/600
- 等宽货币金额、授权编码、核验印章与代码抽屉：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：全出血 `100vw x 100dvh` 暖调亚麻（`#F6F3EC`）纯工作室舞台，零页面滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端精密读卡槽外壳（宽约 `460px`、修长建筑比例高约 `88px`，含内凹出纸缝、触感状态 LED 与柔和拉丝铝倒角）稳居垂直中线偏上，清晰锯齿热敏纸小票（宽约 `388px`，完整展开高约 `530px`）垂直悬垂居中于其正下方，占据约 82% 纵向视觉重心并在左右留出从容亚麻画廊留白。9:16 与 390x844 竖屏移动端读卡槽优雅缩放至约 `336px` 宽、小票约 `292px` 宽，等宽明细字号 `>= 12px`，边缘零裁切，并在右下角紧凑悬浮胶囊（距边 16px、高度 `<= 40px`）上方保留 `>= 76px` 安全净空。
- 圆角：拉丝石墨读卡器外壳采用 `18px` 精加工圆角配 `999px` 内凹出纸槽与感应波纹环；小票顶部采用 `4px` 利落纸角并过渡至底部精准几何三角锯齿撕裂边；翡翠核验胶囊与右下角悬浮操作胶囊采用 `999px` 全胶囊；控制/导出弹层采用 `16px` 圆角；预设、输入框与代码标签页采用 `8px` 圆角。
- 动效：严格由流逝秒数 `t` 驱动的确定性 60fps 7.5 秒无缝循环（450 帧，支持 0.5x–2.0x 变速），经由 `renderReceiptFrame(ctx, w, h, t, config)` 纯函数计算并对外暴露 `window.__vfSeek(t)`，将细腻步进热敏走纸缓动与物理阻尼弹簧回弹自然结合。
- 动效：关键第 0 帧即刻丰满锁定（0.00s–1.25s）：绝不允许开场为空槽或空白亚麻纸！在 `t = 0.00s` 首帧，精密拉丝石墨读卡槽与清晰锯齿热敏小票即已滑出至 64% 深度——醒目展示极简几何商户徽记、[BRAND]（`科瓦烘焙`）、位于翡翠绿胶囊内的粗体等宽总额 [AMOUNT] · [STATUS_LABEL]（`$148.00 · APPROVED`）、首条消费明细，以及沿读卡器唇缘律动扩散的翡翠绿感应波纹弧。
- 动效：阶段 2 —— 触感微步进热敏走纸（1.25s–3.05s）：双层同心翡翠非接触波纹收敛为稳态就绪指示灯，热敏纸小票伴随细腻滚轮步进节奏从 64% 顺滑推展至 100% 完整长度，逐层展开全部三条消费明细、虚线热敏撕裂分隔线、等宽小计/服务费/合计账栏、脱敏 [RECEIPT_CODE]（`AUTH #8492-KV · CARD •••• 4019`）及锯齿底边上方清晰的确定性一维条形码。
- 动效：阶段 3 —— 橡皮油墨核验章落印（3.05s–4.50s）：在 `t = 3.20s`，一枚呈 -8° 倾斜的双边框典藏翡翠印章（[STAMP_TEXT]，`PAID · VERIFIED`）配清晰矢量勾选图标利落盖在小票右下纸面——140ms 内由 1.24x 压印收敛至 1.00x 并呈现微粒油墨肌理，触发垂挂纸张 3px 阻尼垂直弹簧微震与柔和翡翠涟漪光晕。
- 动效：阶段 4 —— 画廊静赏与无缝双纸衔接复位（4.50s–7.50s）：4.50s 至 5.95s 完整盖章小票从容静定，细微顶光掠过石墨金属槽面；5.95s 至 7.50s 已完成小票沿顶部虚线撕口优雅脱离并向下柔和淡出，同时下一张崭新小票自槽口同步滑出接续，至 `t = 7.50s` 与 `t = 0.00s` 像素级无缝衔接且全程零空白帧。遵循 `prefers-reduced-motion: reduce` 时确定性定格于 `t = 4.90s`（完整明细加清晰 `PAID · VERIFIED` 印章），时间轴拖轨、文案输入与导出保持完全可用。
- 视觉风格：100% 程序化高 DPI HTML5 Canvas 2D 触感金融纸品构图：细腻织纹暖调亚麻背景（`#F6F3EC`）、带线性高光倒角的拉丝石墨铝制读卡槽（`#1E2126`）、脉冲翡翠非接触波纹弧（`#0F9D6E`）、带真实顶槽环境光遮蔽渐变的锯齿热敏纸（`#FFFDF8`）、细点虚线分隔、程序化一维条形码与微肌理典藏橡皮印章。零外部照片、零位图、零真实卡组织标识。

## 页面与区块
### 支付成功小票动效 (`index.html`)
1. **全出血暖调亚麻触感支付小票舞台** — 视口在 100dvh 下直接展开为全出血暖调亚麻工作室舞台（`#F6F3EC`），首屏绝无常驻顶栏、绝无常驻侧栏、绝无重型底部时间轴，也无页面页脚。在 1440x900 桌面端与专属竖屏 390x844 移动端均居中占据 >= 82% 视觉焦点，运行由 `window.__vfSeek(t)` 驱动的确定性 60fps HTML5 Canvas 2D 引擎 `renderReceiptFrame(ctx, w, h, elapsedSec, config)`：（1）`linenTexture.ts` 预渲染细腻无缝织纹亚麻纤维画布纹理（Alpha 导出模式下自动跳过以输出 `alpha=0` 真透明背景）并辅以柔和顶光暗角；（2）`readerSlotLayer.ts` 绘制原创极简精铣拉丝石墨读卡槽外壳（`#1E2126`），含横向金属丝纹、顶部倒角高光、微亮翡翠绿就绪 LED、绕极简矢量刷卡图标平滑扩散的同心感应波纹环，以及自然裁切滑出纸页的内凹深影出纸缝（`#0D0F12`）；（3）`receiptPaperLayer.ts` 绘制垂挂于槽口下的暖白锯齿热敏小票（`#FFFDF8`），带真实落地投影、槽口下缘环境光遮蔽渐变、精准三角锯齿撕纸底边、商户标头（[BRAND]，默认 `科瓦烘焙`）配极简几何菱形徽记、从 `t = 0.00s` 即清晰呈现的粗体等宽总额（[AMOUNT]，默认 `$148.00`）与带勾选图标的翡翠 [STATUS_LABEL]（`APPROVED`）胶囊、三条对齐工整的消费明细（单品意式浓缩礼盒 ×2 · $76.00、手作陶瓷手冲壶 · $54.00、保温随行咖啡杯 · $18.00）、虚线撕纸分隔线、脱敏 [RECEIPT_CODE]（`AUTH #8492-KV · CARD •••• 4019`）与锐利程序化一维条形码，全程严禁出现公历日期或年份；（4）`inkStampLayer.ts` 落印 -8° 倾斜的双线翡翠油墨核验章（[STAMP_TEXT]，默认 `PAID · VERIFIED`），具细腻油墨微粒肌理与弹簧纸张回弹。点击小票可由感应脉冲重播，空格键切换播放/暂停。
   布局：固定 `100vw x 100dvh` 暖调亚麻（`#F6F3EC`）容器（`overflow-hidden`），居中承载 DPR 缩放 HTML5 Canvas 并占据 >= 82% 视觉焦点，1440x900 桌面端与 390x844 竖屏移动端（缩放约 `336px` 读卡槽 + 约 `292px` 小票，明细字号 `>= 12px`，悬浮胶囊上方预留 `>= 76px` 安全净空）全程零滚动。
   动效：加载即自动播放由 `window.__vfSeek(t)` 控制的 60fps 确定性 7.5s 触感支付小票循环，第 0 帧即饱满呈现 `$148.00 · APPROVED`，继以翡翠感应环脉冲、步进走纸出票、弹簧微震落印、点击重播与空格键播放/暂停。
2. **右下角折叠悬浮微型操作胶囊** — 首屏加载时唯一可见的常驻 UI 控件，是固定于右下角的一枚极简折叠态意式墨黑胶囊（高度 36px–40px，严格 `<= 40px`），外层固定包裹节点带有 `data-vf-stage-chrome` 属性以便自动缩略图与悬停视频保持纯粹视觉，同时实时访客保持完全可交互。采用哑光意式深烘墨黑材质（`rgba(24,23,21,0.92)`、`backdrop-blur-xl`、`1px rgba(255,253,248,0.16)` 细腻描边、暖白 `#FFFDF8` 文字），内置 5 枚 Lucide 控件（sm+ 桌面端图标 + 短标签，`< 480px` 移动端纯图标紧凑排布宽度 `<= 210px`）：（1）Play / Pause 播放暂停（`Space` 快捷键）；（2）Audio Mute / Unmute 音效开关（手势触发的程序化热敏打印微步声、柔和落印沉闷轻响与温润核验和弦叮咚开关，配 `Volume2`/`VolumeX` 指示）；（3）Controls 控制（切换悬浮控制与时间轴弹层）；（4）Export 导出（直达画幅与 60fps WebM / 2x PNG 导出区）；（5）Code 代码（滑出右侧多引擎代码抽屉）。激活按钮以翡翠核验印墨（`#0F9D6E`）配纯白字锐利高亮。页面任意位置严格零出现 `VibeFather` 或 `Template by VibeFather` 字样。
   布局：`fixed bottom-4 right-4 z-30` 包裹 `data-vf-stage-chrome`，`inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full`，高度严格 `<= 40px`，390x844 移动端紧凑纯图标布局且零横向溢出。
   动效：120ms 清脆弹簧卡位按压回弹（`scale 0.97`）配翡翠聚焦框。
3. **按需小票文案定制、配色与导出弹层** — 初始加载严格关闭。点击 Controls 或 Export 在右下角胶囊上方展开温润炭黑弹层（`w-[360px] max-w-[calc(100vw-24px)]`、`max-h-[min(80dvh,640px)]` 内部纵向滚动，支持关闭按钮、外部点击或 `Esc` 关闭，整体包裹于 `data-vf-stage-chrome` 内）。包含：（1）画幅切换器——`16:9`（1920x1080）、`9:16`（1080x1920）、`1:1`（1080x1080）与 `Alpha`（1920x1080 透明外画布便于叠加于结账界面）；（2）触感表面配色方案——3 套精调材质（默认 `Warm Linen` 暖亚麻 `#F6F3EC` 配拉丝石墨槽与翡翠墨、`Porcelain Studio` 洁净素瓷 `#F7F7F5` 配阳极氧化银槽与蓝翠核验、`Graphite Night` 暗调工作室 `#14161A` 配黑曜石槽与暖象牙小票）；（3）自定义小票文案编辑器——实时更新 60fps 画布的 [BRAND]（`科瓦烘焙`）、[AMOUNT]（`$148.00`）、[STATUS_LABEL]（`APPROVED`）、[STAMP_TEXT]（`PAID · VERIFIED`）与 [RECEIPT_CODE]（`AUTH #8492-KV · CARD •••• 4019`）输入框，附 3 套一键结账预设（科瓦烘焙 · $148.00、素陶器物 · $264.00、迅影工坊 Pro · $89.00）；（4）时间轴与倍速——确定性时间轴拖轨滑块（0.00s–7.50s，实时显示如 `F090 / 450` 帧号，直连 `window.__vfSeek`）与倍速滑块（0.5x–2.0x）；（5）手势触发 Web Audio 打印与叮咚音效开关（「Thermal & Chime SFX: Off / On」），严格在用户点击后初始化 `AudioContext`，纯代码合成走纸期间细腻高频热敏步进轻响、落印瞬间的阻尼软闷声与支付通过时的温润大九和弦钟声（零外部音频文件，暂停自动静音）；（6）真实浏览器离线导出——主按钮「Export 60fps WebM」（离屏 `HTMLCanvasElement` + `captureStream(60)` + `MediaRecorder` VP9/VP8 渲染完整 7.5s 450 帧循环，带进度条并按 [BRAND] 自动下载 `.webm`）与「Export 2x PNG」（2 倍分辨率捕获当前确定性帧，Alpha 模式下保留 `alpha=0` 真透明）。
   布局：`fixed bottom-16 right-4 z-40` 深意式炭黑弹层（`bg-[#181715]/96 backdrop-blur-2xl border border-[#FFFDF8]/14 rounded-2xl p-4 shadow-2xl text-[#FFFDF8]`），包裹于 `data-vf-stage-chrome` 内，触控热区 >= 36px。
   动效：以右下角为原点，190ms `cubic-bezier(0.22, 1, 0.36, 1)` 利落展开。
4. **按需多引擎右侧滑出代码抽屉** — 初始加载严格关闭。点击右下角胶囊中的 Code 按钮，自右侧滑出深炭色代码抽屉（`w-[520px] max-w-[100vw]`、`z-40`，支持关闭键、遮罩点击或 `Esc` 关闭，标注 `data-vf-stage-chrome`），提供三个与当前 [BRAND]、[AMOUNT]、[STATUS_LABEL]、[STAMP_TEXT]、[RECEIPT_CODE]、触感配色、倍速与画幅实时同步的一键复制标签页：（1）`React / Motion`——模块化 React + `motion/react` + Canvas 2D 支付成功小票组件，内置确定性时间属性、感应波纹、热敏走纸与弹簧落印；（2）`GSAP`——绑定 `window.__vfSeek(t)` 的确定性 GSAP 时间轴 + Canvas 2D 小票渲染模块，采用本地 ES 模块导入（零外部 CDN 链接）；（3）`Plain HTML`——完全自包含的单文件原生 HTML + CSS + Canvas 2D 支付确认小票动效，内置确定性寻帧引擎且零外部脚本或 CDN URL。采用清晰 JetBrains Mono 等宽排版并配「Copy Code」→「Copied」翡翠核验印墨（`#0F9D6E`）勾选确认。
   布局：`fixed inset-y-0 right-0 z-40 flex flex-col bg-[#141311]/97 backdrop-blur-2xl border-l border-[#FFFDF8]/12 text-[#FFFDF8]`，配备吸顶标签栏与独立滚动 JetBrains Mono 代码视口。
   动效：220ms `cubic-bezier(0.22, 1, 0.36, 1)` 水平滑入并叠加柔和炭墨遮罩。

## 素材
- font：通过 `@fontsource/plus-jakarta-sans`、`@fontsource/inter` 与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管 Plus Jakarta Sans（500/600/700/800）、Inter（400/500/600）与 JetBrains Mono（400/500/600）。零外部字体 CDN 链接。
- icon：安装 `lucide-react`（ISC）用于悬浮胶囊、控制弹层与代码抽屉中的 Play、Pause、Volume2、VolumeX、SlidersHorizontal、Download、Code2、Copy、Check、X、Receipt 与 Sparkles 图标。
- image：100% 程序化高 DPI HTML5 Canvas 2D 暖调亚麻棉纤背景、拉丝石墨极简读卡槽外壳、翡翠非接触波纹弧、锯齿热敏纸、程序化一维条形码与双线橡皮核验印章。零外部位图或商标支付标识。
- video：100% 客户端离线导出，通过离屏 `HTMLCanvasElement`、`captureStream(60)` 与 `MediaRecorder`（VP9/VP8 WebM）及 2x PNG `toBlob()` 在浏览器本地生成并下载。

## 禁忌事项
- 首屏加载时绝不允许出现常驻顶部标题栏、常驻侧栏、常驻重型底部时间轴或页面页脚；全出血暖调亚麻（#F6F3EC）100dvh 舞台必须将极简读卡槽与锯齿小票居中占据 >= 82% 视觉焦点，且仅保留右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 <= 40px）。
- 严禁在 `t = 0.00s–1.20s` 出现空白亚麻画布、空读卡槽或未印出的隐藏纸面：拉丝石墨读卡槽、脉冲翡翠感应环、商户字标与醒目 `$148.00 · APPROVED` 锯齿纸质小票必须在第 0 帧即生动构图、锐利清晰。
- 严禁在循环复位阶段留下空白画布间隙：已完成小票离场的同时下一张小票必须同步自槽口滑出，确保 `t = 7.50s` 与 `t = 0.00s` 无缝衔接。
- 界面、悬浮胶囊、画布、弹层与可复制代码片段中严格零出现 `VibeFather` 或 `Template by VibeFather` 字符串（本纯动效舞台视觉上省略 [CREDIT]），且任何位置禁止出现 `Vibe Motion` 措辞。
- 严禁引用真实支付机构、银行、卡组织或高辨识度商用 POS 硬件轮廓，且严禁在小票或界面任意位置显示公历日期或年份。
- 禁止任何后端接口、远程 API 端点、统计脚本或运行时外部 HTTP 请求。
- 严禁在 `index.html`、TypeScript 源码或可复制的 `React / Motion`、`GSAP`、`Plain HTML` 代码标签页中出现任何外部 CDN URL（禁止 fonts.googleapis、fonts.gstatic、unpkg、jsdelivr 或 cdnjs 链接）。
- 严禁在任何位置使用 `href='./'` 或裸目录链接；交互操作仅使用 `<button>` 元素或 `href='#'`。
- 生产构建禁用 Source Map（在 `vite.config.ts` 中配置 `build.sourcemap: false`），并保持 `dist/` 体积远低于 20 MB。
- 严禁在首屏加载时自动播放 Web Audio；必须在用户显式点击音频静音/开启按钮后才初始化 `AudioContext`，且禁止加载外部 `.mp3`/`.wav` 文件。
- 严禁结合 `clip-path: inset(...)` 与 `IntersectionObserver` 隐藏元素；确保 1440x900 桌面端与 390x844 竖屏移动端均零控制台报错、移动端居中呈现工整小票比例（明细字号 `>= 12px`、悬浮胶囊上方预留 `>= 76px` 安全净空）且零横向溢出。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/animated-payment-success-receipt · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
