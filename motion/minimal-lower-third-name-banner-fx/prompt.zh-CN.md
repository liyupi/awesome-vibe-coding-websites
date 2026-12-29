> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 极简瑞士风人物字幕条动效

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为 [SPEAKER_NAME]（[BRAND] [SPEAKER_ROLE]，章节眉标「[SHOW_TAG]」，地点「[LOCATION_TAG]」，瑞士强调色 [ACCENT_HEX]）构建一款纯展台 60fps 确定性广播与纪录片人物底栏（Lower Third）叠加动效工作室，暴露 renderAt(ctx, width, height, tSeconds, config) 与 window.__VF_RENDER_AT__(t)。精准的垂直强调柱与 1px 基准细线利落绘制展开，配合基线遮罩错落浮现的动态发言人姓名与头衔，在 t=0.7s 时即达到完全清晰可读（且自 t=0.4s 起已呈鲜明主体构图）。支持实时编辑发言人/头衔/机构/眉标/强调色、一键切换透明 Alpha 棋盘格 / 演播室暗灰 / 典藏纸面预览、版式切换（编辑卡片 / 纯净细线 / 居中纪录片）、带真实透明通道的无水印本地 60fps WebM 与 2x PNG 导出，以及收纳于单一右下角 data-vf-stage-chrome 浮动胶囊内的 Web / HyperFrames / Remotion 代码标签页。

- 目标受众：纪录片导演、视频论文作者、广电后期动效师、大会主办方与设计工作室，用于制作锐利克制的透明通道人物底栏包装。
- 核心目标：交付一款确定性 60fps 高清 HTML5 Canvas 2D 瑞士编辑风底栏动效工作室，确保于 t=0.7s 完全清晰醒目（t=0.4s 即具明确动效进场结构，循环接缝零空白黑帧），在 1440px 桌面端与 390px 移动端自适应舒展且零文字裁切、零胶囊重叠，支持真透明通道本地 WebM 与 2x PNG 导出且零外部请求。
- 语气与风格：瑞士国际主义编辑纪录片气质：建筑级细线精度、克制的朱红强调、美术馆级字体层级，以及静谧利落的机械秩序感。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/newsreader (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false, target: 'es2020' }。
  - 在 src/main.tsx 中引入 @fontsource-variable/inter、@fontsource-variable/newsreader 与 @fontsource-variable/jetbrains-mono，并在首次画布绘制前等待 document.fonts.ready。
  - 将默认变量（[BRAND]、[SPEAKER_NAME]、[SPEAKER_ROLE]、[SHOW_TAG]、[LOCATION_TAG]、[ACCENT_HEX]）、4 套瑞士编辑强调色片（瑞士朱红 #E5482E、编辑钴蓝 #2563EB、森林信号绿 #10B981、典藏赭金 #D97706）、底栏版式变体（'editorial-plate'、'minimal-hairline'、'centered-doc'）、展台底色模式（'studio-matte'、'alpha-checker'、'archival-paper'）以及安全框参考线开关集中维护在 src/content.ts。
  - 在 src/engine/renderLowerThirdFx.ts 中构建确定性高清 HTML5 Canvas 2D 广播底栏引擎，导出 renderAt(ctx, width, height, tSeconds, config)，严禁调用 Math.random() 且零 WebGL 依赖，并在挂载时注册 window.__VF_RENDER_AT__ = (t: number) => void。
  - 在利落的 16:9 画布展台上呈现美术馆级瑞士广播构图：在 'studio-matte' 与 'archival-paper' 模式下，绘制克制的建筑感广播安全区边饰（细腻 1px 标题安全四角准星、柔和纪录片取景暗角及左上角静谧等宽提示标 'CH-A · 60FPS · LOWER THIRD'），稳健衬托位于下部黄金三分焦点的宽阔人物字幕条；在 'alpha-checker' 模式下，透明棋盘格仅通过画布后方的 CSS 背景呈现，而画布本身严格执行 ctx.clearRect(0, 0, width, height) 并仅绘制纯净人物底栏图形，确保导出的 2x PNG 与 60fps WebM 均保留 100% 真实透明边缘。
  - 使用精准的 Canvas 2D 矩形裁剪遮罩（`ctx.save(); ctx.beginPath(); ctx.rect(...); ctx.clip()`）使 [SPEAKER_NAME]、[SPEAKER_ROLE]、[BRAND]、[SHOW_TAG] 与 [LOCATION_TAG] 沿锐利建筑基线遮罩以三次缓出减速平稳滑出，绝无亚像素抖动。
  - 在 src/engine/sound.ts 中通过 Web Audio API 合成极克制的瑞士机械标尺/快门微鸣，于细线锁定瞬间轻响，默认静音且仅在用户手势后解锁。
  - 在 src/engine/codeExport.ts 中构建与当前参数实时同步的 Web（HTML5 Canvas）、HyperFrames（确定性 6.0s 叠加层）与 Remotion（60fps 透明通道 TSX 合成）代码生成器。

## 变量
- [BRAND] — 虚构事务所或机构名称（默认：「北纬建筑事务所」）。与发言人头衔并排呈现的虚构设计事务所、研究机构或出版物名称。
- [SPEAKER_NAME] — 受访者或发言人姓名（默认：「沈清岚」）。以粗体瑞士无衬线字排在人物字幕底栏呈现的主显示姓名。
- [SPEAKER_ROLE] — 发言人职位或头衔（默认：「首席建筑师」）。紧随发言人姓名下方呈现的 2-4 词简练职务名称。
- [SHOW_TAG] — 编辑章节或栏目眉标（默认：「建筑专访 · CH 01」）。位于姓名基准线上方的简短大写纪录片章节印记（严禁公历年份）。
- [LOCATION_TAG] — 城市或驻地索引标（默认：「苏黎世」）。位于右侧等宽索引栏中的简短大写地点或分社标识。
- [ACCENT_HEX] — 瑞士细线强调色值（默认：「#E5482E」）。驱动主垂直锚定柱、水平基准细线与章节色块的核心强调色。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/minimal-lower-third-name-banner-fx（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与数据；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

## 设计规范
### 色彩
- 纪录片暗灰展台 `#0E1015` — 默认深色广电展台画布底色，凸显利落的瑞士排版对比与极细线清晰度
- 字幕条岩灰底板 `#171A22` — 托举发言人姓名、头衔与右侧索引栏的建筑感深石墨底板
- 瑞士网格极细线 `#2B313F` — 锐利 1px 结构描边、垂直分栏线与克制的广电安全区四角括号
- 瑞士信号朱红 `#E5482E` — 默认 [ACCENT_HEX]，驱动 4px 垂直锚定柱、动态基准细线扫绘与章节小方标
- 编辑钴蓝 `#2563EB` — 次级瑞士强调色片与柔和广电监视器遥测高光
- 典藏粉笔白 `#F8FAFC` — 暗色底板上的高对比发言人主标题与利落右下角浮动控件图标
- 副标石墨银 `#A1A9B8` — 发言人头衔副标、所属机构、等宽城市索引与等宽时间码读数
- 暖调典藏纸 `#F4F1EA` — 除演播室暗灰与透明 Alpha 棋盘格外的可选明亮纪录片印刷编辑展台预设
- 瑞士墨炭黑 `#14161B` — 切换至暖调典藏纸底色时的高对比主发言人文字与边框墨色

### 字体排版
- 发言人主标题显示与控制胶囊界面：Inter Variable (OFL)，字重 400/500/600/700
- 编辑斜体头衔与所属机构韵味排版：Newsreader Variable (OFL)，字重 400/500
- 章节眉标、城市索引、安全框遥测与代码标签页：JetBrains Mono Variable (OFL)，字重 500/600

### 布局与动效
- 间距：全视口锁定零滚动展台画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`）。16:9 广播叠加展台按安全视口比例利落铺展（`max-w-[1280px] w-full aspect-video max-h-[calc(100dvh-108px)]`），将比例考究、体量饱满的瑞士人物字幕条稳妥安放在标题安全边距内，并采用与 `clamp` 等效的画布比例响应字号，确保发言人姓名、职务、机构与右侧索引栏在 1440x900 桌面端与 390x844 移动端均绝不裁切、不怪异折行，亦不与右下角控制胶囊碰撞。
- 圆角：2px 锐利瑞士建筑底板转角（刻意保留锋利编辑精度）、0px 基准细线与强调方标、9999px 右下角磨砂控制胶囊，16px 向上浮现 Studio 抽屉。
- 动效：确定性 60fps renderAt(ctx, width, height, tSeconds, config) 无缝 6.0 秒广播人物底栏循环并挂载至 window.__VF_RENDER_AT__(t)。实时页面立即自 t = 0.78s（完全定格的高清晰呈现态）起播，确保首帧渲染即锐利均衡、一目了然。在 t = 0.0s..0.70s 间瑞士入场编排干脆利落：4px 朱红垂直锚定柱迅捷延展至满高（`t = 0.0s..0.24s`），底板与 1px 水平基准线自左向右顺滑扫出（`t = 0.08s..0.44s`），粗体发言人姓名 `[SPEAKER_NAME]` 穿出基线裁剪遮罩稳健升起（`t = 0.14s..0.54s`，至 `t = 0.40s` 已达 >82% 清晰可读），错落跟进的头衔/机构（`[SPEAKER_ROLE] · [BRAND]`）、章节眉标（`[SHOW_TAG]`）与右侧城市索引（`[LOCATION_TAG]`）于 `t = 0.70s` 彻底定格锐利。启用 prefers-reduced-motion 时静态定格于 t = 0.78s。
- 动效：静谧编辑停留段（`t = 0.70s..4.85s`）：一道极克制的细微光学高光沿 1px 水平基准线单次优雅滑过（`t = 1.6s..2.6s`），同时一条精致 1.5px 朱红微进度线沿底板下边缘由 0% 匀速推进至 100%。
- 动效：精准逆向收束与锚点接缝（`t = 4.85s..6.0s`）：发言人文字顺滑沉回基线遮罩（`t = 4.85s..5.35s`），水平基准线折叠回收至发光朱红锚定柱（`t = 5.35s..5.72s`），锚定柱在循环边界（`t = 5.72s..6.0s` 无缝衔接入 `t = 0.0s`）始终保持克制微亮，杜绝循环接缝出现任何死黑空白帧。
- 视觉素材：100% 程序化高清 HTML5 Canvas 2D 瑞士编辑广播动态图形：建筑感岩灰字幕条底板、4px 朱红锚定柱、带流动高光的 1px 基准线扫绘、基线遮罩裁剪的 Neo-Grotesque + Newsreader + JetBrains Mono 排版、右侧结构化索引栏、仅在非透明预览态显示的微妙广电安全区角标，以及透明模式下的利落 CSS Alpha 棋盘格。零外部图片。

## 页面与区块
### [SPEAKER_NAME] — 极简瑞士风人物字幕条动效 (`index.html`)
1. **全视口瑞士广播人物字幕条画布展台** — 铺满 100vw x 100dvh 的纪录片暗灰展台画布（#0E1015，点缀极细建筑微点网与标题安全区四角准星；支持一键切换至透明 Alpha 棋盘格预览，此时 HTML5 画布清空为真实 rgba(0,0,0,0) 并自动剥离外框辅助线以输出纯净 NLE 透明素材，亦可切换为深墨炭字配色的暖调典藏纸 #F4F1EA）。以全高清 HTML5 Canvas 2D 在下部三分视觉焦点区醒目绘制确定性 60fps 瑞士人物字幕条，包含：（1）精准锚定左侧边缘的 4px 垂直瑞士强调柱（`[ACCENT_HEX]`）与顶部校准微刻度；（2）建筑感深石墨底板（`#171A22`，或于 `Minimal Hairline` 版式下转为零底板纯细线形态），内部由一条利落横扫展开的 1px 水平基准细线分隔；（3）上方等宽章节眉标（`[SHOW_TAG]` 配 6px 朱红索引小方块）；（4）基线遮罩升起的粗体 `[SPEAKER_NAME]` 搭配错落跟进的 Newsreader 韵味 `[SPEAKER_ROLE]` 与 `[BRAND]` 所属机构行，在 t=0.7s 前完全清晰易读；（5）右侧结构化瑞士垂直分隔线与等宽索引栏，展示 `[LOCATION_TAG]` 与 `01 / 60FPS` 提示；（6）底缘纤细进度线。点击画布切换播放/暂停。挂载时注册 `window.__VF_RENDER_AT__(t)`。
   布局：锁定全视口居中展台（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`）。保持精准 16:9 广播画布比例与充裕安全边距，在 1440x900 桌面端与 390x844 移动端均保证 0px 横向溢出，并与角落控制胶囊保持 >= 72px 纵向净空。
   动效：60fps requestAnimationFrame 时间轴按 `t = (t + dt * speed) % 6.0` 推进，初始即平滑停留在 `t = 0.78s`（完整定格的瑞士字幕条态）；用户主动取消静音后，每次细线锁定瞬间触发极轻柔的 Web Audio 机械刻度微鸣。
2. **角落浮动控制胶囊与可折叠 Studio 抽屉** — 整体收纳于单一右下角容器并强制挂载 `data-vf-stage-chrome` 属性，确保自动缩略图与悬停录屏纯净呈现瑞士广播字幕条展台，同时为剪辑师保留完整实时调控功能。默认折叠态为一条磨砂浮动胶囊栏，包含：播放/暂停键、紧凑时间轴滑块与等宽时间码（`00.8s / 06.0s`）、一键切换透明 Alpha 棋盘格 / 演播暗灰 / 典藏纸底色按钮、Web Audio 微鸣静音/开启键，以及 `Studio` 抽屉按钮。展开 `Studio` 后向上弹出精致磨砂抽屉（移动端限制 `max-h-[70vh] overflow-y-auto` 与 `min(360px, calc(100vw - 24px))`），含 3 个聚焦标签页：（1）`Customize` — 发言人姓名（`[SPEAKER_NAME]`）、头衔（`[SPEAKER_ROLE]`）、机构/品牌（`[BRAND]`）、章节眉标（`[SHOW_TAG]`）与地点（`[LOCATION_TAG]`）实时编辑框、4 枚瑞士编辑强调色片（`Vermilion #E5482E`、`Cobalt #2563EB`、`Forest #10B981`、`Ochre #D97706`）、底栏版式切换（`Editorial Plate` / `Minimal Hairline` / `Centered Doc`）、展台底色（`Studio Matte` / `Alpha Checker` / `Archival Paper`）、播放倍速（`0.75x` / `1x` / `1.25x`）与重置按钮；（2）`Export` — 无水印 `Export 60fps WebM`（基于 `canvas.captureStream(60)` + `MediaRecorder` 导出完整确定性 0.0s–6.0s 循环，带实时进度显示，Alpha Checker 模式下保留真实透明通道）与 `Export 2x PNG`（即刻导出保留透明通道的 2x 高清 PNG 静帧）；（3）`Code` — 随参数实时同步的 `Web`、`HyperFrames` 与 `Remotion` 代码标签页，配一键 `Copy` 反馈。克制的可选 `[CREDIT]` 署名链接（`'Template by VibeFather'` -> `https://vibefather.ai/t/minimal-lower-third-name-banner-fx`）严格收纳在展开态 Studio 抽屉底部。
   布局：桌面端锚定 `fixed bottom-4 right-4 z-30`，390x844 移动端适配 `fixed bottom-3 right-3 left-3 sm:left-auto z-30`，配精致细线描边、不换行紧凑控件且与广播展台零重叠。
   动效：200ms cubic-bezier(0.22, 1, 0.36, 1) 向上弹出显隐；胶囊控件具细腻微按压反馈。

## 素材
- font: 通过 @fontsource-variable/inter (OFL-1.1)、@fontsource-variable/newsreader (OFL-1.1) 与 @fontsource-variable/jetbrains-mono (OFL-1.1) 自托管并直接打包进 dist/。
- icon: 极简浮动胶囊与 Studio 抽屉图标均引入自 lucide-react（ISC 协议）。
- image: 100% 程序化高清 HTML5 Canvas 2D 瑞士编辑风人物底板、精准垂直强调柱、动态 1px 基准细线、基线遮罩动态排版与广播安全区参考线（零外部图片）。

## 禁忌事项
- 严禁将清晰可读状态推迟到 t = 0.7s 之后，严禁在首次加载或循环接缝处出现空白黑屏；初始实时播放自 t = 0.78s 起播，确保垂直柱、基准线与发言人姓名在 t = 0.40s 已鲜明可见、t = 0.70s 100% 锐利可读，并在循环接缝处始终保持发光锚定柱可见。
- 严禁把人物字幕条画成缩在黑暗空旷画布一角的极小微字；必须在 16:9 标题安全广播区域内赋予瑞士字幕条舒展醒目的编辑体量。
- 严禁在 Alpha Checker 模式下把棋盘格方块直接画进导出画布像素；棋盘格必须仅由画布背后的 CSS 呈现，画布清屏为真实透明通道，确保导出的 60fps WebM 与 2x PNG 具备纯净透明背景。
- 严禁遗漏 `window.__VF_RENDER_AT__(t)` 或 `renderAt(ctx, width, height, tSeconds, config)`，严禁在 `renderAt(t)` 中调用非确定性的 `Math.random()`。
- 严禁依赖在无头 Chromium 中可能失效或丢失透明通道的 WebGL 上下文；纯基于高清 HTML5 Canvas 2D 构建。
- 严禁在全视口动效展台之外添加常驻侧边栏、顶部导航栏、营销说明段落或可见页脚。
- 严禁遗漏右下角控制胶囊外层容器及可折叠 Studio 抽屉上的 `data-vf-stage-chrome` 属性，且 `[CREDIT]`（"Template by VibeFather"）仅可收纳在 Studio 抽屉页脚。
- 严禁在字幕条或控件任何位置显示公历年份（禁用 2024/2025/2026/2027）、播出日期或版权年份；统一使用 `MONOGRAPH · CH 01` 等章节印记。
- 严禁在文案、代码或注释中提及任何真实广播电视网、电视频道、流媒体平台或竞品名称。
- 严禁在用户手势前自动播放 Web Audio；默认静音并提供清晰的静音/取消静音开关。
- 严禁输出 source map（`build.sourcemap: false`）、破坏相对路径（`base: './'`）、发起外部网络请求，或在 1440x900 桌面端与 390x844 移动端出现文字裁切或胶囊重叠。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/minimal-lower-third-name-banner-fx · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 授权）· 申诉移除：https://vibefather.ai/takedown
