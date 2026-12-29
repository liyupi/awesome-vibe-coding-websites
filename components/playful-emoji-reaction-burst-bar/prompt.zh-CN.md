> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 俏皮表情互动爆发条组件

请严格按照下方规范构建此独立 UI 组件页面。将其中的 [VARIABLES] 替换为你自己的内容；其余架构、视觉与动效细节保持完全一致。

## 简介
面向 [BRAND] 的纯净摄影棚舞台（Pure Studio Stage）独立 UI 组件，居中呈现于通体一致的明净纯白画布（#FFFFFF）之上，不带任何常驻导航栏、顶栏、营销宣传文案、侧边栏或页脚。组件打造了一枚轻盈悬浮的触觉表情互动胶囊条，内含 6 枚完全原创手绘多色 SVG 表情徽章与实时等宽数字计数胶囊（预填鲜活初始计数 [COUNT_LOVE]、[COUNT_FIRE]、[COUNT_CLAP]、[COUNT_SPARK]、11 与 7，其中两枚首屏即处于轻柔激活态），支持指针靠近时的丝滑弹簧波浪放大、连击叠加倍率徽标（x2、x3、x5+）配合 60fps 无裁切物理粒子爆发特效、可扩展的「+ 更多」快捷表情浮层（[POPOVER_TITLE]，内置 8 枚额外原创 SVG 表情并可一键实时加入主胶囊条），以及基于用户手势触发的清脆欢快 Web Audio 五声音阶波普音效。静音切换、Controls 控制浮层与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳在右下角带有 data-vf-stage-chrome 属性的悬浮胶囊条中。

- 目标受众：需要愉悦感十足、开箱即用互动表情反馈条组件的前端开发者、设计工程师、产品设计师与独立创作者。
- 核心目标：在纯净明快的纯白摄影棚舞台上以真实可复用的 UI 比例聚焦展示一款博物馆级俏皮表情互动胶囊条，首屏即生动鲜活，让人忍不住滑动体验弹簧放大徽章、快速连点触发连击粒子爆发，并展开「+ 更多」浮层即时追加新表情。
- 视觉调性：俏皮灵动、干净利落、极简纯白摄影棚质感，兼具弹性弹簧趣味与锐利精致的矢量细节。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。零后端、零服务端代码、零外部 API 请求。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './'、plugins: [react(), tailwindcss()] 以及 build: { sourcemap: false, minify: 'esbuild' }。
  - 在 src/main.tsx 中本地自托管引入 @fontsource/plus-jakarta-sans (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)，严禁任何外部 CDN 链接。
  - 按清晰模块化结构组织源码：src/content.ts、src/types/reaction.ts、src/lib/popAudio.ts、src/lib/particleEngine.ts、src/lib/codeExport.ts、src/hooks/useReducedMotion.ts、src/components/ReactionIcons.tsx、src/components/ReactionBurstBar.tsx、src/components/MoreReactionsPopover.tsx、src/components/ParticleCanvas.tsx、src/components/StageCornerChrome.tsx、src/components/ControlsPopover.tsx、src/components/CodeDrawer.tsx、src/App.tsx、src/main.tsx 与 src/index.css。
  - 将右下角外层悬浮舞台控件容器（包含声音静音切换、Controls 触发器与浮层、Code 抽屉触发器与滑出抽屉）严格固定在 fixed bottom-4 right-4（距边缘 16px），并务必在该外层固定包装元素上添加精确的 HTML 属性 data-vf-stage-chrome，确保卡片缩略图与悬停预览视频自动隐藏角落控件，同时实时演示页保持 100% 可交互。
  - 在 src/components/ReactionIcons.tsx 中手工绘制全部 14 枚 100% 原创多层彩色内联 SVG 表情徽章（6 枚主栏徽章：心动红心、炽热火焰、赞赏拍手、脑洞星爆、上线火箭、荣耀奖杯；外加 8 枚「+ 更多」浮层徽章：灵感灯泡、律动音符、璀璨宝石、彩虹云朵、荣耀皇冠、新生嫩芽、精准靶心、疾驰闪电）——严禁使用系统原生 Unicode Emoji 字符。
  - 在桌面端互动胶囊条上实现丝滑的指针靠近弹簧放大：实时计算指针 X 坐标与各表情按钮中心的距离，按高斯衰减曲线（sigma 约 72px）结合 requestAnimationFrame 弹簧插值将图标平滑放大至 1.38x 并轻盈上浮（-7px），指针移开后柔和回弹归位；在粗指针触屏设备或 prefers-reduced-motion 模式下平滑降级。
  - 在 src/lib/particleEngine.ts 与 src/components/ParticleCanvas.tsx 中实现多击连击引擎与无裁切 60fps Canvas 物理粒子爆发系统：1,400ms 内连续点击同一表情会递增弹出动态连击倍率胶囊（x2、x3、x4... x10+）悬浮在该表情正上方，并在满屏 pointer-events-none HiDPI 画布叠层上从精准按钮中心喷射 14-24 枚物理精灵（矢量四角星、迷你爱心、圆角彩纸、扩散光环与飘浮 '+1' 标签），具备径向初速、重力弧线、空气阻力与旋转衰减，绝不发生边界裁切。
  - 在 src/lib/popAudio.ts 中实现欢快的纯 Web Audio API 声学合成（零外部音频文件，严格仅在用户指针/键盘手势内初始化）：按当前连击数沿五声音阶（C5 至 E6）逐级升高马林巴/气泡波普音高，在 x5 与 x10 连击里程碑触发清脆泛音星光和弦，展开或选择「+ 更多」浮层时伴随轻盈空气感轻响，所有音效均服从 data-vf-stage-chrome 内的静音开关。
  - 保持 src/components/ReactionBurstBar.tsx、ReactionIcons.tsx、MoreReactionsPopover.tsx、ParticleCanvas.tsx、particleEngine.ts 与 popAudio.ts 与 StageCornerChrome 完全解耦，使 Code 抽屉可输出干净、独立、零 CDN 的 shadcn/Tailwind + React TypeScript 代码片段（ReactionBurstBar.tsx）并支持一键复制。

## 变量
- [BRAND] — 用于页面标题与导出 TSX 注释的虚构工作区或应用名（默认值：「轻羽工坊」）。简短虚构创意产品名（不会渲染为顶部导航栏）。
- [COUNT_LOVE] — 心动红心表情的初始计数（默认值：「42」）。逼真预填计数，使首枚表情胶囊首屏即鲜活呈现。
- [COUNT_FIRE] — 炽热火焰表情的初始计数（默认值：「28」）。第二枚表情胶囊的逼真初始计数。
- [COUNT_CLAP] — 赞赏拍手表情的初始计数（默认值：「19」）。第三枚表情胶囊的逼真初始计数。
- [COUNT_SPARK] — 脑洞星爆表情的初始计数（默认值：「14」）。第四枚表情胶囊的逼真初始计数。
- [POPOVER_TITLE] — 可展开「+ 更多」表情浮层顶部的紧凑标题（默认值：「快捷表情」）。位于快速选择网格顶部的简短 2-4 字标题。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/playful-emoji-reaction-burst-bar 的小号「Template by VibeFather」署名链接（默认：yes；删除此行可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你替换了变量值，请同步改写所有标题与标签文案，保持同等篇幅、语气与结构；布局、配色、字体与动效严格遵循设计规范。
将全部文案、表情列表与预设配置集中在单一内容文件（例如 `src/content.ts`）中按区块组织，方便后续无需改动组件即可替换内容。

## 设计规范
### 配色方案
- 纯净摄影棚白 `#FFFFFF` — 满屏 100dvh 均一纯色摄影棚画布底色，零背景渐变或图案干扰
- 瓷白胶囊表面 `#FFFFFF` — 悬浮表情互动胶囊条与可展开快捷选择浮层主体底面
- 轻云悬停浅灰 `#F4F6FA` — 未激活表情胶囊与浮层格子在悬停时的柔和微灰底洗色
- 清晰细线描边 `#E4E7EE` — 悬浮胶囊条、快捷表情浮层与右下角舞台控件条的 1px 精致外框线
- 深曜石主墨黑 `#111827` — 高对比度表情计数数字、顶部悬浮名称提示胶囊与主按钮文案色
- 清冷岩灰次级字 `#64748B` — 未激活胶囊数字、细线分隔符与浮层微型标题文字色
- 欢愉珊瑚玫红 `#FF4D6D` — 心动红心徽章主填充色、激活态粉红高亮环（#FFF1F4 浅底）与连击粒子主色
- 旭日活力橘橙 `#FF7A2F` — 炽热火焰与赞赏拍手暖色高光、中段连击倍率渐变与彩纸火花色
- 电光鸢尾紫 `#7C3AED` — 脑洞星爆徽章强调色、激活态浅紫高亮环（#F5F3FF 浅底）与高连击里程碑流光
- 钴蓝晴空强调 `#2563EB` — 上线火箭强调色、键盘 focus-visible 聚焦环与浮层已选微标提示色

### 字体排版
- 表情名称标签、浮层标题与连击爆发徽章：Plus Jakarta Sans (OFL)，字重 500/600/700
- 控制浮层选项与辅助状态文案：Inter (OFL)，字重 400/500/600
- 等宽表格数字计数、连击倍率与 TSX 代码片段：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距与比例：全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #FFFFFF 上将单一悬浮表情互动胶囊条严格置于视觉正中，四边保留充裕的纯白画廊留白。在 1440x900 桌面端，胶囊条保持真实可复用的 UI 尺寸：宽约 580px-640px、高 62px（8px 内边距包裹 46px 高的表情计数胶囊，横向间距 6px，右侧配 1px 细竖线与 42px 圆形「+ 更多」按钮），上方留足充裕空间以自然展现悬浮名称标签、连击倍率徽章、无裁切物理粒子与 276px 宽的「+ 更多」浮层。在 390x844 移动端，胶囊条优雅折行为紧凑均衡的双排 rounded-[26px] 容器，宽度不超 calc(100vw - 24px)，触控目标 >=44px 且 0px 横向溢出。右下角舞台控件容器严格距边 16px（bottom-4 right-4）。
- 圆角规范：悬浮表情互动胶囊条采用 9999px 全圆角胶囊（移动端窄屏折行时为 26px 圆角容器），单个表情计数胶囊与圆形「+ 更多」按钮采用 9999px 全圆角，连击倍率胶囊与悬停提示气泡采用 9999px 全圆角，快捷表情浮层采用 20px 圆角（内部图标格 12px 圆角），右下角舞台控件条采用 9999px 全圆角，Controls 浮层 16px 圆角，Code 抽屉左侧 14px 圆角。
- 动效：指针靠近弹簧放大：指针滑过桌面端互动条时，以 60fps 高斯衰减曲线平滑托举（-7px）并将悬停徽章放大至 1.38x、带动相邻徽章轻微联动抬升，指针离开后顺滑归位 1.0x。
- 动效：弹性点击挤压回弹 + 数字滚动跳增：点击表情时 SVG 徽章先轻压蓄力（scale 0.86）再弹性跃出（1.24 -> 1.0），同时等宽数字计数器顺滑向上滚动至新数值。
- 动效：递进式多击连击倍率徽章：1.4 秒内连续点击会在被点表情正上方弹出跃动连击胶囊（x2、x3、x5、x10+），每次点击递增色彩热力与俏皮微倾抖动，停止连击后轻柔淡出。
- 动效：无裁切 60fps Canvas 物理粒子爆发：每次点击喷射 14-24 枚精绘几何精灵（四角星、迷你红心、圆角彩纸、扩散涟漪环与飘浮 '+1' 字样），以轻盈上扬初速、重力抛物线、角速度旋转与平滑透明衰减呈现。
- 动效：弹簧弹出「+ 更多」快捷表情浮层：点击「+」按钮在 200ms cubic-bezier(0.22, 1, 0.36, 1) 下于胶囊条右上角轻盈弹出 4x2 额外 SVG 表情网格；点选任意图标即刻顺滑加入主栏并触发爆发特效。
- 动效：手势门控 Web Audio 五声音阶波普音效：音高随连击数逐级跃升的清脆气泡/马林巴点击声，并在 x5/x10 节点伴随星光泛音和弦与浮层轻响，严格遵循静音开关与 prefers-reduced-motion。
- 视觉资产：100% 原创手绘多色内联 SVG 表情徽章（14 枚风格统一、高光分明、线条利落的原创矢量图标）配合实时 HTML5 Canvas 几何粒子精灵与 Lucide 界面图标（零系统原生 Unicode Emoji、零照片、零外部网络资源）。

## 页面与区块
### [BRAND] — 俏皮表情互动爆发条组件（`index.html`）
1. **纯白摄影棚舞台** — 满屏通体一致的明净纯白画布（#FFFFFF），零顶部导航栏、零页面标题或营销文案、零侧边栏、零页脚。内部叠加一层无裁切全视口 pointer-events-none HiDPI Canvas 粒子画布，并将单一悬浮表情互动胶囊条严格居中于视觉核心。
   布局：min-h-[100dvh] w-full bg-[#FFFFFF] flex items-center justify-center p-4 sm:p-8 overflow-x-hidden relative。
   动效：静态均一纯白画布（#FFFFFF），点击表情时在无裁切全屏画布上迸发 60fps 物理粒子。
2. **悬浮表情互动胶囊条** — 精致悬浮瓷白胶囊条（桌面端 rounded-full，移动端平滑折行 rounded-[26px]，1px #E4E7EE 细描边，层次清透的画廊悬浮阴影），内置 6 枚手绘原创 SVG 表情按钮与实时等宽数字计数胶囊：心动红心（[COUNT_LOVE]，默认激活配浅玫红 #FFF1F4 底与 #FDA4AF 细环）、炽热火焰（[COUNT_FIRE]）、赞赏拍手（[COUNT_CLAP]）、脑洞星爆（[COUNT_SPARK]，默认激活配浅鸢尾 #F5F3FF 底与 #C4B5FD 细环）、上线火箭（11）与荣耀奖杯（7）。悬停任意表情时，正上方浮现精致深墨微提示气泡（「心动」「超燃」「点赞」「绝妙」「起飞」「封神」）。点击表情即递增计数、点亮专属浅色高亮环并迸发粒子，连续快点会在该表情上方跃出递进连击倍率徽章（'x2'、'x3'、'x5!'...）。最右侧以 1px #E4E7EE 竖线分隔并放置圆形「+」展开按钮。
   布局：Relative inline-flex flex-wrap sm:flex-nowrap items-center justify-center gap-1.5 rounded-[26px] sm:rounded-full border border-[#E4E7EE] bg-white px-2.5 py-2 shadow-[0_14px_38px_-12px_rgba(15,23,42,0.12),0_2px_6px_rgba(15,23,42,0.04)] max-w-[calc(100vw-24px)]。
   动效：桌面端指针靠近高斯弹簧放大、点击弹性挤压回弹、计数数字滚动上移及活跃表情上方的连击倍率弹窗。
3. **可扩展「+ 更多」快捷表情浮层** — 精准锚定在悬浮胶囊条右上角上方，由圆形「+」按钮切换开关（首屏默认关闭，保持静止胶囊条极致凝练）。顶部展示精炼微标题（[POPOVER_TITLE]）与数量提示（「+8 款」），下方呈现 4x2 网格共 8 枚额外原创手绘 SVG 表情：灵感灯泡、律动音符、璀璨宝石、彩虹云朵、荣耀皇冠、新生嫩芽、精准靶心、疾驰闪电。悬停或聚焦格子显示简短 1-2 字标签；点击任意表情即实时追加进主胶囊条（初始计数 1 并激活浅色高亮环）、收起浮层、播放清脆音效并触发粒子爆发；已加入的表情显示细微勾选绿点，再次点击直接累加主栏计数。
   布局：Absolute bottom-[calc(100%+12px)] right-0 z-30 w-[280px] max-w-[calc(100vw-32px)] rounded-[20px] border border-[#E4E7EE] bg-white p-3 shadow-[0_22px_52px_-14px_rgba(15,23,42,0.18),0_4px_12px_rgba(15,23,42,0.05)]。
   动效：在 200ms cubic-bezier(0.22, 1, 0.36, 1) 下自右下角原点轻盈弹出，支持按 Escape 键或点击外部区域关闭。
4. **右下角舞台悬浮胶囊条（data-vf-stage-chrome）** — 严格固定于视口右下角，外层固定包装容器必须携带精确的 HTML 属性 data-vf-stage-chrome。仅渲染一条极简纯白悬浮胶囊条（高 38px，1px #E4E7EE 边框，bg-white/95 backdrop-blur-md 与轻盈软阴影），内含三个以 1px 细线分隔的触发器：（1）声音静音/开启图标按钮（Volume2/VolumeX，同步控制 Web Audio 波普音效）；（2）「Controls」控制浮层按钮（SlidersHorizontal 图标）；（3）「Code」代码抽屉按钮（Code2 图标）。首屏默认折叠，保障纯白舞台无瑕整洁，并在卡片缩略图与悬停预览视频中通过 data-vf-stage-chrome 自动隐藏。
   布局：外层包装容器携带 data-vf-stage-chrome 并固定定位在 fixed bottom-4 right-4 z-30。
   动效：140ms 柔和悬停洗色与清晰按压缩放反馈。
5. **悬浮控制面板与可复制 TSX 代码抽屉** — 两个面板均归属 data-vf-stage-chrome 包装容器内且初始折叠隐藏。点击「Controls」在角落胶囊条正上方弹出纯白浮层，提供：（1）舞台画布色板切换（「纯净白 #FFFFFF」「雪雾灰 #F8FAFC」「暖纸白 #FAF8F5」）；（2）指针靠近放大开关（「开启 / 关闭」）；（3）粒子爆发强度分段选择（「克制」「俏皮」「派对」）；（4）快捷动作（「演示爆发」同时触发多徽章欢庆粒子，「重置计数」恢复初始 6 枚徽章与默认计数）。点击「Code」从右侧滑出精致深色代码抽屉，展示干净独立、零 CDN 的 shadcn/Tailwind + React TypeScript 组件代码（ReactionBurstBar.tsx，动态同步当前参数），配有一键「复制 TSX」按钮与即时「已复制 TSX」反馈。
   布局：Controls 浮层采用 fixed bottom-[64px] right-4 z-40 w-[296px] max-w-[calc(100vw-24px)] rounded-[16px] border border-[#E4E7EE] bg-white p-4 shadow-[0_20px_50px_-14px_rgba(15,23,42,0.16)]。Code 抽屉采用 fixed right-0 top-0 bottom-0 z-50 w-full max-w-[540px] flex flex-col border-l border-[#1E293B] bg-[#0F172A] text-[#F8FAFC]；两者均支持按 Escape 键或点击遮罩层关闭。
   动效：Controls 浮层 180ms 淡入微缩放；Code 抽屉 240ms 从右侧平滑滑出。

## 素材
- icon：在 src/components/ReactionIcons.tsx 中原创手绘 14 枚多色内联 SVG 表情徽章，外加通过 npm 本地安装的 lucide-react（ISC 协议）提供界面控件图标（Plus、Check、Volume2、VolumeX、SlidersHorizontal、Code2、Copy、RotateCcw、Sparkles、X）。
- font：在 src/main.tsx 中通过 @fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1) 与 @fontsource/jetbrains-mono (OFL-1.1) 本地自托管加载，零外部 CDN 链接。

## 禁忌事项
- 严禁在右下角外层固定悬浮控件容器（固定于 bottom-4 right-4、距边 16px）上遗漏精确的 HTML 属性 data-vf-stage-chrome。
- 严禁在摄影棚舞台上渲染任何常驻顶部导航栏、页面大标题、营销段落、伪造社交动态卡片外壳、侧边栏、常驻展开控制条或页脚。
- 严禁在默认 #FFFFFF 摄影棚画布底面铺设背景渐变、径向光斑或网格纹样，外层舞台背景必须保持严格均一的纯白 #FFFFFF。
- 严禁在实时演示界面中渲染任何「VibeFather」或「Template by VibeFather」署名文本、徽章或外链——此纯净舞台独立组件直接省略 [CREDIT] 渲染。
- 严禁使用操作系统原生 Unicode Emoji 字符绘制表情徽章，或从外部 CDN 拉取任何 Emoji 图片/SVG；全部 14 枚表情徽章必须用色彩鲜明、100% 原创的内联 SVG 组件精绘。
- 严禁在互动胶囊条容器上使用 overflow-hidden 裁切物理爆发粒子、悬停放大的徽章、连击计数器或「+ 更多」浮层。
- 严禁在可见界面文案中显示任何公历年份或日期。
- 严禁在 HTML、CSS、JS 或 Code 抽屉导出的 TSX 代码字符串中包含任何外部 CDN 网址、Google Fonts 链接、第三方脚本链接或外部音频文件。
- 严禁在用户首次直接点击或键盘手势之前初始化或播放 Web Audio 音效。
- 严禁在 390x844 移动端或 1440x900 桌面端出现横向溢出，严禁通过滚动监听或 IntersectionObserver opacity-0 隐藏组件。

---
— 提示词由 VibeFather 原创 · https://vibefather.ai/t/playful-emoji-reaction-burst-bar · CC BY-NC 4.0（非商业用途；商业使用需 VibeFather Pro 授权） · 侵权下架申诉：https://vibefather.ai/takedown
