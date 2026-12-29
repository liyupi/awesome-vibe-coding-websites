> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 弹性流变新手引导步骤器

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯白画布（#FFFFFF）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚轻盈明快的 4 步极简 Bento 工作区引导设置卡片：顶部配备弹性变形进度条与可随时点选跳转的 4 枚步骤胶囊，4 个真实交互步骤之间采用方向感知弹簧滑移转场（1. 工作区标识：预填「[DEFAULT_WORKSPACE]」、实时 URL 预览与 6 枚几何徽章；2. 主题强调色选择器：点击即时切换全卡主题色；3. 核心角色便当格：6 枚触感角色卡片；4. 启程庆祝页：个性化汇总预览卡与本地 Canvas 礼花绽放），配合轻快柔和的手势解锁 Web Audio 气泡弹出音效。静音开关、Controls 参数弹层与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 打造愉悦弹簧引导流程与多步设置卡片的前端开发者、产品设计师与 SaaS 创始人。
- 核心目标：在纯白画廊舞台中央呈现一枚充满生命力的 Bento 新手引导步骤器，让弹性变形进度条、任意步骤直跳、方向感知弹簧切换、实时主题色换肤、第 4 步礼花庆祝与轻快气泡音效自然丝滑、令人会心一笑。
- 整体调性：明快愉悦、纯白画廊质感、趣味触感 Bento 几何、弹性弹簧温度与极简克制。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/plus-jakarta-sans`（500, 600, 700, 800）、`@fontsource/inter`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500, 600）；零外部 CDN 链接。
  - 采用清晰模块化目录：`src/content.ts`、`src/types/onboarding.ts`、`src/lib/popAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/ConfettiBurstCanvas.tsx`、`src/components/ElasticStepProgress.tsx`、`src/components/SpringOnboardingStepper.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台画布严格保持纯均匀实色 `#FFFFFF`，严禁出现覆盖视口边缘的大面积径向渐变、柔彩底晕或触边装饰色块！将第 4 步礼花画布严格收纳在圆角卡片容器内部（`overflow-hidden`），确保外围纯白舞台锐利无瑕。
  - 在 `src/components/ElasticStepProgress.tsx` 中于卡片顶部构建动态强调色弹性进度轨道与 4 枚可点击步骤胶囊（「标识」「配色」「角色」「启程」）：当前激活胶囊丝滑延展为宽体彩色胶囊，已完成步骤化作清脆翡翠勾选胶囊，点击任意胶囊均立即以准确前进（+1）或后退（-1）方向弹簧滑移直达对应步骤。
  - 实现 4 个真实交互步骤，配方向感知水平弹簧滑移与交叉淡入转场（并保持舒适稳定主体高度以免底部按钮抖动）：第 1 步「工作区标识」——预填工作区名称输入框（「[DEFAULT_WORKSPACE]」）、实时规范化 URL 预览胶囊（JetBrains Mono 等宽「[WORKSPACE_DOMAIN]sunbeam-studio」）及 6 枚收纳于柔和 `#F8FAFC` 托盘中的几何徽章选择器；第 2 步「主题强调色选择器」——6 枚明快 Bento 色卡（电光钴蓝 `#2563EB` 默认、珊瑚橙 `#FF5A36`、春日薄荷 `#10B981`、灵动紫 `#7C3AED`、向日琥珀 `#F59E0B`、玫瑰绯红 `#E11D48`），点选瞬间实时同步全卡进度条、徽章底色、焦点环、高亮边框与主操作按钮；第 3 步「核心角色便当格」——6 枚触感角色 Bento 卡片（「产品设计」「前端工程」「创始人」「动效工艺」「用户研究」「独立开发者」，默认选中「产品设计」），支持轻松切换并带弹性勾选徽章；第 4 步「启程庆祝页」——实时个性化 Bento 汇总卡片完整呈现已选徽章、工作区名称、短链、主题色与角色标签，抵达瞬间自动触发卡片内本地 HTML5 Canvas 礼花绽放，并配「重放礼花」按钮与「[LAUNCH_CTA]」主按钮。
  - 在 `src/components/ConfettiBurstCanvas.tsx` 中纯本地使用 HTML5 `<canvas>` 于第 4 步卡片内渲染礼花（零外部礼花库）：以当前所选主题色盘发射锐利明快的几何矩形、圆点与彩带，具备真实重力与空气阻力飘落感，并在 `prefers-reduced-motion: reduce` 下自动停用粒子爆发。
  - 在 `src/lib/popAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次交互手势解锁）：跨第 1 至第 4 步依次奏响轻快上扬的木琴/气泡柔弹出音，点选徽章、色卡或角色卡片时发出清脆轻响，进入第 4 步或重放礼花时响起明朗的三音和谐庆祝和弦。
  - 确保 `SpringOnboardingStepper.tsx` 及其子组件与 `StageCornerChrome` 彻底解耦，使代码抽屉一键复制导出干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构工作区产品名（默认：「轻鸢协作」）。展示于页面标题与导出 TSX 文件头的虚构 SaaS 产品名。
- [DEFAULT_WORKSPACE] — 预填示例工作区名称（默认：「晴光工作室」）。预填于第 1 步输入框中的友好虚构工作区名称，使首屏生动饱满。
- [WORKSPACE_DOMAIN] — 工作区网址前缀（默认：「kitework.app/」）。与实时生成的短链拼接展示的等宽域名前缀。
- [PRIMARY_CTA] — 前进步骤按钮文案（默认：「继续」）。第 1 至第 3 步右下角主色推进按钮的文案。
- [LAUNCH_CTA] — 最终启程按钮文案（默认：「开启工作区」）。展示于第 4 步启程庆祝页的最终主操作按钮文案。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/spring-fluid-onboarding-stepper（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

## 设计规范
### 色彩
- 纯白画廊舞台 `#FFFFFF` — 默认 100dvh 均匀纯色舞台背景与卡片主表面
- 柔云便当托盘 `#F8FAFC` — 徽章选择器凹槽、URL 预览胶囊、角色卡片与汇总预览底色
- 锐利细线灰 `#E5E7EB` — 1px 卡片外边框、分隔线、输入框描边与未激活进度轨道
- 明晰炭黑主字 `#111827` — 步骤标题、工作区输入文字、选中角色标题与主界面文本（对比度 >16:1）
- 亲和石板副色 `#64748B` — 步骤说明、域名前缀、辅助标签与步数计数器（对比度 >4.8:1）
- 电光钴蓝默认主色 `#2563EB` — 默认激活主题强调色，驱动变形进度条、主按钮、选中徽章与聚焦环
- 欢悦珊瑚橙色卡 `#FF5A36` — 可选暖珊瑚主题配色与礼花彩带强调色
- 春日薄荷绿色卡 `#10B981` — 可选薄荷绿主题配色、已完成步骤勾选与就绪徽章
- 灵动紫罗兰色卡 `#7C3AED` — 可选鲜亮紫主题配色与礼花高光色
- 向日琥珀金色卡 `#F59E0B` — 可选暖金盏主题配色与庆祝星光强调色

### 字体排版
- 步骤主标题、角色卡名称、主按钮与抽屉标题：Plus Jakarta Sans (OFL)，字重 500/600/700/800
- 步骤辅助说明、工作区输入框、徽章文案与 Controls 界面：Inter (OFL)，字重 400/500/600
- 实时工作区 URL 短链预览、步骤计数与 TSX 代码：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距规范：全屏 100dvh 居中弹性舞台，将一枚明快纯白 Bento 新手引导卡正中置于充裕的 `#FFFFFF` 画廊留白之中。桌面端卡片宽 `clamp(448px, 38vw, 512px)`，内边距 24px，变形进度顶栏/动态步骤内容区/底部导航栏垂直间距 16px，全部步骤胶囊、色卡、角色卡片与按钮触控目标 ≥44px；390×844 手机端宽 `calc(100vw - 24px)`、内边距 18px、0px 水平溢出；右下角控制胶囊严格固定于距边 16px（`bottom-4 right-4`）。
- 圆角规范：纯白 Bento 卡片外壳 24px 圆角配 1px 极细边线；内部 Bento 子块（角色卡、色卡、汇总预览卡）16px 圆角；工作区输入框与徽章按钮 12px 圆角；弹性变形步骤胶囊、URL 徽章、主 CTA 按钮与右下角控制胶囊均为 9999px 全圆角。
- 动效：弹性变形步骤进度条：320ms `cubic-bezier(0.22, 1.24, 0.36, 1)` 激活胶囊宽度弹性延展并伴随跨 4 步丝滑进度填充。
- 动效：方向感知弹簧步骤滑移：300ms 匹配前进/后退方向的水平滑移（`+/-28px`）与透明交叉淡入。
- 动效：触感卡片与色卡回弹：180ms 清脆按压微缩（`scale 0.96`）及徽章、色卡、角色选中时的弹性勾选弹出。
- 动效：第 4 步本地 Canvas 礼花绽放：60fps 几何彩带与圆点喷发，具备真实重力与轻盈飘舞并严格收束于卡片边界内。
- 动效：减弱动态兼容：遵循 `prefers-reduced-motion: reduce`，将弹簧滑移与粒子礼花替换为干脆的即时淡入与静态庆祝徽章。
- 视觉素材：100% 纯代码 Bento 卡片表面、几何矢量工作区徽章、实时交互主题色卡、本地 HTML5 Canvas 礼花与 Lucide 矢量图标——零位图图片、外部字体或远程 URL。

## 页面与区块
### [BRAND] — 弹性流变新手引导步骤器 (`index.html`)
1. **纯白画廊舞台** — 全视口均匀纯白画布（`#FFFFFF`），零常驻导航栏、零营销文案、零侧边栏、零页脚、零 VibeFather 署名文字，正中聚焦展示唯一的弹性流变新手引导步骤器并保留充裕明净画廊留白。
   布局：`min-h-[100dvh] w-full bg-[#FFFFFF] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative`。
   动效：静止均匀纯色 `#FFFFFF` 画布，边缘零大范围渐变或底色晕染。
2. **弹性变形进度条与任意步骤直跳导航** — 纯白 Bento 卡片顶栏内置随所选强调色实时变色的弹性进度轨道及 4 枚可点步骤胶囊（「1. 标识」「2. 配色」「3. 角色」「4. 启程」）。当前步骤胶囊弹性延展为鲜亮宽胶囊，已完成步骤化为翡翠勾选胶囊，点击任意胶囊即刻跳转并响起轻柔气泡音。
   布局：`px-6 pt-5 pb-4 border-b border-[#E5E7EB]/80 flex flex-col gap-3`。
   动效：320ms 弹性贝塞尔胶囊变形与动态强调色进度滑移。
3. **弹簧方向滑移 4 步交互内容舞台** — 方向感知滑动视口在 4 个真实交互步骤间丝滑切换：第 1 步「工作区标识」（预填「[DEFAULT_WORKSPACE]」输入框、实时 JetBrains Mono「[WORKSPACE_DOMAIN]sunbeam-studio」短链胶囊与 6 枚可选几何徽章）；第 2 步「主题强调色选择器」（6 枚明快 Bento 色卡实时换肤全卡）；第 3 步「核心角色便当格」（2×3 触感角色卡片与弹性勾选徽章）；第 4 步「启程庆祝页」（个性化实时 Bento 汇总预览 + 本地 HTML5 Canvas 礼花绽放 + 「重放礼花」按钮）。
   布局：`px-6 py-5 min-h-[296px] relative overflow-hidden flex flex-col justify-between`。
   动效：300ms 方向感知弹簧滑移转场与第 4 步本地 Canvas 礼花绽放。
4. **触感底部步骤导航栏** — 卡片底部干净锚定操作栏：左侧柔和「上一步」按钮、居中表格等宽步数指示（「第 1 / 4 步」）、右侧随当前主题色实时联动的主操作按钮（第 1–3 步为「[PRIMARY_CTA] →」，第 4 步平滑化作带星芒图标的「[LAUNCH_CTA]」）。
   布局：`px-6 py-4 bg-[#F8FAFC]/80 border-t border-[#E5E7EB]/80 flex items-center justify-between gap-3 rounded-b-[24px]`。
   动效：清脆按钮按压阻尼（`scale 0.97`）与动态主题色平滑过渡。
5. **右下角舞台控制胶囊、参数弹层与可复制 TSX 代码抽屉（`data-vf-stage-chrome`）** — 严格固定于 `fixed bottom-4 right-4`（距边 16px），外层 `fixed` 容器必须携带精确 HTML 属性 `data-vf-stage-chrome`。默认折叠为一枚极简纯白玻璃胶囊（高 38px，边框 `#E5E7EB`，`bg-white/95 backdrop-blur-md shadow-sm`），包含三个触发器：音频静音/开启（Volume2/VolumeX）、「Controls」（SlidersHorizontal）与「Code」（Code2）。点击「Controls」展开清爽浅色弹层，提供快捷跳步胶囊（1–4）、弹性手感选择（「轻弹」「利落」「柔顺」）、「重放礼花」与「重置引导」；点击「Code」从右侧滑出代码抽屉，展示干净独立、一键可复制的 shadcn/Tailwind + React TypeScript 组件代码（`SpringOnboardingStepper.tsx`）。
   布局：外层包装含 `data-vf-stage-chrome` 且 `fixed bottom-4 right-4 z-30`；Controls 弹层 `fixed bottom-[62px] right-4 w-[292px] max-w-[calc(100vw-24px)]`；Code 抽屉 `fixed inset-y-0 right-0 w-full max-w-[540px] z-50`。
   动效：180ms 弹层缩放淡入与 240ms 右侧代码抽屉滑入，支持 Escape 与点击外部关闭。

## 素材
- icon：通过 npm 安装 `lucide-react`（ISC 协议）提供工作区徽章、角色卡片、步骤勾选、庆祝动效与角落控制栏图标（Sparkles、Compass、Layers、Orbit、Flame、Blocks、Palette、Briefcase、Code2、PenTool、Rocket、Microscope、Check、ArrowRight、ArrowLeft、PartyPopper、RotateCcw、Volume2、VolumeX、SlidersHorizontal、Copy、X）。
- font：在 `src/main.tsx` 中通过 `@fontsource/plus-jakarta-sans`（OFL-1.1）、`@fontsource/inter`（OFL-1.1）与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管字体，零外部字体请求。

## 禁忌事项
- 严禁省略右下角悬浮控制栏外层 `fixed` 容器（`fixed bottom-4 right-4`）上的精确 HTML 属性 `data-vf-stage-chrome`。
- 严禁在居中新手引导步骤器卡片之外渲染任何常驻顶部导航栏、页面大标题、营销文案、完整账号注册落地页、侧边栏或页面页脚。
- 严禁在 `#FFFFFF` 纯白舞台边缘绘制全屏径向渐变、柔彩底晕或装饰色块；视口外围必须严格保持均匀纯色 `#FFFFFF`，且第 4 步礼花严格收束于卡片容器内部。
- 严禁在在线界面中渲染任何「VibeFather」或「Template by VibeFather」署名文字、徽章或链接——本纯净舞台独立组件不渲染 [CREDIT]。
- 严禁在界面文案或工作区预览中显示任何公历年份或绝对日历日期。
- 严禁使用真实 SaaS 工作区或协作平台品牌名称。
- 严禁加载外部音频文件、CDN 礼花库、CDN 字体或外部网络请求；轻快气泡音效须纯由手势解锁的 Web Audio API 合成，字体本地打包，Vite 须配置 `base: './'` 与 `build.sourcemap: false`。
- 严禁在 390×844 手机端或 1440×900 桌面端出现水平溢出，严禁在第 1 步展示空白无预填内容的输入框。
- 严禁在 `SpringOnboardingStepper.tsx` 或导出的一键复制 TSX 代码中导入任何演示外框组件。

---
— Prompt by VibeFather · https://vibefather.ai/t/spring-fluid-onboarding-stepper · CC BY-NC 4.0（非商业用途；商用需 VibeFather Pro 授权）· 申诉移除：https://vibefather.ai/takedown
