> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端应用下载徽章弹跳片尾动效

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、交互与技术细节保持不变。

## 简介
为 [BRAND] 打造的纯全视口 60fps 透明可用移动端应用发布片尾动效工作室。拥有光泽圆角矩形应用图标的阻尼弹簧弹跳落位与斜向镜面高光扫过、利落基线遮罩呈现的 [BRAND] 与 [TAGLINE] 排版动画、两枚零商标的磨砂玻璃胶囊徽章（[PRIMARY_BADGE] 与内置程序化二维码矩阵的 [SECONDARY_BADGE]）错峰弹入与微光游标扫掠、可选 Web Audio 玻璃风铃弹出音效、纯色/透明背景切换、本地无水印 60fps WebM 与 2x PNG 导出，以及实时参数化的 Web / HyperFrames / Remotion 代码生成。

- 受众：需要清脆、零商标 60fps 应用下载片尾动画与透明视频叠层的独立应用开发者、移动产品营销人员、动态设计师与视频创作者。
- 目标：首屏即呈现占据 85%+ 视口、明亮通透的确定性 60fps 磨砂日光片尾动效舞台，提供丝滑弹簧编排与一键 WebM、2x PNG 及代码导出，全程零外部请求。
- 语气：磨砂日光光学玻璃质感、温润触感、清脆通透、空气感与精密极简。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 Vite 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态产物在任意相对子路径下干净运行且不输出 sourcemap。
  - 在 `src/main.tsx` 中引入 `@fontsource/plus-jakarta-sans`（500、600、700、800）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500），并在绘制 Canvas 2D 字体前等待 `document.fonts.ready` 就绪。
  - 将所有默认可编辑文案、变量绑定（[BRAND]、[TAGLINE]、[PRIMARY_BADGE]、[SECONDARY_BADGE]、[APP_CATEGORY]）、配色预设、图标纹样与参数化代码导出模板统一集中在 `src/content.ts` 中。
  - 在 `src/engine/outroRenderer.ts` 中实现确定性 60fps Canvas 2D 渲染器，导出 `renderAt(ctx, width, height, elapsedSec, state)`，内置带种子的确定性二维码矩阵生成（三个标准定位方块 + 种子化时序/数据模块）与解析阻尼弹簧缓动（渲染循环内严禁调用 `Math.random()`）。
  - 在 `src/engine/exporter.ts` 中实现浏览器端 60fps WebM 视频录制（通过画布 `captureStream(60)` + `MediaRecorder`，优先 vp9 并回退 vp8 编码）与 2x 高清 PNG 帧快照下载（透明背景模式下完整保留真实 Alpha 通道）。
  - 在 `src/engine/outroAudio.ts` 中实现程序化 Web Audio 玻璃马林巴风铃合成器：图标落位时触发温润弹性轻弹音、品牌字标显现时触发柔和五度和声绽放、双徽章弹入时触发错峰双声玻璃气泡音、游标高光掠过时触发细腻闪烁轻响——严格在用户主动点击音频开关时初始化。
  - 在全局暴露 `window.__MOTION_STUDIO__`，提供 `renderAt(tNorm)`、`setPlaying(bool)` 与 `getState()`，用于确定性逐帧拖拽与自动校验。

## 变量
- [BRAND] — 应用或产品名称（默认：「光语笔记」）。显示在弹跳应用图标正下方的虚构移动应用主字标
- [TAGLINE] — 单行核心价值标语（默认：「随手记录语音灵感，秒级整理为清晰笔记」）。在应用名称下方顺滑上浮的精炼单行副标
- [PRIMARY_BADGE] — 主下载磨砂胶囊标签（默认：「下载移动应用」）。左侧磨砂玻璃徽章使用的通用无商标行动号召文案
- [SECONDARY_BADGE] — 二维码磨砂胶囊标签（默认：「扫码立即安装」）。右侧磨砂玻璃徽章配对程序化矢量二维码的通用文案
- [APP_CATEGORY] — 顶部或编排微标眉题（默认：「现已上线 · 移动客户端」）。简短精炼的状态眉题（不含应用商店品牌名、不含公历日期或年份）
- [CREDIT] — 在抽屉底栏保留精巧的 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/mobile-app-download-badge-bounce-fx（默认：保留；删除本行即可移除）

以下「页面与区块」中的文案按默认值撰写。若你修改了变量值，请按相同字数、语气和结构重写所有标题、标签与画布文字；布局、配色、字体与动效保持不变。
所有文案、资源路径与链接统一存放在单个内容文件（如 `src/content.ts`）中并按区块索引，方便后续只改数据不碰组件。

## 设计规范
### 配色
- 瓷白日光 `#F3F6FB` — 主磨砂日光光学玻璃动效舞台底色
- 蔚蓝折射 `#DCEBFF` — 舞台左上区域柔和的环境玻璃折射光晕
- 暖杏棱光 `#FDE6D8` — 舞台右下区域形成冷暖平衡的柔和棱镜光晕
- 钴蓝棱镜 `#2563EB` — 主应用图标渐变起始色、活跃微光描边与工作室强调色
- 炽阳珊瑚 `#FF5A36` — 自定义应用图标几何纹样与时间轴播放头的次级活力棱镜色
- 黑曜墨色 `#0F172A` — 高对比度品牌字标、主徽章标题与锐利二维码矩阵模块色
- 雾岩灰青 `#475569` — 标语正文、微胶囊眉题与次级工作室说明文字色
- 磨砂纯白 `#FFFFFF` — 半透明磨砂胶囊徽章主体底面（叠加透明层级、顶部内斜切高光与柔和投影）

### 字体
- 品牌主字标与磨砂徽章标题：Plus Jakarta Sans (OFL)，字重 500/600/700/800
- 副标、微胶囊眉题与工作室抽屉界面：Inter (OFL)，字重 400/500/600
- 片段时码、二维码元标注与代码导出片段：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：纯净全视口工作室画布（100vw × 100dvh，溢出隐藏），85%+ 区域为活跃动效舞台。居中垂直片尾构图保留充裕光学呼吸感（桌面端四周留白 40px+，移动端左右留白 20px），图标、字标、副标与双徽章层级疏密得当。折叠式控制胶囊在桌面端固定于右下角 16px 内边距处（<640px 移动端转为 12px 内边距底部悬浮条）。
- 圆角：圆角矩形应用图标采用连续超椭圆 26% 圆角比例与分层镜面描边；磨砂下载与二维码徽章采用 20px–9999px 利落胶囊形态；右下角控制胶囊采用 9999px 全圆角，折叠抽屉采用 16px 柔和玻璃圆角。
- 动效：通过 `renderAt(ctx, width, height, elapsedSec, state)` 驱动的确定性 60fps 6.0 秒无缝片尾时间轴：从图标弹落流畅演进至微光定格并平滑循环。
- 动效：第一幕（0.00s–1.25s）应用图标弹簧弹落与镜面高光扫过：超椭圆图标自 `-44px` Y 偏移与 `0.28` 缩放以欠阻尼弹簧过冲落入（峰值 `1.09 → 0.97 → 1.00`）并伴随 `-7°` 倾角柔顺回正；底部柔和椭圆接地投影随高度反向收缩；0.55s–1.15s 间一道 45° 半透明白色镜面高光斜向滑过玻璃图标表面并荡出轻微外圈光晕涟漪。
- 动效：第二幕（1.00s–2.05s）品牌字标与副标光学滑入：[APP_CATEGORY] 微标胶囊轻柔淡入，[BRAND] 自隐藏水平基线遮罩中向上滑入 24px 并伴随字距收紧锁定（`0.04em → -0.02em`），160ms 后 [TAGLINE] 以三次缓出曲线上浮 16px。
- 动效：第三幕（1.85s–3.05s）双磨砂徽章错峰弹入：左侧徽章（[PRIMARY_BADGE] 配极简手机下载箭头矢量图标）于 1.85s 弹性弹出（缩放 `0.72 → 1.05 → 1.00`，`+28px` Y 归零），180ms 后右侧徽章（[SECONDARY_BADGE] 配程序化矢量二维码方块）以同样阻尼弹簧节奏弹入并点亮清透磨砂边缘高光。
- 动效：第四幕（3.05s–5.30s）微光游标扫掠与二维码扫描光束：一枚克制极简的半透明玻璃光点游标轻盈浮现，先掠过下载徽章（触发斜向玻璃镜面扫光与 2px 磁吸轻浮反馈），再平滑滑至扫码徽章（在程序化二维码矩阵上点亮一道锐利钴蓝微扫描线），随后淡出并定格于宁静平衡的完整片尾构图。
- 动效：遵循 `prefers-reduced-motion`：默认直接停留在极具辨识度的完整片尾定格帧（`elapsedSec = 3.85s`），图标、字标、副标与双磨砂徽章清晰齐备，同时保持时间轴拖拽与播放按钮完全可交互。
- 视觉图像：100% 由 HTML5 Canvas 2D 程序化绘制，零外部位图资产：多径向磨砂日光折射光晕、细腻建筑感点阵玻璃肌理、带可选几何矢量纹样（Prism Wave、Orbit Ring、Spark Diamond、Pulse Bars）与斜向镜面扫光的斜切超椭圆应用图标、通用极简手机下载箭头图形、带标准定位图案的确定性矢量二维码矩阵、多层磨砂胶囊投影以及轻盈游标微光光环。

## 页面与区块
### [BRAND] — 移动端应用下载徽章弹跳片尾动效 (`index.html`)
1. **全视口磨砂日光片尾动效舞台** — 占据 85%+ 视口的 60fps 明亮磨砂日光工作室舞台，无常驻侧边栏、无顶部导航栏、无营销文字块。柔和的蔚蓝与暖杏玻璃折射光晕轻缓浮动于居中编排的移动应用发布片尾组合之后：(1) 带钴蓝棱镜与炽阳珊瑚分层矢量纹样、接地阴影与动态斜向镜面扫光的触感超椭圆应用图标；(2) 微型状态眉题胶囊 [APP_CATEGORY]、醒目 [BRAND] 展示字标与利落单行 [TAGLINE]；(3) 两枚完全通用、零商标的磨砂玻璃胶囊徽章（桌面端左右并列，移动端紧凑堆叠或优雅成对）：左侧胶囊内含极简移动设备向下箭头矢量图标、微标副题「立即获取」与粗体 [PRIMARY_BADGE]；右侧胶囊内含程序化绘制的锐利方形二维码矩阵、微标副题「扫码直达」与粗体 [SECONDARY_BADGE]。定格阶段，一枚柔和半透明微光游标依次掠过两枚胶囊，赋予卡片微幅磁吸抬升与斜向镜面高光，并在二维码矩阵上扫过一道细腻钴蓝激光束。切换至「透明背景」模式后，瓷白日光底色清除为干净的中性 Alpha 棋盘格，同时完整保留通透磨砂徽章、柔和阴影与真实透明通道，可直接用于视频后期合成。
   布局：固定 100vw × 100dvh 视口（`overflow: hidden`）。整体构图依据视口尺寸等比缩放，确保 1440×900 桌面端展现大气舒展的双胶囊横向组合，390×844 移动端自动将双磨砂徽章无缝转为纵向优雅堆叠，保留充足边距、清晰可读性、零裁切与零横向溢出；支持满幅、16:9 宽屏与 9:16 竖屏安全框参考线。
   动效：加载即按 60fps 在 6.0 秒确定性循环中自动流畅播放（开启 `prefers-reduced-motion` 时定格于招牌帧 `t=3.85s`），完全由确定性 `renderAt(elapsedSec)` 驱动；支持空格键播放/暂停与 `R` 键一键重播。
2. **右下角紧凑控制胶囊与折叠抽屉** — 固定于右下角的磨砂玻璃悬浮控制胶囊，外层容器强制携带 `data-vf-stage-chrome` 属性，保证封面抓拍与悬停预览视频纯净无遮挡，同时让真实用户畅享完整工作室操控。默认折叠。包含：播放/暂停按钮、快捷重播按钮、带关键帧阶段刻度（Icon、Type、Badges、Shimmer）与等宽片段时码（如 `03.8s / 06.0s` — 仅展示片段秒数）的交互时间轴滑块、Web Audio 音效开关（默认静音，开启后实时合成玻璃马林巴弹落音、字标和声、双徽章错峰气泡音与扫光轻响）、背景切换按钮（纯日光/深空玻璃底 vs 透明 Alpha 棋盘格），以及「Studio」按钮，点击可在胶囊上方展开 350px 磨砂玻璃抽屉，包含 3 个页签：(1) Controls（参数）— 实时编辑 Brand、Tagline、Primary Badge、Secondary Badge 与 Micro Kicker，切换配色预设（Cobalt Glass、Emerald Mint、Sunset Coral、Midnight Quartz）、图标纹样（Prism Wave、Orbit Ring、Spark Diamond、Pulse Bars）、舞台明暗表面（Frosted Daylight / Midnight Glass）、倍速（0.75x / 1.0x / 1.25x）与画幅安全框（Full / 16:9 / 9:16）；(2) Export（导出）— 「Export 60fps WebM」（确定性 60fps 录制完整 6.0 秒片尾循环并实时显示百分比进度，下载无水印 `.webm`）与「Export 2x PNG」（以 2× 分辨率下载当前帧，透明模式下完整保留真 Alpha 通道）；(3) Code（代码）— 实时参数化一键复制的 Web（独立 Canvas 2D ES 模块）、HyperFrames（调用 `renderAt(t)` 的确定性 HTML/JS 合成代码）与 Remotion（基于 `useCurrentFrame` 与 `useVideoConfig` 的 React TSX `<Composition>`）。抽屉底部低调展示 [CREDIT] 署名链接。
   布局：外层包裹 `data-vf-stage-chrome`，桌面端固定右下角（`bottom: 16px; right: 16px; z-index: 30`），单行紧凑高度不超过 46px；移动端（< 640px）切换为底部悬浮条（`left: 12px; right: 12px; bottom: 12px`）。展开抽屉浮于胶囊上方（`max-width: min(360px, calc(100vw - 24px))`，`max-height: 62dvh` 内部滚动），支持按钮、Escape 键或点击外部关闭。
   动效：抽屉开合采用 180ms `cubic-bezier(0.16, 1, 0.3, 1)` 玻璃弹簧滑入淡出，按钮具备清晰按压触感，录制 WebM 时展示柔和呼吸的钴蓝录制状态灯。

## 素材
- icon：安装 `lucide-react`（ISC 协议），提供极简工作室控制图标（Play、Pause、RotateCcw、Volume2、VolumeX、Layers、SlidersHorizontal、Download、Code2、Copy、Check、X、Video、Image、Sparkles）。
- font：通过 npm 自托管 `@fontsource/plus-jakarta-sans`、`@fontsource/inter` 与 `@fontsource/jetbrains-mono`（OFL-1.1 协议），零外部字体 CDN 请求。
- image：所有磨砂日光折射光晕、斜切超椭圆应用图标、几何应用纹样、通用手机下载图标、程序化二维码矩阵、磨砂胶囊层次与游标微光均 100% 由 HTML5 Canvas 2D 程序化绘制，零外部图片。

## 禁忌事项
- 严禁在画布、控件、预设或导出代码中出现任何真实移动应用商店 Logo、商标、商店品牌名或专有下载徽章图形。
- 严禁绘制高辨识度的商用智能手机硬件外观轮廓或品牌设备边框。
- 严禁在折叠抽屉之外添加顶部导航栏、常驻侧边栏、营销文案区、特性卡片网格或可见页脚——动效画布必须占据 85%+ 视口面积。
- 严禁遗漏右下角控制胶囊与折叠抽屉外层容器上的 `data-vf-stage-chrome` 属性。
- 严禁在界面或画布中显示任何公历日期、年份、发布日期或实时系统时间（仅允许如 `03.8s / 06.0s` 的片段播放时码）。
- 严禁在界面、代码或导出片段中提及任何真实商业品牌、影视剪辑软件名或竞品平台名。
- 严禁加载任何外部字体、图片、音频文件、脚本或 CDN 资源；全部资源本地打包至 `dist/`，Vite 配置 `base: './'` 与 `sourcemap: false`。
- 严禁在 `renderAt(elapsedSec)` 内调用 `Math.random()`——确保二维码矩阵、高光扫掠与弹簧编排 100% 确定性，以支持精确帧拖拽与 WebM/PNG 导出。
- 严禁页面加载时自动播放 Web Audio；`AudioContext` 必须严格在用户主动点击音频开关时初始化。
- 严禁在 390×844 移动端或 1440×900 桌面端出现徽章裁切、文字重叠或横向溢出。

---
— 提示词由 VibeFather 出品 · https://vibefather.ai/t/mobile-app-download-badge-bounce-fx · CC BY-NC 4.0（非商用免费；商业用途需 VibeFather Pro 授权） · 申诉下架：https://vibefather.ai/takedown
