> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 速度线冲击硬切转场特效

严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你的自定义内容，其余视觉、架构与交互细节保持不变。

## 简介
一个纯全屏 100vw x 100vh 战术电竞风格动效模块，为 [BRAND] 呈现高速径向动态速度线、色差缩放冲击帧与双场景硬切转场，搭载确定性 60fps `renderAt(t)` 播放引擎、实时标题/配色/速度线密度自定义、浏览器本地离线 60fps WebM 与 2x PNG 导出、可选 Web Audio 冲击音效合成，以及可一键复制的 Web、HyperFrames 与 Remotion 代码片段。

- 目标受众：制作快节奏开场钩子与高燃场景硬切的电竞视频剪辑师、游戏内容创作者、预告片导演及产品发布营销团队。
- 核心目标：打造极具辨识度、广电级精度的日漫/战术电竞动态冲击转场，在 1440x900 桌面端与 390x844 移动端于 `t=0` 瞬间即呈现满血冲击巅峰帧，并支持即刻离线视频/静态图及代码导出。
- 整体调性：高电压、剃刀般锐利的战术电竞动态张力与强烈剪辑冲击反差。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/archivo-black (OFL-1.1)、@fontsource/chakra-petch (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态 CDN 托管输出纯净。
  - 在 `src/main.tsx` 中引入 `@fontsource/archivo-black/400.css`、`@fontsource/chakra-petch/600.css`、`@fontsource/chakra-petch/700.css`、`@fontsource/jetbrains-mono/500.css` 与 `@fontsource/jetbrains-mono/700.css`，并在初次渲染前等待 `document.fonts.ready`。
  - 在 `src/content.ts` 中集中维护可编辑默认变量（[BRAND]、[PRIMARY_HEADLINE]、[SECONDARY_HEADLINE]、[SUB_BADGE]、[ACCENT_COLOR]）与 3 套电竞配色预设。
  - 在 `src/engine/impactCutEngine.ts` 中基于 100% 确定性固定种子伪随机数生成器（`mulberry32`）构建径向速度线与四拍冲击硬切渲染器，导出 `renderAt(ctx, width, height, tSeconds, config)` 并绑定至 `window.__vfRenderAt(t)`。
  - 在 `src/engine/audioEngine.ts` 中构建可选 Web Audio API 合成引擎（滤波白噪上升风声、58Hz 超低音下潜与精准对齐硬切节点的清脆金属撞击瞬态），在用户主动触发前保持严格静音。

## 变量
- [BRAND] — 品牌或赛事名称（默认：「疾锋联赛」）。印刻在 HUD 战术标注与生成代码片段中的简短品牌标识。
- [PRIMARY_HEADLINE] — 场景 A 冲击主标题（默认：「突破极限」）。锁定于 `t=0` 首屏巅峰冲击帧的强力短标题。
- [SECONDARY_HEADLINE] — 场景 B 硬切揭示标题（默认：「制霸赛场」）。紧随光学冲击帧砸入画面的高燃揭示短标题。
- [SUB_BADGE] — 战术遥测角标文案（默认：「疾锋竞技 · 09 号战区 · 冲击硬切」）。呈现于倾斜角落 HUD 条内的紧凑技术副标（严禁出现公历日期）。
- [ACCENT_COLOR] — 核心高电压强调色 HEX（默认：`#CEFF1A`）。驱动速度线高光、斜切警示箭纹与冲击波环的高可见度霓虹电光色。
- [CREDIT] — 在页脚保留一个低调的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/speed-lines-impact-cut-transition-fx（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。若你修改了变量值，请保持相同长度、语气与结构改写所有标题、文案、标签与画面文字；布局、配色、字体与动效规范保持不变。
将全部文案、资源路径与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换内容。

## 设计规范
### 色彩系统
- 战术碳黑深空 `#07080C` — 全屏工作室主舞台虚空与深邃冲击底色
- 超高压荧光黄绿 `#CEFF1A` — 标志性电光强调色，用于动态速度线、倾斜徽章填充与冲击波环
- 等离子绯红 `#FF2449` — 次级动态色差偏移层、警示斜纹与场景 B 劈砍高光
- 光学钨丝纯白 `#FAFBFF` — 锐利主展示标题与毫秒级光学反相闪白冲击帧
- 枪灰装甲板岩 `#151924` — 低调战术背景几何甲片、斜向警戒带与 HUD 框线点缀

### 字体排版
- 冲击硬切主标题：Archivo Black (OFL)，字重 400
- 战术副标题与界面：Chakra Petch (OFL)，字重 600/700
- 遥测数据与时间码：JetBrains Mono (OFL)，字重 500/700

### 布局与动效
- 间距规范：全出血 100vw x 100vh 舞台零外边距；战术取景器四角 L 形框线在桌面端内缩 28px、移动端内缩 16px；右下角悬浮控制胶囊距视口边缘 16px。
- 圆角规范：舞台速度徽章与 HUD 条采用 0px–2px 硬朗战术切角；右下角极简控制胶囊为 9999px 全圆角，可折叠抽屉采用 12px 切角容器。
- 动效细节：确定性 4.0 秒无缝四拍剪辑循环，精准锚定在 `t=0.00s` 即呈现满载肾上腺素的主视觉冲击巅峰帧。
- 动效细节：第一拍（0.00s–0.90s）：场景 A「[PRIMARY_HEADLINE]」以 -7deg 动态斜切居中锁定，叠加 RGB 色差重影（[ACCENT_COLOR] + `#FF2449`）、脉冲同心冲击环，以及 160 条固定种子渐细径向速度线环绕中央清晰焦点椭圆疾驰。
- 动效细节：第二拍（0.90s–1.45s）：漩涡蓄力加速——径向速度线数量与笔触粗细呈指数级暴涨，镜头视场急速拉近（1.0 -> 1.22x）并伴随确定性高频微后坐力震颤，斜向战术快门刀片向中心合拢。
- 动效细节：第三拍（1.45s–1.72s）：3 帧光学冲击爆闪切镜（反相钨丝白 `#FAFBFF` 星爆多边形配锐利黑墨裂纹射线 -> 高压电光 [ACCENT_COLOR] 反相剪影闪帧 -> 绯红/炭黑交叉劈砍硬切）。
- 动效细节：第四拍（1.72s–4.00s）：场景 B「[SECONDARY_HEADLINE]」以临界阻尼缩放过冲（1.45x -> 1.0x）重磅砸入，双层冲击波环向外扩散，伴随速度线爆冲并在 3.25s–4.00s 通过斜向鞭扫刀片硬切无缝切回 `t=0.00s`。
- 视觉画面：100% 程序化 HTML5 Canvas 2D 矢量几何绘制，涵盖固定种子渐细径向速度楔线、星爆冲击多边形、斜向警示箭纹带、半调能量环与锐利角落 HUD 括号，零外部图片或视频素材。

## 页面与区块
### [BRAND] — 速度线冲击硬切转场特效 (`index.html`)
1. **全屏动态冲击硬切舞台** — 在纯战术碳黑深空（`#07080C`）上铺满 100vw x 100vh，无任何顶栏、侧边栏或营销文本。以确定性 60fps 逐层渲染 Canvas 画面：（1）深邃径向暗角与缓慢旋转的战术刻度环；（2）160–240 条固定种子程序化渐细径向速度线沿中央焦点椭圆汇聚疾驰，带长短变化、频闪脉冲与强调色高光；（3）动态斜切主标题锁定区，在「[PRIMARY_HEADLINE]」（场景 A，于 `t=0` 瞬间以巅峰冲击态亮相）与「[SECONDARY_HEADLINE]」（场景 B，冲击硬切后强力揭示）之间切换，采用 Archivo Black 字体叠加锐利色差分层残影、斜切下划线刀锋条与悬浮「[SUB_BADGE]」眉标板；（4）四角战术取景 L 形框线与克制的速度遥测标注（`VEL // 100%`、`CUT // A->B`）分布于上方边角，绝不与右下角控制胶囊碰撞。
   布局：全屏 DPR 自适应 `<canvas>`（`100vw x 100vh`）。在 1440x900 桌面端，主展示标题放大至约 128px，四周留有充沛的径向速度线跑道环抱中心椭圆；在 390x844 竖屏移动端，自动将多词标题整洁折行为两行粗壮堆叠排版（约 54px–64px），并动态适配中央净空椭圆半径，使速度线极具张力地框住文字而不切割字形可读性。
   动效：通过 `requestAnimationFrame` 以 60fps 自动连续循环播放，并暴露 `window.__vfRenderAt = (seconds: number) => void` 以支持逐帧确定性渲染。点击舞台可瞬时切换播放/暂停；键盘空格键控制播放/暂停，左右方向键以 +/- 1 帧（1/60s）步进。遵循 `prefers-reduced-motion`，默认定格于锋利的 `t=0` 冲击巅峰帧直至用户点击播放。
2. **极简右下角悬浮控制胶囊** — 固定在距右下角 16px 处，外层唯一包裹容器必须携带 `data-vf-stage-chrome` 属性。初始加载时折叠为紧凑暗黑战术悬浮胶囊，内含：播放/暂停按钮、带硬切节点刻度标记的交互时间轴与等宽时间码（`00.00s / 04.00s`）、静音/开启音效按钮（加载默认静音）、自定义抽屉开关、导出按钮与代码抽屉开关。
   布局：`fixed bottom-4 right-4 z-50 flex items-center gap-1.5 rounded-full border border-white/15 bg-[#0C0E14]/88 backdrop-blur-md px-3 py-1.5 shadow-2xl`，在 390px 移动端严格约束于 `calc(100vw - 32px)` 内。
   动效：干脆的 140ms 悬停高亮与按压缩放反馈（`0.96`）；播放状态下展示实时强调色脉冲圆点。
3. **可折叠实时自定义与离线导出抽屉** — 在同一 `data-vf-stage-chrome` 包裹容器内从右下角胶囊上方展开。自定义控件包含 `[BRAND]`、`[PRIMARY_HEADLINE]`、`[SECONDARY_HEADLINE]`、`[SUB_BADGE]` 实时文本输入框、强调色取色器、3 套战术电竞配色预设（「超高压电光」荧光黄绿 + 绯红、「等离子过载」炽红 + 琥珀、「赛博钴蓝」电光青 + 品红），以及倍速滑块（0.25x–2.0x）、速度线密度（80–260 条）、镜头后坐力抖动强度（0–100%）与画幅裁切辅助线（`Full Stage`、`16:9`、`9:16`、`1:1`）。导出区执行纯本地离线渲染：「导出 2x PNG」（按所选画幅导出当前精确时间戳 `t` 的 2 倍清静帧）与「导出 60fps WebM」（通过 `captureStream(60)` + `MediaRecorder` 以 60fps 录制完整 4 秒冲击硬切循环，配实时进度条并下载无水印 `.webm` 文件）。
   布局：稳固锚定在右下角胶囊上方（`w-[344px] max-w-[calc(100vw-32px)] max-h-[72vh] overflow-y-auto rounded-xl border border-white/15 bg-[#0C0E14]/95 backdrop-blur-xl p-4`）。
   动效：160ms 利落弹性展开动画；即使处于暂停态，任何参数改动都会在当前时间戳 `t` 瞬间重绘画布。
4. **可折叠 Web、HyperFrames 与 Remotion 代码抽屉** — 在 `data-vf-stage-chrome` 容器内锚定于右下角胶囊上方，提供三个实时模板化代码标签页，自动注入当前标题、配色、速度与密度参数：（1）`Web` — 独立 Canvas 2D + 确定性 `renderAt(t)` 运行时；（2）`HyperFrames` — 声明式 HyperFrames HTML 模块（`data-start='0' data-duration='4'`），将 `window.__hfSeek(t)` 接入 `renderAt(t)`；（3）`Remotion` — TypeScript React 组件，结合 `useCurrentFrame()` 与 `useVideoConfig()` 驱动 `renderAt(frame / fps)`。附带一键复制按钮与视觉反馈。
   布局：锚定在右下角胶囊上方（`w-[460px] max-w-[calc(100vw-32px)] max-h-[72vh] flex flex-col rounded-xl border border-white/15 bg-[#0C0E14]/95 backdrop-blur-xl overflow-hidden`）。
   动效：瞬时切换标签并配电光强调色指示条，复制后展示 1.5s「已复制」状态提示。

## 素材
- font：通过 npm 包自托管 `@fontsource/archivo-black` (400)、`@fontsource/chakra-petch` (600, 700) 与 `@fontsource/jetbrains-mono` (500, 700)，由 Vite 打包，零外部字体 CDN。
- icon：在右下角 `[data-vf-stage-chrome]` 控制胶囊与抽屉内使用 `lucide-react` (ISC) 图标；所有径向速度线、星爆冲击帧与 HUD 准星均由 HTML5 Canvas 程序化绘制。

## 禁忌事项
- 严禁在工作室舞台周围添加任何常驻顶部导航栏、侧边栏、页脚、营销文案或功能卡片网格。
- 严禁在右下角悬浮胶囊及可折叠抽屉的外层容器中遗漏 `data-vf-stage-chrome` 属性。
- 严禁在 `t=0` 以空白或暗场渐显开局；`t=0` 必须立即呈现标志性的高电压径向速度线冲击主构图。
- 严禁在逐帧渲染函数中使用 `Math.random()`；所有速度线角度、长度与微抖动脉冲必须源自时间戳 `t` 与固定种子的确定性运算。
- 严禁出现真实电竞联赛名称、受版权保护的动漫素材、公历日期/年份、竞品名称或任何外部 CDN 链接。
- 严禁未经用户交互自动播放 Web Audio；严禁输出 Source Map 或后端路由；确保在 1440x900 与 390x844 分辨率下零控制台报错。

---
— 提示词由 VibeFather 出品 · https://vibefather.ai/t/speed-lines-impact-cut-transition-fx · CC BY-NC 4.0（非商业免费；商业用途需持有 VibeFather Pro 授权）· 下架申诉：https://vibefather.ai/takedown
