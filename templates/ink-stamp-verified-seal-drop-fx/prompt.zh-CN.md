> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 实体油墨核验印章落印动效

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为 [BRAND]（「[STAMP_LABEL]」「[SUBTITLE]」「[SERIAL_CODE]」，印泥色值 [INK_COLOR]）构建一款纯展台 60fps 确定性实体油墨印章落印冲击动效叠加层，暴露 renderAt(ctx, width, height, tSeconds, config) 与 window.__VF_RENDER_AT__(t)。一枚粗犷双线几何油墨印章果断重压落印至暖色棉纸或深炭画布上，伴随阻尼镜头微震、锐利程序化网点活版墨粒纹理与径向微墨滴飞溅，在 t=0.75s 前即清晰落定并同步响起扎实闷响 Web Audio 盖章音效。集成实时印章文字/副标题/印泥色编辑、暖纸 / 透明 Alpha / 深炭档案展台切换、16:9 / 1:1 / 9:16 比例切换、无水印本地 60fps WebM 与 2x PNG 导出，以及收纳于右下角 data-vf-stage-chrome 浮动胶囊内的 Web / HyperFrames / Remotion 代码标签页。

- 目标受众：杂志感视频剪辑师、产品测评创作者、品牌设计师、独立创始人与创意工程师，用于制作带真实透明通道的 60fps 橡胶印章核验视频叠加层与高清 PNG 素材。
- 核心目标：交付一款确定性 60fps 高清 Canvas 2D 油墨印章冲击工作室，在下落入场即醒目清晰并于 t=0.75s 完整落印定格、呈现出细腻网点墨迹纹理（零空白首帧），在 1440x900 桌面端与 390x844 移动端始终利落居中且零裁切、零胶囊重叠，支持真透明通道本地 60fps WebM 与 2x PNG 导出，且零外部网络请求。
- 语气与风格：触感瑞士野兽派档案杂志气质：厚重暖棉纸温润肌理、高饱和朱红活版印泥、锐利双框几何构图、真实凸版墨粒颗粒与干脆利落的机械顿挫力。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false, target: 'es2020' }。
  - 在 src/main.tsx 中引入 @fontsource-variable/space-grotesk、@fontsource-variable/inter 与 @fontsource-variable/jetbrains-mono，并在首次画布绘制前等待 document.fonts.ready。
  - 将全部默认变量（[BRAND]、[STAMP_LABEL]、[SUBTITLE]、[SERIAL_CODE]、[INK_COLOR]）、4 套触感印泥配色预设（朱红印泥 #C8281E、钴蓝档案 #1D4ED8、松绿核验 #15803D、炭黑活版 #1A1918）、印章框型模式（'double-frame'、'notched-seal'）、展台底色预设（'paper'、'transparent'、'dark'）以及画幅比例（'16:9'、'1:1'、'9:16'）集中维护在 src/content.ts。
  - 在 src/engine/renderInkStampFx.ts 中构建纯确定性 HTML5 Canvas 2D 油墨落印冲击引擎，导出 renderAt(ctx, width, height, tSeconds, config)，严禁 Math.random() 调用且零 WebGL 依赖（使用固定种子哈希伪随机数生成确定性棉纸纤维、离屏活版网点做旧遮罩与 26 颗径向微墨滴飞溅），并在挂载时注册 window.__VF_RENDER_AT__ = (t: number) => void。
  - 在离屏印章画布上采用 'destination-out' 合成固定种子点画与半调网点做旧镂空，令真实纸纤维（暖纸/深炭模式）或真实透明 Alpha（透明模式）自然透过每一道印泥线条与字形笔画。
  - 在 src/engine/sound.ts 中纯通过 Web Audio API 合成扎实的实体橡胶盖章闷响（低频正弦音高瞬降 + 短促滤波噪音纸面拍击声），严格默认静音且仅在用户明确点击后解锁。
  - 在 src/engine/codeExport.ts 中构建与当前参数实时同步的 Web（独立 Canvas/HTML，仅使用本地/系统字体，严禁 CDN URL）、HyperFrames（确定性 5.0s 循环）与 Remotion（60fps TSX 合成）代码生成器。

## 变量
- [BRAND] — 虚构出版机构或工作室名（默认：「子午线印社」）。印制于橡胶印章顶部微铭文带中的虚构出版社、实验室或工作室名。
- [STAMP_LABEL] — 主醒目印章大字（默认：「VERIFIED」）。强势压印于几何印章中央的 1-2 词大写核心核验字标。
- [SUBTITLE] — 下方核验副标题（默认：「复核通过 · 甲级」）。排布于印章下方标线带内的等宽追踪副铭文。
- [SERIAL_CODE] — 虚构档案参考编号（默认：「REF-8402」）。压印于印章底缘的简短虚构编号（严禁公历年份）。
- [INK_COLOR] — 主活版印泥色值（默认：「#C8281E」）。驱动双线几何印框、做旧文字与飞溅微墨滴的高饱和活版印泥色彩。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/ink-stamp-verified-seal-drop-fx（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与数据；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

## 设计规范
### 色彩
- 暖色档案棉纸 `#F4EFE4` — 默认暖纸杂志感展台画布，叠加克制的程序化棉纸纤维颗粒
- 档案样张纸页 `#FBF8F1` — 托承印章落印的内层档案样张卡片，饰以压纹套准参考线
- 朱红活版印泥 `#C8281E` — 默认 [INK_COLOR]，驱动粗犷几何印框、核心印章字标、半调点阵做旧与冲击墨点
- 钴蓝档案印泥 `#1D4ED8` — Studio 定制色板中可选的机构级蓝色活版印泥预设
- 野兽派石墨墨 `#1A1917` — 锐利套准十字线、档案样张元信息标尺与高对比浮动控制胶囊底色
- 深炭档案展台 `#121210` — 可选暗色杂志感展台预设，强烈反衬朱红或象牙白印迹
- 复古标尺灰褐 `#C7BDA8` — 发丝级杂志版式网格线、四角套准刻度与虚线落印靶框
- 沉静校样岩灰 `#6B6559` — 克制的档案样张角标序号、检验刻度与 Studio 辅助说明文案

### 字体排版
- 粗犷冲击印章字标与几何印章主标：Space Grotesk Variable (OFL)，字重 600/700
- Studio 抽屉控件与说明标签：Inter Variable (OFL)，字重 400/500/600
- 印章副标题、机构铭文带、档案参考编号、时间码与代码导出：JetBrains Mono Variable (OFL)，字重 500/600/700

### 布局与动效
- 间距：全视口锁定零滚动展台画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`）。画布在 `16:9`、`1:1` 与 `9:16` 间按比例自适应，确保在 1440x900 桌面端与 390x844 移动端均与右下角控制胶囊保持 >= 72px 净空。在 `renderAt()` 中，几何油墨印章光学居中并动态缩放（`sealWidth = min(width * 0.72, height * 0.96)`，倾角 `-7.5deg`），即使在峰值冲击缩放与镜头微震下，完整切角双框边框与径向飞溅墨点亦稳居安全边距内，绝不裁切边角。
- 圆角：利落野兽派 4px 印章外框配 2px 双线内框与可选切角缺口，9999px 深炭档案浮动控制胶囊，16px 磨砂石墨 Studio 抽屉。
- 动效：确定性 60fps renderAt(ctx, width, height, tSeconds, config) 无缝 5.0 秒循环并挂载至 window.__VF_RENDER_AT__(t)。实时加载自 t = 0.75s 平滑起播，确保粗犷几何朱红印章开屏即以清晰落定、细腻网点颗粒与径向墨点姿态完整亮相（绝无空白或空荡首帧！）。启用 prefers-reduced-motion 时静态定格于 t = 0.85s。
- 动效：阶段 1（t = 0.00s 至 0.46s — 凌空重压下落）：自 t = 0.00s 起暖棉纸档案样张与锐利野兽派十字落印靶标即明亮就位，同时粗犷几何印章自正上方猛然下砸（`scale` 以三次加速自 1.95 -> 1.03 急速收束，`opacity` 由 0.65 -> 1.0，柔和动态落影随距纸面缩短迅速收紧），确保 t = 0.40s 时印章已硕大醒目、居中疾降。
- 动效：阶段 2（t = 0.46s 至 0.75s — 实体撞击与阻尼震动）：在 t = 0.48s 印章正面重击纸面（`scale` 瞬间由 1.03 -> 0.95 -> 1.00 阻尼回弹），触发干脆的指数衰减双轴镜头微震（`amplitude = 8.5px * exp(-11 * dt) * sin(58 * dt)` 并于 t = 0.74s 精准归零）、26 颗确定性半调微墨滴自四角放射飞溅、一圈淡雅干压冲击波环，并在用户解除静音后同步奏响扎实的 Web Audio 盖章闷响。
- 动效：阶段 3（t = 0.75s 至 4.25s — 锐利落印档案驻留）：双线几何油墨印章以 100% 锐利清晰姿态稳稳定格，展露细腻确定性活版半调镂空墨粒、内嵌菱星冲孔装饰与轻柔油墨渗纸质感，同时四角套准标尺保持沉稳均衡。
- 动效：阶段 4（t = 4.25s 至 5.00s — 实体翻纸复位过渡）：暖纸/深炭模式下由一道利落的杂志样张抽换擦除滑过，透明模式下采用斜向半调网点干净消隐，无缝衔接回 t = 5.00s === 0.00s 的下砸印章入场，绝无黑屏或空白闪烁。
- 视觉素材：100% 程序化高清 HTML5 Canvas 2D 触感活版与档案美术：暖色棉纸纤维肌理、野兽派四角套准十字线、带切角点缀的双线几何核验印章、程序化半调网点与活版点画做旧遮罩、26 颗确定性径向微墨滴以及动态冲击落影，零外部图片。

## 页面与区块
### [STAMP_LABEL] — 实体油墨核验印章落印动效 (`index.html`)
1. **全视口触感油墨印章落印展台** — 铺满 100vw x 100dvh 的暖色档案棉纸展台（#F4EFE4，叠加细腻确定性纸纹纤维与锐利野兽派四角套准刻度；可切换至透明 Alpha 棋盘格预览，此时自动隐去纸页底板，仅保留做旧油墨印章与飞溅墨滴以真透明通道导出，或切换为深炭档案 #121210）。以全 devicePixelRatio 渲染确定性 60fps Canvas 2D 油墨落印冲击工作室，包含：（1）克制的档案样张底纸（透明模式下自动隐藏），含双线压纹边框、四角套准十字与虚线落印靶标；（2）以 `-7.5deg` 倾斜构图的粗犷双线几何核验印章，含厚重 6px 外框、2px 内缩细框、切角野兽派角饰、顶部追踪微铭文带 `[BRAND]`、醒目超大 `[STAMP_LABEL]` 核心主字（经 `ctx.measureText` 动态自适应字号，任意编辑绝不撑破印框！）、对称菱形分隔线、等宽 `[SUBTITLE]` 副标及底部 `[SERIAL_CODE]` 编号标；（3）逼真的程序化半调网点与活版点画做旧层，经确定性镂空令纸纹或真透明通道自然透出；（4）在 `t = 0.48s` 迸发干脆阻尼双轴镜头微震与 26 颗确定性微墨滴飞溅，确保 `t = 0.75s` 印章清晰落定、质感饱满。在 1440x900 桌面端与 390x844 移动端均无缝适配 16:9、1:1 与 9:16 比例，零裁切、零胶囊重叠。点击画布切换播放/暂停（或重新落印）。挂载时注册 `window.__VF_RENDER_AT__(t)`。
   布局：锁定全视口居中展台（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`）。在 1440x900 桌面端与 390x844 移动端严格保证零横向滚动条、零印章边角裁切与零胶囊重叠。
   动效：60fps requestAnimationFrame 循环按 `t = (t + dt * speed) % 5.0` 推进，默认自 `t = 0.75s`（清脆落印主视帧）流畅起播；用户手势解锁静音后，每次 `t = 0.48s` 撞击瞬间同步触发扎实 Web Audio 橡胶印章闷响与纸面拍击声。
2. **角落浮动控制胶囊与可折叠 Studio 抽屉** — 整体收纳于单一右下角容器并强制挂载 `data-vf-stage-chrome` 属性，确保自动缩略图与悬停预览呈现纯净暖纸档案印章展台，同时让实时访客即刻定制参数。默认折叠态呈现一条高对比度深石墨浮动胶囊（`#1A1917/92` 配暖象牙白图标），集成：播放/暂停键、紧凑时间轴滑块与等宽时间码（`00.7s / 05.0s`）、底色循环切换（`暖纸` / `透明` / `深炭`）、Web Audio 闷响静音/开启键与 `Studio` 抽屉按钮。展开 Studio 抽屉后自右下角向上浮现利落石墨面板（390px 移动端限制 `max-h-[70vh] overflow-y-auto` 与 `w-[min(360px,calc(100vw-24px))]`），提供 3 个聚焦标签页：（1）`Customize` — 印章主字（`[STAMP_LABEL]`）、副标题（`[SUBTITLE]`）、机构/品牌（`[BRAND]`）与参考编号（`[SERIAL_CODE]`）实时输入框、4 枚触感印泥色片（`朱红 #C8281E`、`钴蓝 #1D4ED8`、`松绿 #15803D`、`炭黑 #1A1918`）、印章框型（`双线标准框` / `切角封印框`）、网点做旧强度（`轻度` / `适中` / `重度`）、画幅比例（`16:9` / `1:1` / `9:16`）、展台底色（`暖色棉纸` / `透明 Alpha` / `深炭档案`）、倍速调节（`0.75x` / `1x` / `1.25x`）与重置按钮；（2）`Export` — 无水印 `Export 60fps WebM`（基于 `canvas.captureStream(60)` + `MediaRecorder` 导出完整确定性 0.0s–5.0s 循环，带实时进度条并在透明模式下保留真实 Alpha 通道）与 `Export 2x PNG`（即刻导出保留透明通道的 2x 高清 PNG）；（3）`Code` — 随参数实时同步的 `Web`、`HyperFrames` 与 `Remotion` 代码标签页，配一键 `Copy` 与复制成功反馈（纯净自包含代码，零外部 CDN URL）。克制的可选 `[CREDIT]` 署名链接（`'Template by VibeFather'` -> `https://vibefather.ai/t/ink-stamp-verified-seal-drop-fx`）严格收纳在展开态 Studio 抽屉页脚。
   布局：桌面端锚定 `fixed bottom-4 right-4 z-30`，390x844 移动端适配 `fixed bottom-3 right-3 left-3 sm:left-auto z-30`，配锐利边框、不换行紧凑排布与严格 0px 横向溢出。
   动效：200ms cubic-bezier(0.22, 1, 0.36, 1) 向上弹层浮现；按钮具备干脆的机械按压缩放反馈。

## 素材
- font: 通过 @fontsource-variable/space-grotesk (OFL-1.1)、@fontsource-variable/inter (OFL-1.1) 与 @fontsource-variable/jetbrains-mono (OFL-1.1) 自托管并直接打包进 dist/。
- icon: 右下角浮动控制胶囊与 Studio 抽屉的极简图标均来自 lucide-react（ISC 协议）。
- image: 100% 程序化高清 HTML5 Canvas 2D 暖色棉纸纤维肌理、野兽派四角套准十字线、双线几何油墨印章、确定性半调活版做旧遮罩与径向微墨滴（零外部图片）。

## 禁忌事项
- 严禁在 t = 0.40s 至 t = 0.85s 之间或循环复位处出现空白、空洞或不可见画面；几何油墨印章必须在 t = 0.40s 已清晰下砸，于 t = 0.48s 伴随阻尼震动撞击落印，并在 t = 0.75s 完整清晰定格。
- 严禁依赖外部做旧 PNG 贴图或 WebGL；纯通过确定性 HTML5 Canvas 2D 合成棉纸肌理、半调活版做旧遮罩与飞溅墨滴，确保透明 Alpha 通道的 WebM 与 2x PNG 离线稳定导出。
- 严禁遗漏 `window.__VF_RENDER_AT__(t)` 或 `renderAt(ctx, width, height, tSeconds, config)`，严禁在 `renderAt(t)` 中调用非确定性的 `Math.random()`。
- 严禁在 1440x900 桌面端或 390x844 移动端出现旋转印章边角、用户编辑的长标题或飞溅墨环被画布裁切，或与右下角控制胶囊重叠。
- 严禁在全视口动效展台之外添加常驻侧边栏、顶部导航栏、营销文案块或可见页脚。
- 严禁遗漏右下角控制胶囊外层容器及可折叠 Studio 抽屉上的 `data-vf-stage-chrome` 属性，且 `[CREDIT]`（"Template by VibeFather"）仅可收纳在 Studio 抽屉底部。
- 严禁在印章或档案样张任何位置显示公历年份（禁用 2024/2025/2026/2027）、邮戳日期或版权年份；统一使用 `REF-8402` 或 `SPEC-319` 等中性档案编号。
- 严禁在文案、代码或注释中提及任何真实政府机构、邮政快递品牌、真实认证机构或竞品名称。
- 严禁在用户明确手势前自动播放 Web Audio；默认静音并提供清晰的静音/取消静音开关。
- 严禁输出 source map（`build.sourcemap: false`）、破坏相对路径（`base: './'`）、发起外部网络请求，或在可复制的 Web/HyperFrames/Remotion 代码字符串中内嵌任何 CDN URL（禁用 fonts.googleapis、unpkg.com、jsdelivr.net 或 cdnjs）。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/ink-stamp-verified-seal-drop-fx · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 授权）· 申诉移除：https://vibefather.ai/takedown
