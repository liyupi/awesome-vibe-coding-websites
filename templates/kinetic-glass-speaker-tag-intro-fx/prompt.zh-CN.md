> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 动态光学玻璃嘉宾字幕条特效

严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你的自定义内容，其余视觉、架构与交互细节保持不变。

## 简介
一个纯全屏 100vw x 100vh 柔光磨砂日光工作室动效模块，为 [BRAND] 呈现折射光学玻璃质感的嘉宾下三分之一字幕条与章节开场标签，具备真实离屏高斯模糊背景折射、斜向镜面高光扫边、基于 `window.__vfRenderAt(t)` 的确定性 60fps 临界阻尼弹簧编排、可切换棚拍/绿幕/透明通道背景、离线 60fps WebM 与真透明通道 2x PNG 导出、可选清澈玻璃谐音 Web Audio 音效，以及 Web / HyperFrames / Remotion 三端代码面板。

- 目标受众：为产品发布会、人物访谈、技术播客与长视频讲解添加精致嘉宾字幕条和章节卡的视频创作者、播客主理人、大会制片人与 SaaS 创始人。
- 核心目标：交付一款极其锐利、具光学触感的广电级玻璃图形资产，在 1440x900 桌面端与 390x844 移动端于 `t=0` 即以稳态高辨识度构图亮相，并支持纯净离线视频与透明静帧导出。
- 整体调性：通透、精密研磨的光学日光极简美学，融合克制利落的广电排印与物理弹簧韵律。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，以适配相对路径静态托管。
  - 在 `src/main.tsx` 中引入 `@fontsource/plus-jakarta-sans/600.css`、`@fontsource/plus-jakarta-sans/700.css`、`@fontsource/plus-jakarta-sans/800.css`、`@fontsource/inter/400.css`、`@fontsource/inter/500.css`、`@fontsource/inter/600.css`、`@fontsource/jetbrains-mono/500.css` 与 `@fontsource/jetbrains-mono/600.css`，并在首次绘制前等待 `document.fonts.ready`。
  - 在 `src/content.ts` 中集中维护可编辑默认值（[BRAND]、[SPEAKER_NAME]、[SPEAKER_ROLE]、[CHAPTER_TAG]、[ACCENT_COLOR]）与背景模式预设。
  - 在 `src/engine/glassTagEngine.ts` 中实现确定性光学玻璃折射渲染器（通过离屏背景画布 + Canvas 2D 高斯模糊采样并裁剪至弹簧驱动的圆角玻璃卡片路径，使真实折射效果原生保留于导出的 PNG/WebM 中），导出 `renderAt(ctx, width, height, tSeconds, config)` 并绑定至 `window.__vfRenderAt(t)`。
  - 在 `src/engine/audioEngine.ts` 中实现可选 Web Audio API 合成引擎（弹簧入场时的轻柔晶莹谐波玻璃铃音与收起时的细腻触觉轻响），在用户主动交互前保持严格静音。

## 变量
- [BRAND] — 频道或工作室名称（默认：「曦光影像」）。锚定在玻璃嘉宾标签右侧分割线旁的简短广电标识。
- [SPEAKER_NAME] — 嘉宾或主讲人姓名（默认：「林晚晴」）。以粗体展示字重渲染的虚构嘉宾姓名，同时自动提取生成左侧棱镜徽章首字/缩写。
- [SPEAKER_ROLE] — 头衔或职务副标题（默认：「首席空间光学架构师」）。展示在嘉宾姓名下方的利落职务说明。
- [CHAPTER_TAG] — 章节或板块眉标（默认：「第二章 · 空间光影渲染」）。附带动态微型音频电平跳动条的紧凑技术章节徽章（严禁包含公历日期）。
- [ACCENT_COLOR] — 光学强调色 HEX（默认：`#2563EB`）。主导折射边缘染色、前置弹簧光轴与实时章节信标颜色。
- [CREDIT] — 在页脚保留一个低调的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/kinetic-glass-speaker-tag-intro-fx（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。若你修改了变量值，请保持相同长度、语气与结构改写所有标题、文案、标签与画面文字；布局、配色、字体与动效规范保持不变。
将全部文案、资源路径与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换内容。

## 设计规范
### 色彩系统
- 日光雪花石底色 `#EDF2F8` — 默认柔光磨砂日光画布基底，自带通透建筑漫射光晕
- 冰川焦散雾蓝 `#CFE0F7` — 在玻璃透镜后方轻盈流动的光学焦散丝带
- 折射磨砂玻璃白 `#FFFFFF` — 半透明多层磨砂玻璃表面填充（64% 透明度）与锐利顶部镜面倒角
- 精密钴蓝强调色 `#2563EB` — 领航弹簧光脊、首字母棱镜高光、章节动态电平条与镜面镶边色调
- 镜面天青高光 `#38BDF8` — 沿斜向扫光流转的虹彩棱镜边缘反射
- 广电深墨板岩 `#0D1321` — 达到 WCAG AAA 高对比度的嘉宾姓名文字与精细图标线条
- 沉静石墨职务灰 `#475569` — 次级嘉宾职务副标题与工作室分隔元信息

### 字体排版
- 嘉宾姓名展示体：Plus Jakarta Sans (OFL)，字重 600/700/800
- 职务副标与界面控件：Inter (OFL)，字重 400/500/600
- 章节胶囊与时间码：JetBrains Mono (OFL)，字重 500/600

### 布局与动效
- 间距规范：全出血 100vw x 100vh 纯净舞台；光学玻璃嘉宾标签遵循真实广电比例（1440x900 桌面端 640px x 124px，390x844 移动端流式 calc(100vw - 32px) 紧凑排布），水平内边距 22px；右下角悬浮胶囊距视口边缘 16px。
- 圆角规范：主嘉宾光学玻璃板采用 24px 透镜圆角，左侧棱镜徽章块采用 14px 圆角，章节标签与右下角舞台控制胶囊采用 9999px 全圆角。
- 动效细节：确定性 5.0 秒无缝广电循环周期，精准锚定在 `t=0.00s` 即呈现高辨识度稳态定格画面，确保封面缩略图与首帧绘制即刻惊艳。
- 动效细节：阶段 1（0.00s–2.20s）：主视觉稳态停留——玻璃卡片以 +/-2.5px 柔和垂直微浮态稳健悬停，斜向棱镜镜面光束在 0.4s–1.6s 从左至右洁净掠过玻璃表面，章节徽章内 4 根微型音频均衡条平滑律动。
- 动效细节：阶段 2（2.20s–2.95s）：错峰擦除退场——职务与姓名文案以 40ms 错峰向内遮罩收拢，玻璃胶囊沿 X 轴顺滑收缩回竖向钴蓝光脊，随后优雅向下滑出画面。
- 动效细节：阶段 3（2.95s–3.28s）：纯净日光焦散呼吸——330ms 视觉留白停顿，仅展示缓慢流动的磨砂棚拍光斑焦散。
- 动效细节：阶段 4（3.28s–5.00s）：临界阻尼弹簧入场与落位——强调色光脊以富有触感的物理过冲弹起（阻尼比 0.72，角频率 14 rad/s），伴随边缘折射闪光横向展开为折射玻璃板，依次利落揭示棱镜徽章、章节胶囊、嘉宾姓名、职务副标与品牌标识，严丝合缝回到 `t=0.00s` 精确状态。
- 视觉画面：100% 程序化 HTML5 Canvas 2D 光学图形绘制，包含动态日光焦散丝带、极细建筑棚拍网格、基于离屏模糊采样的真实折射玻璃板、多层棱镜倒角描边、柔美多段投影与几何棱镜徽章，零外部照片或位图素材。

## 页面与区块
### [BRAND] — 动态光学玻璃嘉宾字幕条特效 (`index.html`)
1. **纯全屏柔光日光与光学玻璃舞台** — 铺满 100vw x 100vh，无任何顶栏、侧边栏、营销段落或页脚。默认渲染通透的柔光日光工作室背景（`#EDF2F8` 基底上缓缓游弋冰川钴蓝与珍珠白光学焦散丝带，叠加若隐若现的建筑细线）。以宏大清晰的广电构图居中悬浮（并支持在抽屉中切换至「左下角广电位」或「右下角广电位」）的折射光学玻璃嘉宾标签包含：（1）左侧 4px 发光竖向 [ACCENT_COLOR] 弹簧光脊；（2）64x64 倒角玻璃首字母棱镜块，自动从「[SPEAKER_NAME]」提取标识字符并环绕轻缓旋转的几何轨道环；（3）高对比度核心排印区，含「[CHAPTER_TAG]」胶囊眉标与实时 4 柱音频电平跳动条、32px 粗体「[SPEAKER_NAME]」及 15px「[SPEAKER_ROLE]」；（4）右侧极细竖向分割线与大写等宽「[BRAND]」广电印记。真实的离屏 Canvas 模糊折射使动态背景光斑透过磨砂胶囊产生清晰可见的光学弯曲与扩散。
   布局：全屏 DPR 自适应 `<canvas>`（`100vw x 100vh`）。在 1440x900 桌面端，玻璃标签约 640px 宽居中呈现在充裕日光留白之中；在 390x844 竖屏移动端，自动适配为利落的 354px 宽紧凑构图，嘉宾姓名缩放至 22px，棱镜块收紧为 48px 并整洁换行或堆叠品牌印记，确保零字符裁切、零重叠，且绝不挤占右下角控制胶囊。
   动效：通过 `requestAnimationFrame` 实现确定性 60fps 持续播放，并暴露 `window.__vfRenderAt = (seconds: number) => void` 支持精确跳帧与自动化质检。点击舞台切换播放/暂停；遵循 `prefers-reduced-motion`，默认停留在锐利的 `t=0` 稳态玻璃帧直至手动播放。
2. **极简右下角悬浮控制胶囊** — 固定在距底边与右边各 16px 处，外层唯一容器必须携带 `data-vf-stage-chrome` 属性。默认折叠为轻盈浅色磨砂半透明胶囊（切换至深邃黑曜石背景模式时自动反转对比度），内含：播放/暂停切换按钮、交互时间轴与等宽时间码（`00.00s / 05.00s`）、声音静音/开启按钮（默认静音）、自定义抽屉开关、导出按钮与代码抽屉开关。
   布局：`fixed bottom-4 right-4 z-50 flex items-center gap-1.5 rounded-full border border-slate-900/12 bg-white/85 text-slate-900 backdrop-blur-md px-3 py-1.5 shadow-xl`，在 390px 移动端优雅适配 `calc(100vw - 32px)`。
   动效：160ms 平滑悬停高亮与触觉按压缩放，激活抽屉时胶囊按钮叠加光学强调色调。
3. **可折叠实时自定义与透明通道导出抽屉** — 在 `data-vf-stage-chrome` 容器内向上展开。自定义面板提供 `[SPEAKER_NAME]`、`[SPEAKER_ROLE]`、`[CHAPTER_TAG]`、`[BRAND]` 与 `[ACCENT_COLOR]` 的实时输入框，4 种一键切换背景模式（「柔光日光棚」默认、「深邃黑曜石发布会」暗色舞台、「广电绿幕键控」`#00B140` 纯色抠像底、「透明 Alpha 通道」棋盘格预览），舞台摆放位置切换（「居中展示」「左下角广电位」「右下角广电位」），玻璃磨砂模糊强度滑块、倍速调节（0.5x–2.0x）以及画幅辅助框（`Full Stage`、`16:9`、`9:16`、`1:1`）。导出面板执行纯离线本地渲染：「导出 2x PNG」（以 2 倍 DPR 渲染；当处于「透明 Alpha 通道」模式时自动省略棋盘格，导出真正晶莹透明的 Alpha 通道 PNG，直接拖入任意非编时间线即可叠加使用）与「导出 60fps WebM」（通过 `captureStream(60)` + `MediaRecorder` 以 60fps 录制完整 5 秒无缝循环并展示进度，直接下载无水印 `.webm`）。
   布局：锚定在右下角胶囊上方（`w-[348px] max-w-[calc(100vw-32px)] max-h-[72vh] overflow-y-auto rounded-2xl border border-slate-900/12 bg-white/95 text-slate-900 backdrop-blur-xl p-4 shadow-2xl`）。
   动效：180ms 弹性向上展开；所有文案与背景模式更改实时反映在画布上。
4. **可折叠 Web、HyperFrames 与 Remotion 代码抽屉** — 在 `data-vf-stage-chrome` 容器内于右下角胶囊上方展开，提供三个动态注入当前嘉宾信息、强调色、背景模式与布局定位的清爽代码标签页：（1）`Web` — 独立 Canvas 2D + `renderAt(t)` 运行时代码；（2）`HyperFrames` — 声明式 HyperFrames HTML 叠加层模块（`data-start='0' data-duration='5'`），将 `window.__hfSeek(t)` 绑定至 `renderAt(t)`；（3）`Remotion` — TypeScript React 组件，使用 `useCurrentFrame()` 与 `useVideoConfig()` 驱动 `renderAt(frame / fps)`。附带一键复制按钮与提示反馈。
   布局：锚定在右下角胶囊上方（`w-[460px] max-w-[calc(100vw-32px)] max-h-[72vh] flex flex-col rounded-2xl border border-slate-900/12 bg-[#0F172A]/96 text-slate-100 backdrop-blur-xl overflow-hidden shadow-2xl`）。
   动效：干脆的标签下划线滑动与 1.5s 复制成功确认徽章。

## 素材
- font：通过 npm 包自托管 `@fontsource/plus-jakarta-sans` (600, 700, 800)、`@fontsource/inter` (400, 500, 600) 与 `@fontsource/jetbrains-mono` (500, 600)，由 Vite 本地打包，严禁引用任何外部字体 CDN。
- icon：在右下角 `[data-vf-stage-chrome]` 控制胶囊与抽屉中使用 `lucide-react` (ISC) 图标；首字母棱镜、均衡电平条、镜面玻璃板与日光焦散全部由 HTML5 Canvas 程序化渲染。

## 禁忌事项
- 严禁在工作室舞台周围包裹任何常驻页眉、侧边栏、营销段落、客户证言或页脚。
- 严禁在右下角悬浮控制胶囊及所有可折叠抽屉的外层容器上遗漏 `data-vf-stage-chrome` 属性。
- 严禁在 `t=0` 以空白或隐藏帧开场；`t=0` 必须直接呈现锐利清晰、完整落位的光学玻璃嘉宾标签。
- 严禁使用任何真实人物姓名、第三方人像照片、真实大会/品牌名称、竞品名称、公历日期/年份或外部 CDN 链接。
- 严禁在「透明 Alpha 通道」模式下将预览棋盘格方块绘制进导出的透明 PNG 中；必须纯净清空导出画布，确保 PNG 保留完整真实的 Alpha 透明通道。
- 严禁页面加载时自动播放 Web Audio；严禁输出 Source Map 或发起后端调用；务必保证 1440x900 与 390x844 分辨率下零控制台报错。

---
— 提示词由 VibeFather 出品 · https://vibefather.ai/t/kinetic-glass-speaker-tag-intro-fx · CC BY-NC 4.0（非商业免费；商业用途需持有 VibeFather Pro 授权）· 下架申诉：https://vibefather.ai/takedown
