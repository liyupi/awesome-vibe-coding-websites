> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 动态数字里程碑火花轮盘

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血深邃黑曜（`#07090E`）瑞士便当盒风格 60fps 确定性里程碑数据庆典动效模块，为虚构平台 [BRAND]（「层曜边云」）将巨幅等宽机械里程碑滚轮与发光精密径向弧形仪表融为一体。在 `t = 0.00s` 首帧，整套核心遥测舞台即已恢宏饱满、锐利明亮——呈现雕塑感瑞士便当盒仪表舱、扫过 85% 以上的发光径向弧表、巨幅机械数字滚轮醒目定格 [STAT_1_VALUE]（`1,250,000+`）与 [STAT_1_LABEL]（「累计活跃部署」），下方并排展示清晰的 3 组里程碑切换条（`99.99% 全球在线率` · `14ms 边缘延迟`）与翡金微光饰边。在 `window.__vfSeek(t)` 驱动的 7.5 秒确定性无缝循环中，机械数字轮丝滑滚过全部 3 项标志性里程碑（`1,250,000+` 活跃部署 → `99.99%` 全球在线率 → `14ms` 边缘延迟），每次精准锁定时从轮槽边框迸发经过物理校准的翡翠绿（`#10B981`）与暖琥珀（`#F59E0B`）微火花粒子，并无缝衔接回 `t = 0.00s`。首屏加载时仅展示居中占据 >= 82% 视觉焦点的实时 60fps 里程碑滚轮舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：创业公司创始人、开发者工具团队、产品营销人员与设计工程师，用于在首屏循环、发布短片与投资人汇报中呈现高冲击力的规模里程碑。
- 目标：在 `t = 0.00s` 首帧即刻交付醒目锐利的 60fps 瑞士便当盒里程碑滚轮与径向弧表动效，支持 `window.__vfSeek(t)` 确定性寻帧、3 项里程碑机械数字滚轮平滑滚动、锁定瞬间翡翠/琥珀微火花迸发、带静音开关的手势触发清脆机械拨轮咔哒 Web Audio 音效、实时自定义数字与标签编辑、3 套里程碑预设、4 套深色瑞士配色、浏览器离线 60fps WebM 与 2x PNG 导出，以及零 CDN 的 React/Motion、GSAP、Plain HTML 代码标签页。
- 语气：瑞士精密仪器质感、机械动能权威感与黑曜便当盒秩序美学——巨幅等宽机械滚轮配手术刀般锐利的径向刻度环与炽热翡金火花能量。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/space-grotesk/500.css`、`600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`、`700.css`），并在 `src/index.css` 中通过 `@theme` 定义展示体、无衬线体与等宽字体令牌。绘制 Canvas 2D 等宽里程碑数字前显式等待 `document.fonts.ready` 并立即重绘，确保第 0 帧呈现锐利机械字形。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/odometer.ts`、`src/engine/easing.ts`、`src/engine/odometerMath.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/bentoChamberLayer.ts`、`src/engine/layers/radialArcLayer.ts`、`src/engine/layers/odometerDrumsLayer.ts`、`src/engine/layers/microSparksLayer.ts`、`src/audio/odometerClickSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/OdometerStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderOdometerFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 7.5)` 驱动（450 帧 = 7.5s 60fps 无缝周期循环 = 3 个等长 2.5s 里程碑节拍，支持 0.5x–2.0x 变速），含逐位裁切纵向机械数字滚筒（带上下圆柱明暗阴影与微动态残影）、48 刻度径向发光弧表与基于锁定后耗时解析计算的固定种子弹道微火花（无可变粒子数组，正向/反向拖轨 100% 确定性一致），并在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 7.5` 与 `window.__vfPlay = () => void`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[STAT_1_VALUE]、[STAT_1_LABEL]、[STAT_2_VALUE]、[STAT_3_VALUE]）、默认指标副标题、3 套精选里程碑预设（Cloud Scale、Creator Growth、AI Inference）、4 套深色瑞士配色（默认 Obsidian Emerald、Amber Telemetry、Cyan Precision、Signal Monochrome）、画幅尺寸（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 展示于瑞士遥测顶栏的虚构平台或工作室名称（默认：「层曜边云」）。展示于便当盒仪表微顶栏并用作导出 WebM/PNG 文件名前缀的简短虚构产品名。
- [STAT_1_VALUE] — 里程碑滚轮呈现的第一组核心数字（默认：「1,250,000+」）。支持数字、逗号、小数点、+、%、ms、K、M 的格式化指标数值。
- [STAT_1_LABEL] — 第一组里程碑说明标题（默认：「活跃部署次数」）。适合里程碑 1 的精炼 2–6 字瑞士风指标标签。
- [STAT_2_VALUE] — 第二组里程碑数值（「全球在线率」）（默认：「99.99%」）。用于里程碑 2 的格式化数值。
- [STAT_3_VALUE] — 第三组里程碑数值（「边缘延迟」）（默认：「14ms」）。用于里程碑 3 的格式化数值。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/kinetic-number-odometer-sparks（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有指标文案与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

## 设计规范
### 配色
- 深邃黑曜底布 `#07090E` — 包裹瑞士便当盒里程碑仪表的全出血 100dvh 摄影棚暗底
- 便当仪表石板 `#0E121B` — 核心凹陷式瑞士便当盒遥测卡面与数字滚轮外框
- 滚轮槽口石墨 `#0A0D14` — 单枚精加工机械数字滚轮槽口，内嵌上下圆柱纵深阴影
- 瑞士发丝细线 `#1F2636` — 利落的 1px 建筑感便当格分割线、径向刻度线与胶囊边框
- 信号翡翠光晕 `#10B981` — 核心径向弧表填充、里程碑锁定脉冲边框、翡翠火花粒子与在线状态点
- 动能琥珀火花 `#F59E0B` — 高能锁定微火花点缀、径向弧尖端耀斑与低延迟高亮色
- 炽热流金核心 `#FDE68A` — 璀璨火花内核光丝与径向指针镜面尖端
- 等宽锐白主数 `#F8FAFC` — 巨幅 JetBrains Mono 里程碑滚轮数字、粗体 Space Grotesk 指标标题与活跃计数
- 瑞士遥测冷灰 `#8B95A8` — 未激活里程碑切换条文字、仪表刻度标注与次级控件文案

### 字体
- 巨幅等宽里程碑数字与遥测编码：JetBrains Mono (OFL)，字重 400/500/600/700
- 里程碑主标题与便当模块名：Space Grotesk (OFL)，字重 500/600/700
- 控制弹层输入框、预设与说明：Inter (OFL)，字重 400/500/600

### 布局与动效
- 间距：全出血 `100vw x 100dvh` 深邃黑曜（`#07090E`）舞台，零页面滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端，均衡的瑞士便当盒遥测外框居中占据约 86% 宽 × 76% 高，上方主舱居中融合巨幅数字滚轮与 240° 发光径向弧表，下方紧接利落的 3 列里程碑切换条（`01 · 1,250,000+ Active Deploys`、`02 · 99.99% Global Uptime`、`03 · 14ms Edge Latency`）并带激活进度细线；9:16 与 390x844 竖屏移动端，径向弧表与自适应巨幅数字滚轮稳居中上主舱，下方衔接紧凑 3 枚里程碑胶囊条，确保标签 `>= 12px` 且右下角悬浮胶囊上方留有 `>= 72px` 安全净空。右下角唯一折叠态悬浮操作胶囊距视口边缘 16px（高度 `<= 40px`）。
- 圆角：外层便当盒遥测舱采用 22px 精密瑞士倒角（移动端 16px）；独立数字滚轮视窗与底部 3 枚里程碑小卡采用 12px 精工圆角；状态徽标、径向弧端头与右下角悬浮胶囊采用 999px 全胶囊圆角；控制/导出弹层采用 16px 圆角；配色色块、输入框与代码标签页采用 10px 圆角。
- 动效：严格由流逝秒数 `t` 驱动的确定性 60fps 7.5 秒无缝循环（450 帧 = 3 个等长 2.5s 里程碑节拍，支持 0.5x–2.0x 变速），经由 `renderOdometerFrame(ctx, w, h, t, config)` 纯函数计算并对外暴露 `window.__vfSeek(t)`，无论正拖还是回拖时间轴，每位数字滚筒偏移、径向弧角度与微火花轨迹 100% 逐像素复现。
- 动效：关键第 0 帧即刻饱满登场（0.00s–0.80s）：绝不允许以零值（`000,000`）或未点亮的暗黑表盘开场！在 `t = 0.00s` 首帧，里程碑 1（[STAT_1_VALUE] `1,250,000+` · [STAT_1_LABEL] `Active Deploys`）已恢宏定格于等宽机械滚轮中央，外围信号翡翠光晕（`#10B981`）径向弧表扫至 94% 并带耀眼尖端光斑，伴随余韵未歇的翡金微火花与下方清晰可读的 3 格瑞士里程碑条。
- 动效：机械数字滚轮翻滚与径向弧表扫掠（每个 2.50s 里程碑节拍）：节拍前 1.15s 当前里程碑伴随轻柔弧光呼吸醒目停留；随后 0.85s 内，各位纵向数字滚轮按自右向左机械惯性错峰加速翻滚（末位快速多圈翻转，高位果断微过冲回弹定格），同时 240° 48 刻度径向发光弧表同步疾扫至下一里程碑目标（`1,250,000+` → `99.99%` → `14ms`）。
- 动效：锁定瞬间校准翡翠/琥珀微火花迸发：每次里程碑精准锁定瞬间，数字轮框泛起 1px 翡金镜面脉冲，并沿解析抛物线轨迹射出 28 枚固定种子微火花（融合信号翡翠光晕 `#10B981`、动能琥珀火花 `#F59E0B` 与炽热流金核心 `#FDE68A`），拖曳柔和速度光尾并在 0.50s 内平滑指数消隐。
- 动效：无缝循环与减弱动态降级：第 3 节拍（`14ms` 边缘延迟）在 7.50s 末尾丝滑翻回第 1 节拍（`1,250,000+` 活跃部署），第 450 帧无痕衔接第 0 帧。遵循 `prefers-reduced-motion: reduce` 时确定性定格在璀璨锁定庆典帧（`t = 0.08s`，`1,250,000+` 稳锁于发光径向弧内、翡金微火花绚丽飞溅），同时点击切换里程碑、拖轨、自定义数字与导出保持完全可交互。
- 视觉风格：100% 程序化高 DPI HTML5 Canvas 2D 瑞士便当盒暗黑遥测仪器：1px 发丝线与十字准星标记的精工黑曜网格舱、48 精密刻度 240° 发光径向弧表及耀斑尖端、带上下圆柱曲率阴影的凹槽机械等宽滚轮、高对比发光数字、解析弹道翡金微火花尾迹与 3 枚同步里程碑格。零外部照片、零位图、零商业平台标志。

## 页面与区块
### 动态数字里程碑火花轮盘舞台 (`index.html`)
1. **全出血深邃黑曜瑞士 60fps 里程碑滚轮与径向弧表舞台** — 视口在 100dvh 下直接展开为全出血深邃黑曜舞台（`#07090E`），首屏绝无常驻顶栏、绝无常驻侧栏、绝无重型底部时间轴，也无页面页脚。在 1440x900 桌面端与专属 390x844 竖屏移动端均居中占据 >= 82% 视觉焦点，运行由 `window.__vfSeek(t)` 驱动的确定性 60fps HTML5 Canvas 2D 引擎 `renderOdometerFrame(ctx, w, h, elapsedSec, config)`：（1）`bentoChamberLayer.ts` 绘制黑曜画布（`#07090E`）与精密瑞士准星刻度（Alpha 模式下干净剔除以实现 `alpha=0` 真透明）、带 1px 瑞士发丝细线（`#1F2636`）边框的便当仪表石板（`#0E121B`）主舱、顶部微遥测条（[BRAND] 配动态翡翠状态点与里程碑序号 `01 / 03`）以及底部 3 格便当里程碑切换条（展示全部 3 项指标与激活底线进度）；（2）`radialArcLayer.ts` 绘制中上方 240° 精密径向弧表，含 48 枚细致刻度槽、由信号翡翠光晕（`#10B981`）过渡至动能琥珀火花（`#F59E0B`）的发光进度弧及随里程碑实时移动的高亮弧尖端光晕；（3）`odometerDrumsLayer.ts` 在弧表焦点视窗内渲染自适应尺度的凹槽式 JetBrains Mono 700 等宽数字滚轮——每位数字独享一枚滚轮槽口石墨（`#0A0D14`）圆柱视窗与纵向裁切 0–9 滚带（配上下曲面阴影）以及静态分隔/单位符号（`,`、`.`、`+`、`%`、`ms`），下方醒目呈现 Space Grotesk 里程碑标题（[STAT_1_LABEL] 等）与精炼认证徽标；（4）`microSparksLayer.ts` 纯函数解析计算每次锁定瞬间自滚轮边框向外飞射的 28 枚翡金微火花与双层细微冲击光环。`t = 0.00s` 首帧即完整饱满。点击任意里程碑格或画布直接跳至对应里程碑节拍，空格键切换播放/暂停。
   布局：固定 `100vw x 100dvh` 深邃黑曜（`#07090E`）容器（`overflow-hidden`），居中承载 DPR 缩放的 HTML5 Canvas 并占据 >= 82% 视觉焦点，兼顾 1440x900 桌面端与 390x844 竖屏移动端（自适应数字滚轮、标签 `>= 12px`、胶囊上方预留 `>= 72px` 安全净空），全程零滚动。
   动效：加载即自动播放由 `window.__vfSeek(t)` 控制的 60fps 确定性 7.5s 三重里程碑滚动与微火花循环，第 0 帧即醒目锁定展示，囊括错峰机械滚轮、径向弧表扫掠、翡金锁定火花、点击切指标及空格键播放/暂停。
2. **右下角折叠悬浮微型操作胶囊** — 首屏加载时唯一可见的常驻 UI 控件，是固定于右下角的一枚极简折叠态黑曜玻璃胶囊（高度 36px–40px，严格 `<= 40px`），外层固定包裹节点带有 `data-vf-stage-chrome` 属性，令自动缩略图与悬停视频录制干净隔离纯瑞士里程碑舞台，同时保留实时访客完整控制力。采用黑曜磨砂玻璃质感（`rgba(14,18,27,0.9)`、`backdrop-blur-xl`、`1px #1F2636` 描边），内含 5 枚利落 Lucide 控件（sm+ 桌面端图标 + 短文字，`< 480px` 移动端超紧凑纯图标带 `aria-label` 确保宽度 `<= 210px`）：（1）Play / Pause 播放暂停（`Space` 快捷键）；（2）Audio Mute / Unmute 音效开关（手势触发的程序化机械拨轮咔哒与锁定提示音，配 `Volume2`/`VolumeX` 状态指示）；（3）Controls 控制（展开自定义数字与时间轴弹层）；（4）Export 导出（直达画幅与 60fps WebM / 2x PNG 导出区）；（5）Code 代码（滑出右侧多引擎代码抽屉）。激活按钮以信号翡翠光晕（`#10B981`）点亮。页面任意位置严格零出现 `VibeFather` 或 `Template by VibeFather` 字样。
   布局：`fixed bottom-4 right-4 z-30` 包裹 `data-vf-stage-chrome`，`inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full`，高度严格 `<= 40px`，390x844 移动端紧凑纯图标排布且零横向溢出。
   动效：140ms 清脆触感按压回弹（`scale 0.97`）配翡翠边光高亮。
3. **按需自定义数字、预设与导出弹层** — 初始加载严格关闭。点击 Controls 或 Export 在右下角胶囊上方展开瑞士黑曜玻璃弹层（`w-[360px] max-w-[calc(100vw-24px)]`、`max-h-[min(80dvh,640px)]` 内部纵向滚动，支持关闭键、外部点击或 `Esc` 关闭，整体包裹于 `data-vf-stage-chrome` 内）。包含：（1）画幅切换器——`16:9`（1920x1080）、`9:16`（1080x1920）、`1:1`（1080x1080）与 `Alpha`（1920x1080 透明外舞台）；（2）里程碑预设——3 枚一键按钮（Cloud Scale、Creator Growth、AI Inference），即时更新全部 3 组数字、标题与弧表目标值；（3）实时自定义数字与标签编辑器——即时更新画布 60fps 滚轮中的 [BRAND]、里程碑 1（[STAT_1_VALUE] 与 [STAT_1_LABEL]）、里程碑 2（[STAT_2_VALUE] 与标签）及里程碑 3（[STAT_3_VALUE] 与标签），附快捷里程碑跳转芯片（1.25M+、99.99%、14ms）；（4）瑞士遥测配色——4 套暗黑棚拍主题（默认 Obsidian Emerald、Amber Telemetry、Cyan Precision、Signal Monochrome）；（5）播放与火花参数——确定性时间轴滑块（0.00s–7.50s，实时显示帧号如 `F150 / 450`，直连 `window.__vfSeek`）、倍速滑块（0.5x–2.0x）与火花强度滑块；（6）手势触发 Web Audio 拨轮咔哒开关（「Odometer Click SFX: Off / On」），严格在用户点击后初始化 `AudioContext`，纯代码合成与滚轮数字翻转同步的清脆阻尼机械咔哒声及锁定瞬间的双泛音翡翠清响（零外部音频文件，暂停自动静音）；（7）真实浏览器离线导出——主按钮「Export 60fps WebM」（离屏 `HTMLCanvasElement` + `captureStream(60)` + `MediaRecorder` VP9/VP8 渲染完整 7.5s 450 帧循环，带进度条并按 [BRAND] 自动下载 `.webm`）与「Export 2x PNG」（2 倍分辨率捕获当前确定性帧，Alpha 模式下保留 `alpha=0` 真透明）。
   布局：`fixed bottom-16 right-4 z-40` 磨砂黑曜面板（`bg-[#0E121B]/96 backdrop-blur-2xl border border-[#1F2636] rounded-2xl p-4 shadow-2xl`），包裹于 `data-vf-stage-chrome` 内，触控热区 >= 36px。
   动效：以右下角为原点，200ms `cubic-bezier(0.22, 1, 0.36, 1)` 顺滑展开。
4. **按需多引擎右侧滑出代码抽屉** — 初始加载严格关闭。点击右下角胶囊中的 Code 按钮，自右侧滑出深色黑曜代码抽屉（`w-[520px] max-w-[100vw]`、`z-40`，支持关闭键、遮罩点击或 `Esc` 关闭，标注 `data-vf-stage-chrome`），提供三个与当前 [BRAND]、3 组自定义里程碑数值与标签、配色方案、倍速及画幅实时同步的一键复制标签页：（1）`React / Motion`——模块化 React + `motion/react` + Canvas 2D 等宽数字滚轮与径向弧表组件，支持确定性时间属性与火花迸发；（2）`GSAP`——绑定 `window.__vfSeek(t)` 的确定性 GSAP 时间轴 + Canvas 2D 机械滚轮翻转与锁定火花模块，采用本地 ES 模块导入（零外部 CDN 链接）；（3）`Plain HTML`——完全自包含的单文件原生 HTML + CSS + Canvas 2D 里程碑滚轮与径向弧表庆典动效，内置确定性寻帧引擎且零外部脚本或 CDN URL。采用清晰 JetBrains Mono 等宽排版并配「Copy Code」→「Copied」信号翡翠光晕（`#10B981`）勾选确认。
   布局：`fixed inset-y-0 right-0 z-40 flex flex-col bg-[#0A0D14]/96 backdrop-blur-2xl border-l border-[#1F2636]`，配备吸顶标签切换栏与独立滚动 JetBrains Mono 代码视口。
   动效：240ms `cubic-bezier(0.22, 1, 0.36, 1)` 水平滑入并叠加柔和黑曜遮罩。

## 素材
- font：通过 `@fontsource/space-grotesk`、`@fontsource/inter` 与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管 Space Grotesk（500/600/700）、Inter（400/500/600）与 JetBrains Mono（400/500/600/700）。零外部字体 CDN 链接。
- icon：安装 `lucide-react`（ISC）用于悬浮胶囊、控制弹层与代码抽屉中的 Play、Pause、Volume2、VolumeX、SlidersHorizontal、Download、Code2、Copy、Check、X、Gauge 与 Sparkles 图标。
- image：100% 程序化高 DPI HTML5 Canvas 2D 瑞士便当盒暗黑遥测舱、240° 精密刻度径向弧表、凹槽圆柱机械数字滚轮与解析弹道翡翠/琥珀微火花尾迹。零外部照片、零位图、零商业平台标志。
- video：100% 客户端离线导出，通过离屏 `HTMLCanvasElement`、`captureStream(60)` 与 `MediaRecorder`（VP9/VP8 WebM）及 2x PNG `toBlob()` 在浏览器本地生成并下载。

## 禁忌事项
- 首屏加载时绝不允许出现常驻顶部标题栏、常驻侧栏、常驻重型底部时间轴或页面页脚；全出血深邃黑曜（#07090E）100dvh 舞台必须将瑞士里程碑滚轮与径向弧表居中占据 >= 82% 视觉焦点，且仅保留右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 <= 40px）。
- 严禁在 `t = 0.00s–0.80s` 出现全零数字或空白暗屏开场：在 `t = 0.00s` 首帧，巨幅等宽数字滚轮（`1,250,000+` 活跃部署）、发光径向弧表与底部 3 格里程碑条必须已醒目明亮且锐利定格。
- 界面、悬浮胶囊、画布、弹层与可复制代码片段中严格零出现 `VibeFather` 或 `Template by VibeFather` 字符串（本纯动效舞台视觉上省略 [CREDIT]），且任何位置禁止出现 `Vibe Motion` 措辞。
- 严禁使用真实云服务商、监控品牌或商业注册平台名，且严禁在前端任意位置显示公历日期或年份。
- 禁止任何后端接口、远程 API 端点、统计脚本或运行时外部 HTTP 请求。
- 严禁在 `index.html`、TypeScript 源码或可复制的 `React / Motion`、`GSAP`、`Plain HTML` 代码标签页中出现任何外部 CDN URL（禁止 fonts.googleapis、fonts.gstatic、unpkg、jsdelivr 或 cdnjs 链接）。
- 严禁在任何位置使用 `href='./'` 或裸目录链接；交互操作仅使用 `<button>` 元素或 `href='#'`。
- 生产构建禁用 Source Map（在 `vite.config.ts` 中配置 `build.sourcemap: false`），并保持 `dist/` 体积远低于 20 MB。
- 严禁在首屏加载时自动播放 Web Audio；必须在用户显式点击音频静音/开启按钮后才初始化 `AudioContext`，且禁止加载外部 `.mp3`/`.wav` 文件。
- 严禁结合 `clip-path: inset(...)` 与 `IntersectionObserver` 隐藏元素；确保 1440x900 桌面端与 390x844 竖屏移动端均零控制台报错、移动端分层构图清晰（标签 `>= 12px`、悬浮胶囊上方预留 `>= 72px` 安全净空）且零横向溢出。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/kinetic-number-odometer-sparks · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
