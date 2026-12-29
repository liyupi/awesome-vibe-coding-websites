> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 动态数字里程碑重击计数特效

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的纯全视口 60fps 病毒式增长里程碑重击计数动效工作室，铺设于碳黑曜石冷峻建筑坐标网格之上。超大自适应等宽数字（[TARGET_FIGURE]）伴随纵向动态模糊呈指数级加速冲刺，并以带阻尼微镜头震动的力量重击定格，引爆点亮网格十字交点的三重径向电光酸绿冲击波环与 72 枚确定性种子几何彩屑火花，配备可选程序化 Web Audio 里程表滴答加速与次低音重击轰鸣、纯背景/透明 Alpha 切换、本地 60fps WebM 与 2x PNG 导出以及实时 Web / HyperFrames / Remotion 代码生成。

- 目标受众：需要强冲击力 60fps 里程碑庆祝短片与透明通道数据叠层的初创创始人、独立开发者、增长营销人员与动效工程师。
- 核心目标：打开即进入辨识度极高、充满张力的确定性 60fps 动态重击计数舞台（画布占比 85% 以上），呈现锐利等宽数字排版、冲击波物理质感与一键 WebM、2x PNG 及代码导出。
- 语气风格：冷峻瑞士网格精密感、电光金融级爆发力、强动势、醒目利落且极致锐利。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 Vite 配置中设置 `base: './'` 与 `build.sourcemap: false`，确保干净的相对路径静态部署且不生成 source maps。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（500、600、700），并在测量与绘制超大画布数字前等待 `document.fonts.ready`。
  - 将全部默认可编辑文案、变量绑定（[BRAND]、[TARGET_FIGURE]、[MILESTONE_LABEL]、[BADGE_TAG]、[CAPTION]）及解析后的初始前缀/数值/后缀字段、一键里程碑预设（`100,000+ ACTIVE BUILDERS`、`$1.2M ARR`、`1,000,000 API CALLS/MIN`、`99.99% UPTIME`）、电光金融配色盘以及实时参数化的 Web / HyperFrames / Remotion 代码生成器集中存放在 `src/content.ts`。
  - 在 `src/engine/counterSlamRenderer.ts` 中实现确定性 60fps Canvas 2D 动态渲染器，导出 `renderAt(ctx, width, height, elapsedSec, state)`：绘制带感应十字交点的冷峻建筑坐标网格（透明模式下干净跳过以保证纯正 Alpha 导出），使用 `ctx.measureText` 动态自适应缩放超大等宽 JetBrains Mono / Space Grotesk 数字以确保长数字串在 390px 移动端与 1440px 桌面端绝不裁切，在高速递增冲刺阶段绘制多采样纵向动态模糊拖影，执行精准重击过冲与阻尼确定性微镜头震动，展开 3 道途经即点亮网格节点的同心径向冲击波环，模拟 72 枚确定性种子彩屑/火花碎片（`renderAt` 内严格禁止 `Math.random()`），并在定格数字表面扫过一道锐利斜向镜面高光。
  - 在 `src/engine/exporter.ts` 中实现客户端本地 60fps WebM 视频录制（`canvas.captureStream(60)` + `MediaRecorder` 支持 vp9/vp8 回退，完整录制 6.5s 循环）与 2x PNG 静帧快照导出（在透明背景模式下保留真实 Alpha 透明度）。
  - 在 `src/engine/counterAudio.ts` 中实现程序化 Web Audio API 音效引擎，合成计数加速期间急促升调的数字里程表滴答声、重击锁定（`t=2.65s`）瞬间的 55Hz 骤降至 28Hz 正弦次低音重击轰鸣与干脆瞬态敲击声，以及轻盈晶莹火花散落尾音——严格仅在用户显式点击音效开关时初始化。
  - 暴露 `window.__MOTION_STUDIO__`，提供 `renderAt(tNorm)`、`setPlaying(bool)` 与 `getState()` 便于确定性逐帧拖动与校验。

## 变量
- [BRAND] — 初创团队或产品品牌名（默认：「伏特印记」）。展示在计数器上方锐利眉标中的虚构公司或社区名称。
- [TARGET_FIGURE] — 带前缀/后缀的目标里程碑数值（默认：「100,000+」）。完整里程碑数值，自动解析为可独立编辑的前缀、数值与后缀字段（如 `100,000+` 或 `$1.2M`）。
- [MILESTONE_LABEL] — 数值下方醒目里程碑主标签（默认：「活跃构建者」）。紧贴定格大数字下方印刻的精炼大写里程碑单位。
- [BADGE_TAG] — 眉标状态徽章文案（默认：「增长里程碑」）。与 [BRAND] 并列显示于计数器上方的简短大写里程碑徽章。
- [CAPTION] — 精致增长副标（默认：「经核验网络里程碑 · 实时遥测」）。位于里程碑主标签下方的简洁单行宽字距副标。
- [CREDIT] — 在页脚（折叠抽屉底部）保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/kinetic-number-counter-milestone-fx（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

## 设计规范
### 色彩
- 碳黑虚空 `#06070A` — 深邃冷峻的黑曜石工作室画布，最大化凸显大数字冲击力与冲击波辉光
- 建筑格线 `#151923` — 精密 1px 建筑坐标网格细线与画幅定位对准标记
- 十字钢灰 `#272F42` — 克制的网格交叉点加号刻度与校准水平标尺线
- 电光酸绿 `#C8FF2E` — 核心电光金融冲击波环、前缀/后缀高亮、火花内核及活跃工作室胶囊强调色
- 等离子天青 `#38BDF8` — 次级冲击波回响环、天青菱形火花碎片与镜面扫光高光边
- 动能纯白 `#F8FAFC` — 超大高对比度定格等宽数字与强冲击力 [MILESTONE_LABEL] 主标
- 黑曜玻璃 `#0F121A` — 右下角紧凑工作室控制胶囊与折叠抽屉底面
- 遥测轻雾 `#8B95A8` — 眉标文字、克制 [CAPTION]、片段时间码与次级控制标签

### 字体排印
- 超大动态等宽计数数字、片段时间码与代码导出：JetBrains Mono (OFL)，字重 500/600/700
- 醒目大写 [MILESTONE_LABEL]、眉标印记与 [CAPTION]：Space Grotesk (OFL)，字重 500/600/700
- 工作室抽屉控件、滑块与预设标签：Inter (OFL)，字重 400/500/600

### 布局与动效
- 间距与布局：纯全视口工作室画布（`100vw × 100dvh`，`overflow: hidden`），有效动效区域占比 85% 以上。核心计数器在安全水平留白内（390px 移动端 `width - 44px`，1440px 桌面端最大 `1180px`）通过画布 `ctx.measureText` 动态自适应字号，确保任意长度的目标数字都保持居中锐利、完整不裁切且零水平溢出。折叠工作室胶囊在桌面端固定于右下角 16px 内边距处（`<640px` 移动端适配为底部 12px 内边距悬浮条）。
- 圆角规范：冷峻坐标网格框与标尺刻度保持凌厉直角（0px–2px）；眉标里程碑徽章采用 6px 切角精密圆角；右下角工作室胶囊采用 9999px 全圆角，折叠抽屉采用 14px 暗色玻璃圆角。
- 动效规范：通过 `renderAt(ctx, width, height, elapsedSec, state)` 驱动确定性 60fps 6.5 秒无缝里程碑重击序列，流畅衔接网格校准蓄力、高速模糊递增、重击锁定与冲击波爆发以及英雄定格。
- 动效规范：第一幕（0.00s–0.55s）冷峻网格校准：眉标印记（[BRAND] · [BADGE_TAG]）利落锁定，对称水平比例刻度自中心向两侧展开，计数器从 0 唤醒并迅速蓄积紧绷张力。
- 动效规范：第二幕（0.55s–2.65s）超高速等宽冲刺与动态模糊：超大等宽数字从 0 呈指数级飞速逼近 [TARGET_FIGURE] 解析后的目标值（精准保留小数位与千分位逗号），高速跳动的右侧数字后拖曳多采样纵向动态模糊残影，舞台镜头轻微前推（`scale 0.94 -> 1.05`）。
- 动效规范：第三幕（2.65s–3.25s）重击锁定、冲击波环与彩屑火花：精准目标数值（[TARGET_FIGURE]）伴随调校过冲冲击（`scale 1.18 -> 0.97 -> 1.0`）与确定性 220ms 阻尼微镜头震动狠狠定格于中心；三道错落扩散的径向冲击波环（电光酸绿 `#C8FF2E` 与等离子天青 `#38BDF8`）横扫冷峻网格并在触及十字交点时瞬间点亮节点，同时 72 枚确定性种子几何彩屑/火花碎片带空气阻力与重力抛物线向四周迸射。
- 动效规范：第四幕（3.25s–5.80s）英雄里程碑定格与镜面扫光：醒目 [MILESTONE_LABEL] 与宽字距 [CAPTION] 在定格数字下方干脆印出，一道明亮斜向镜面高光利落掠过数字表面，火花优雅缓飘淡出。
- 动效规范：第五幕（5.80s–6.50s）无缝循环复位：干净的透明度/缩放快门过渡衔接回第一幕；在 `prefers-reduced-motion` 下直接定格于标志性重击后英雄帧（`elapsedSec = 3.55s`），清晰展示锐利定格里程碑数值、发光冲击波光环、悬浮火花碎片与醒目 [MILESTONE_LABEL]。
- 图像与视觉：100% 在 HTML5 Canvas 2D 中程序化渲染，零外部位图素材：带感应十字交点的冷峻建筑微网格、精准水平定位刻度、带多采样纵向动态模糊与斜向镜面高光的超大自适应等宽数字、三重加色扩散冲击波环以及 72 枚电光酸绿、天青与纯白几何种子火花。

## 页面与区块
### [BRAND] — 动态数字里程碑重击计数特效 (`index.html`)
1. **全视口动态计数重击舞台** — 占据屏幕 85% 以上的全视口 60fps 碳黑曜石冷峻网格动效画布，零常驻侧边栏、顶部导航栏或营销文案。正中央，随视口宽度自动适配字号的超大等宽数字携纵向动态模糊从零狂飙冲刺并狠狠定格于目标值（[TARGET_FIGURE]，默认 `100,000+`），背后三重扩散的电光酸绿与等离子天青径向冲击波环瞬间点亮周围冷峻网格十字交点，并伴随 72 枚确定性种子几何彩屑火花向四周炸裂。数字正上方铆定一枚紧凑切角眉标（「[BRAND] · [BADGE_TAG]」），正下方依次呈现醒目大写主标签（[MILESTONE_LABEL]，默认「活跃构建者」）与 [CAPTION]（「经核验网络里程碑 · 实时遥测」）。切换至透明背景时清空碳黑虚空与网格底色并显示克制的深中性 Alpha 棋盘格，同时保持动态数字、冲击波环、火花与文字 100% 纯净透明，便于直接叠加进任意视频剪辑轨道。
   布局：固定 `100vw × 100dvh` 视口（`overflow: hidden`）。动态 `ctx.measureText` 自适应缩放确保无论数字多长，在 `1440×900` 桌面端与 `390×844` 移动端均居中锐利、零裁切且严格 0px 水平溢出。支持全画幅（Full Bleed）、16:9 宽屏与 9:16 竖屏安全框参考线。
   动效：页面加载即以 60fps 自动循环播放 6.5s 确定性动画（`prefers-reduced-motion` 下定格于重击后英雄帧 `t=3.55s`），全部画面严格由 `renderAt(elapsedSec)` 驱动。支持空格键播放/暂停、`R` 键即时重新重击，以及直接点击画布重放冲击。
2. **右下角紧凑工作室胶囊与折叠抽屉** — 固定于右下角并强制包裹 `data-vf-stage-chrome` 属性的紧凑暗色玻璃悬浮控制胶囊，确保缩略图与悬停预览录屏纯净无杂质，同时为在线访问者提供即刻编辑与导出能力。默认收起。包含：播放/暂停按钮、重新重击重播按钮、带幕次标记（Charge、Spin、Slam、Hold）的交互式时间轴进度条与等宽片段时间码（如 `03.5s / 06.5s`——仅限片段播放秒数）、Web Audio 音效开关按钮（默认静音；开启后合成里程表滴答加速、深沉 55Hz 次低音重击轰鸣与火花微响）、背景切换按钮（纯冷峻网格 vs 透明 Alpha 棋盘格），以及 `Studio` 抽屉开关按钮，展开后在胶囊上方浮现黑曜石玻璃三标签面板：（1）Controls — 爆款里程碑快捷预设（`100,000+ ACTIVE BUILDERS`、`$1.2M ARR`、`500K DOWNLOADS`、`99.99% UPTIME`）、可实时编辑的 Brand、Target Number、Prefix、Suffix、Milestone Label 与 Caption 输入框、配色盘预设（Volt Acid、Plasma Cyan、Crimson Surge、Solar Gold）、冲击强度滑块（动态模糊 + 震动 + 火花密度）与画幅安全框（Full / 16:9 / 9:16）；（2）Export — `Export 60fps WebM`（完整录制 6.5s 确定性 60fps 重击片段并显示实时百分比进度，下载无水印 `.webm`）与 `Export 2x PNG`（导出当前帧 2× 高清静帧，透明模式下保留纯正 Alpha 通道）；（3）Code — 实时参数化可一键复制的三套代码标签页：Web（Canvas 2D 确定性 ES 模块）、HyperFrames（调用 `renderAt(t)` 的确定性 HTML/JS 合成）与 Remotion（基于 `useCurrentFrame` 与 `useVideoConfig` 的 React TSX 合成）。低调的 [CREDIT] 署名链接（"Template by VibeFather" -> https://vibefather.ai/t/kinetic-number-counter-milestone-fx）收置于抽屉底部。
   布局：固定右下角（`bottom: 16px, right: 16px, z-index: 30`），外层容器带 `data-vf-stage-chrome`。桌面端为紧凑单行（高度 `<= 46px`）；移动端（`< 640px`）自动适配为底部停靠悬浮条（`left: 12px, right: 12px, bottom: 12px`），严格零水平溢出。展开抽屉悬浮于胶囊上方（`max-width: min(360px, calc(100vw - 24px))`，`max-height: 62dvh` 内部滚动），支持按钮、Escape 键与点击外部关闭。
   动效：抽屉开合采用利落的 `180ms cubic-bezier(0.16, 1, 0.3, 1)` 暗色玻璃滑入淡出，配电光酸绿悬停边框强调与 WebM 录制期间的脉冲录屏红点。

## 素材
- 图标：安装 `lucide-react` (ISC 协议) 提供极简工作室 HUD 图标（Play、Pause、RotateCcw、Volume2、VolumeX、Layers、SlidersHorizontal、Download、Code2、Copy、Check、X、Video、Image、Zap）。
- 字体：通过 npm 本地引入 `@fontsource/space-grotesk`、`@fontsource/inter` 与 `@fontsource/jetbrains-mono`（OFL-1.1）。零外部字体 CDN 请求。
- 图像：全部冷峻建筑坐标网格线、感应十字交点、动态模糊等宽数字、径向冲击波环与 72 枚确定性种子彩屑/火花碎片均 100% 在 HTML5 Canvas 2D 中程序化绘制，零外部图片。

## 禁忌事项
- 禁止在舞台、预设、代码或导出片段任何位置包含真实初创公司、SaaS、金融科技、社交平台或商用视频剪辑软件品牌名。
- 禁止在前端界面任何位置显示日历日期、年份、季度（如 Q4）或墙钟时间戳——仅展示里程碑数据指标与片段播放时间码（`03.5s / 06.5s`）。
- 禁止在折叠工作室抽屉之外添加任何顶部导航栏、常驻侧边栏、营销说明段落或可见页面页脚——动效画布必须占据 85% 以上视口。
- 禁止遗漏右下角控制胶囊与折叠抽屉外层包裹元素上的 `data-vf-stage-chrome` 属性。
- 禁止将任何 VibeFather 标识或署名直接放置于动效舞台上；可选 [CREDIT] 链接仅可收置于折叠抽屉底部。
- 禁止在界面、注释或导出代码片段中提及任何竞品平台或外部视频工具品牌名。
- 禁止加载任何外部字体、图片、音频文件、脚本或 CDN 资源；使用 Vite `base: './'` 与 `sourcemap: false` 将一切打包至本地 `dist/`。
- 禁止在 `renderAt(elapsedSec)` 中调用 `Math.random()`——确保数字冲刺、动态模糊、镜头震动、冲击波环与全部 72 枚彩屑火花 100% 确定性。
- 禁止页面加载时自动播放 Web Audio；必须严格在用户显式点击音效开关时初始化 AudioContext。
- 禁止在 `390×844` 移动端或 `1440×900` 桌面端出现数字裁切、副标重叠或水平溢出。

---
— 提示词由 VibeFather 原创 · https://vibefather.ai/t/kinetic-number-counter-milestone-fx · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 授权）· 下架申诉：https://vibefather.ai/takedown
