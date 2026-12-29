> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 编辑级画廊前后对比滑块组件

请严格按照下方规范构建此独立 UI 组件页面。将其中的 [VARIABLES] 替换为你自己的内容；其余架构、视觉与动效细节保持完全一致。

## 简介
面向 [BRAND] 的纯净摄影棚舞台（Pure Studio Stage）独立 UI 组件，居中呈现于通体一致的暖调画廊雪花石膏纯色画布（#F4F2EC）之上，不带任何常驻顶栏、导航栏、营销宣传文案、侧边栏或页脚。组件呈现一座博物馆装裱级的 16:10 交互式前后分屏对比画框，内嵌 3 组像素精准对齐的原创手绘矢量 SVG/HTML5 Canvas 作品对照图，并可通过克制的档案画板切换栏自由切换：（1）「[PAIR_ONE_TITLE]」（首屏默认展示——深蓝灰制图纸上的正交建筑线框网格对比暖阳沐浴的石灰华庭院展亭与镜面水池）；（2）「[PAIR_TWO_TITLE]」（低反差灰度 Log 曲线海崖灯塔海景对比浓郁黄金时刻琥珀赭与普鲁士深蓝胶片调色加细腻过程式胶片颗粒）；（3）「[PAIR_THREE_TITLE]」（晴朗正午高山雪松玻璃山脊宅邸对比静谧蓝调暮色立面与温暖室内钨丝灯光）。配备 60fps 弹簧阻尼可拖拽细分割线与光学磨砂玻璃圆形握钮（初始位置 [INITIAL_SPLIT]%）、实时互补百分比读数胶囊、指针拖拽 + 点击直达跳转 + 键盘左右方向键微调刷动、手势门控的细腻游标刻度 Web Audio 轻响，以及收纳在右下角带有 data-vf-stage-chrome 属性胶囊中的 Controls 控制浮层、静音开关与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉。

- 目标受众：展示视觉蜕变、影视调色前后对比、建筑渲染管线或产品重塑效果的设计工程师、创意总监、建筑师、摄影师与产品团队。
- 核心目标：在均一暖调雪花石膏摄影棚舞台上以真实可复用的画廊 UI 比例聚焦呈现一座博物馆级编辑风前后对比画框，提供画廊水准过程式对照作品、丝滑弹簧阻尼拖拽手感、精准键盘控制与干净可复制的 TSX 代码。
- 视觉调性：暖调画廊奢华编辑美学——静谧、建筑感、触感细腻且比例克制均衡。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。零后端、零服务端代码、零外部 API 请求。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './'、plugins: [react(), tailwindcss()] 以及 build: { sourcemap: false, minify: 'esbuild' }。
  - 在 src/main.tsx 中本地自托管引入 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)，严禁任何外部 CDN 链接。
  - 按清晰模块化结构组织源码：src/content.ts、src/types/compare.ts、src/lib/compareAudio.ts、src/lib/codeExport.ts、src/hooks/useReducedMotion.ts、src/components/CompareArtworks.tsx、src/components/EditorialCompareSlider.tsx、src/components/StageCornerChrome.tsx、src/components/ControlsPopover.tsx、src/components/CodeDrawer.tsx、src/App.tsx、src/main.tsx 与 src/index.css。
  - 将右下角外层悬浮舞台控件容器（包含声音静音切换、Controls 按钮与浮层、Code 代码抽屉触发器与滑出抽屉）严格固定于 fixed bottom-4 right-4（距边 16px），并务必在该外层固定包装元素上添加精确的 HTML 属性 data-vf-stage-chrome，确保卡片缩略图与悬停预览视频自动隐藏角落控件，同时实时演示页保持 100% 可交互。
  - 在 src/components/CompareArtworks.tsx 中精绘全部 3 组博物馆级像素严格对齐的矢量 SVG / HiDPI Canvas 对照作品，确保每组 Before 与 After 图层共享完全一致的建筑轮廓、地平线与空间坐标，使滑动分割线呈现极具冲击力的无缝光学蜕变：第 1 组（'[PAIR_ONE_TITLE]'）：深蓝灰制图底色上的正交 CAD 蓝图线框网格、构造圆弧与立面几何，对比沐浴午后暖金阳光的石灰华柱廊庭院展亭、斜落投影、纤细柏树剪影与微光倒影水池；第 2 组（'[PAIR_TWO_TITLE]'）：低反差去饱和平坦 Log 曲线海岸石灯塔、岩崖与平静海湾，对比温润黄金时刻琥珀赭与深普鲁士蓝电影胶片调色配细腻过程式颗粒；第 3 组（'[PAIR_THREE_TITLE]'）：清澈蔚蓝天空下明朗正午的高山雪松玻璃山脊居所，对比静谧蓝调靛蓝暮色立面、漫溢露台的暖钨丝室内灯光与微弱星芒。
  - 在 src/components/EditorialCompareSlider.tsx 中采用 requestAnimationFrame 临界阻尼弹簧插值实现 60fps 丝滑分屏物理（初始位于 [INITIAL_SPLIT]% = 48%）：支持光学磨砂圆形握钮及 16:10 画框任意区域的指针捕获拖拽、点击直达弹簧平滑跳转、无垂直滚动干扰的触屏刷动（分屏视口使用 touch-none）以及符合无障碍规范的 role='slider' 键盘精调（ArrowLeft/ArrowRight 步进 1%、Shift+Arrow 步进 5%、Home 5%、End 95%、Space 自动柔和往复演示）；采用 CSS clip-path: inset(0 calc(100% - X%) 0 0) 裁切 Before 图层以获得极致 GPU 顺滑性能。
  - 在 16:10 视口左上角与右上角渲染半透明磨砂编辑风读数胶囊，实时显示严格相加等于 100% 的互补分屏百分比（例如「线框 · 48%」与「渲染 · 52%」），当分割线滑入距离左右边缘 16% 以内时柔和淡出避让，绝不与细线重叠碰撞。
  - 在 src/lib/compareAudio.ts 中以纯 Web Audio API 合成细腻的过程式游标刻度音效（零外部音频文件，严格仅在用户直接指针/键盘手势内初始化）：每次刷动跨越 5% 刻度区间时触发轻若游丝的机械游标微滴答（经过精确 50% 中心点时带更温润的中心定位音），切换作品画板时伴随柔和档案翻页轻响，全面服从 data-vf-stage-chrome 内的静音开关。
  - 保持 src/components/EditorialCompareSlider.tsx、CompareArtworks.tsx 与 compareAudio.ts 与 StageCornerChrome 完全解耦，使 Code 抽屉可输出干净、独立、零 CDN 的 shadcn/Tailwind + React TypeScript 组件代码（EditorialCompareSlider.tsx）并支持一键复制 TSX。

## 变量
- [BRAND] — 页面标题与导出 TSX 注释中的虚构编辑工作室名（默认值：「曦光建筑档案」）。简短虚构建筑或摄影工作室名（不渲染为顶部导航栏）。
- [PAIR_ONE_TITLE] — 第一组原创作品对比画板标题（默认值：「线框网格 vs 渲染展亭」）。档案说明栏中展示的简练前后对比标题。
- [PAIR_TWO_TITLE] — 第二组原创作品对比画板标题（默认值：「灰度 Log vs 暖调胶片」）。影视调色对比画板的简练标题。
- [PAIR_THREE_TITLE] — 第三组原创作品对比画板标题（默认值：「正午日光 vs 暮色立面」）。建筑光影变化画板的简练标题。
- [INITIAL_SPLIT] — 初始加载时的分割线百分比位置（15 至 85）（默认值：「48」）。略带不对称张力的优雅画廊默认分屏比例。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/editorial-before-after-compare-slider 的小号「Template by VibeFather」署名链接（默认：yes；删除此行可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你替换了变量值，请同步改写所有标题、段落与标签文案，保持同等篇幅、语气与结构；布局、配色、字体与动效严格遵循设计规范。
将全部文案、作品画板与链接集中在单一内容文件（例如 `src/content.ts`）中按区块组织，方便后续无需改动组件即可替换内容。

## 设计规范
### 配色方案
- 暖调画廊雪花石膏 `#F4F2EC` — 满屏 100dvh 均一纯色摄影棚画布底色，零背景渐变或纹理干扰
- 档案棉纸装裱象牙白 `#FAF9F5` — 博物馆级对比画框卡纸外框、档案切换栏与右下角舞台胶囊底面
- 石灰华细线描边 `#E1DCD0` — 1px 精致画廊外框线、画板标签分隔线与舞台胶囊描边
- 浓缩墨棕主字 `#1C1917` — 编辑衬线画板主标题、当前激活切换标签文字与主读数数字色
- 暖灰石灰岩次级字 `#78716C` — 辅助画板编号、键盘微调提示与未选中切换标签文字色
- 蓝图制图深石板 `#16202E` — 线框网格对比画板 Before 图层的正交 CAD 制图底色
- 暖阳石灰华赭金 `#C89B63` — 暖调地中海石材、黄金时刻胶片高光与奢华黄铜编辑强调色
- 柏影陶土暖棕 `#B86B4B` — 温润陶土建筑质感与电影暗部至高光的暖色过渡桥梁
- 暮色靛蓝天际 `#1E2B48` — 蓝调暮色立面夜空与胶片调色深海暗影色
- 镜面光学磨砂白 `#FFFFFF` — 1.5px 纯白细分割线、光学磨砂圆形握钮亮边与半透明角落读数胶囊

### 字体排版
- 档案画板主标题与编辑说明标题：Cormorant Garamond (OFL)，字重 500/600/700
- 作品画板切换标签、读数标签与 Controls 浮层选项：Inter (OFL)，字重 400/500/600
- 实时分屏百分比、画板序号编码、键盘提示与 TSX 代码：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距与比例：全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #F4F2EC 上将单一博物馆装裱级 16:10 编辑风前后对比组件严格置于视觉正中，四边保留充裕的暖调雪花石膏画廊留白。在 1440x900 桌面端，居中档案画框保持真实可复用的画廊 UI 比例：宽 740px（max-w-[740px]）、14px 画廊卡纸内边距包裹锐利 712x445px 的 16:10 分屏视口，下方配 54px 精炼档案画板切换条（组件总高约 536px），完整舒展呈现于视口内且留白从容。在 390x844 移动端，画框在 calc(100vw - 24px) 内自适应缩放，严格保持 16:10 视口比例、>=44px 易触控磨砂握钮、整齐折行的三画板切换胶囊以及严格 0px 横向溢出。右下角舞台控件严格距边 16px（bottom-4 right-4）。
- 圆角规范：博物馆档案装裱外框 22px 圆角，内嵌 16:10 作品视口 14px 圆角，光学磨砂圆形握钮、实时百分比读数胶囊与作品画板切换胶囊 9999px 全圆角，右下角舞台控件胶囊 9999px 全圆角，Controls 浮层 16px 圆角，Code 抽屉左侧 14px 圆角。
- 动效：60fps 弹簧阻尼细分割线滑行：拖拽光学磨砂握钮、点击画框任意处或按左右方向键步进时，细线与前后裁切遮罩以丝滑临界阻尼惯性流畅滑动。
- 动效：光学磨砂握钮触感微张：悬停或按住圆形磨砂握钮时柔和微放大（1.0 -> 1.08x），增强玻璃亮边辉光并轻微拉开双向微箭头。
- 动效：防碰撞角落读数胶囊：左上与右上半透明百分比胶囊实时联动更新（恒定相加等于 100%），当分割线靠近任一侧边时轻柔淡出避让。
- 动效：优雅画板交叉淡变：在「线框网格 vs 渲染展亭」「灰度 Log vs 暖调胶片」与「正午日光 vs 暮色立面」间切换时，原创作品图层在 260ms 内柔和交叉淡变并保持当前分屏位置。
- 动效：手势门控 Web Audio 游标刻度轻响：跨越每 5% 刷动区间奏响细腻机械刻度微响，途经 50% 中心点呈现精准温润定位音，遵循静音与 prefers-reduced-motion。
- 视觉资产：在 src/components/CompareArtworks.tsx 中纯手工精绘的 3 组 100% 原创博物馆级像素对齐内联 SVG / HiDPI Canvas 作品对照画板（线框网格 vs 渲染展亭、灰度 Log vs 暖调胶片、正午日光 vs 暮色立面）以及 Lucide 极简界面图标（零外部图库照片、零第三方商标、零外部网络资源）。

## 页面与区块
### [BRAND] — 编辑级画廊前后对比滑块组件（`index.html`）
1. **暖调雪花石膏纯色摄影棚舞台** — 全视口均一纯色暖调画廊雪花石膏画布（#F4F2EC），零顶部导航栏、零页面标题或营销宣传文案、零侧边栏、零页脚。将单一博物馆装裱级 16:10 编辑风前后对比组件严格居中于画廊画布正中。
   布局：min-h-[100dvh] w-full bg-[#F4F2EC] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative。
   动效：静止均一纯色 #F4F2EC 画廊背景，无多余纹理或渐变干扰。
2. **16:10 博物馆分屏视口与磨砂细分割线** — 精致 16:10 装裱分屏对比视口，嵌于暖象牙白画廊卡纸外框内（#FAF9F5、1px #E1DCD0 细描边、柔和博物馆悬浮阴影）。渲染当前激活画板的像素精准对齐 Before 与 After 双图层（默认加载「[PAIR_ONE_TITLE]」，可切换至「[PAIR_TWO_TITLE]」与「[PAIR_THREE_TITLE]」），由一条始于 [INITIAL_SPLIT]%（48%）的 1.5px 纯白镜面细线分隔，中点居中嵌合 44px 光学磨砂玻璃圆形握钮与精细左右箭头。左上与右上磨砂编辑风读数胶囊实时展示互补状态名与百分比（例如「WIREFRAME · 48%」与「RENDERED · 52%」）。完整支持指针拖拽、点击任意处弹簧跳转、触屏刷动与键盘左右方向键精调（步进 1%、Shift+方向键 5%、空格键柔和自动扫动）。
   布局：外框装裱采用 w-full max-w-[740px] rounded-[22px] border border-[#E1DCD0] bg-[#FAF9F5] p-2.5 sm:p-3.5 shadow-[0_24px_60px_-20px_rgba(28,25,23,0.12),0_4px_14px_rgba(28,25,23,0.04)]。内层视口采用 relative aspect-[16/10] w-full rounded-[14px] overflow-hidden select-none touch-none bg-[#16202E]。
   动效：60fps 临界阻尼弹簧插值拖拽/跳转/键盘微调、1.08x 磨砂握钮悬停抓取触感与防碰撞读数胶囊渐隐。
3. **档案作品画板切换栏** — 位于 16:10 视口正下方装裱卡纸内的克制画廊图注与切换条。左侧以 Cormorant Garamond 优雅衬线呈现当前画板序号与完整标题（「01 · 线框网格 vs 渲染展亭」），配三枚利落交互式切换胶囊（「展亭线框」「暖调胶片」「暮色立面」）一键切换全部 3 组原创作品；右侧展示精致等宽分屏读数（「48% / 52%」）及细微「← / →」键盘精调提示。
   布局：Mt-3 px-1 flex flex-col sm:flex-row sm:items-center justify-between gap-2.5。
   动效：220ms 激活画板胶囊平滑切换、260ms 作品画板交叉淡变与柔和档案翻页音效。
4. **右下角舞台悬浮胶囊条（data-vf-stage-chrome）** — 严格固定于视口右下角，外层固定包装容器必须携带精确的 HTML 属性 data-vf-stage-chrome。仅渲染一条极简暖调雪花石膏胶囊条（高 38px，1px #E1DCD0 描边，bg-[#FAF9F5]/95 backdrop-blur-md），内含三个以 1px 细线分隔的触发器：（1）声音静音/开启图标按钮（Volume2/VolumeX 同步控制 Web Audio 游标刻度音）；（2）「Controls」控制浮层按钮（SlidersHorizontal 图标）；（3）「Code」代码抽屉按钮（Code2 图标）。首屏默认折叠，并在卡片缩略图与悬停预览视频中通过 data-vf-stage-chrome 自动隐藏。
   布局：外层包装容器携带 data-vf-stage-chrome 并固定定位在 fixed bottom-4 right-4 z-30。
   动效：140ms 柔和悬停洗色与按压缩放反馈。
5. **悬浮控制面板与可复制 TSX 代码抽屉** — 两个面板均归属 data-vf-stage-chrome 包装容器内且初始折叠隐藏。点击「Controls」在角落胶囊条正上方弹出暖象牙白磨砂浮层，提供：（1）弹簧阻尼手感切换（「丝滑」「利落」「直驱」）；（2）百分比读数胶囊显示开关（「显示」/「隐藏」）；（3）舞台底色切换（「雪花石膏 #F4F2EC」「暖亚麻 #EAE5DA」「暗画廊 #121210」）；（4）快捷动作（「自动扫视」播放一次优雅钟摆式全幅对比演示，「归中 50%」平滑回到中线）。点击「Code」从右侧滑出精致深色代码抽屉，展示干净解耦、自包含、零 CDN 的 shadcn/Tailwind + React TypeScript 组件代码（EditorialCompareSlider.tsx，同步反映当前阻尼与胶囊设置），配有一键「复制 TSX」按钮与即时「已复制 TSX」反馈。
   布局：Controls 浮层采用 fixed bottom-[64px] right-4 z-40 w-[296px] max-w-[calc(100vw-24px)] rounded-[16px] border border-[#E1DCD0] bg-[#FAF9F5]/96 backdrop-blur-xl p-4 shadow-[0_22px_54px_-14px_rgba(28,25,23,0.16)]。Code 抽屉采用 fixed right-0 top-0 bottom-0 z-50 w-full max-w-[540px] flex flex-col border-l border-[#292524] bg-[#141210] text-[#F5F2EB]；两者均支持按 Escape 键或点击外部区域关闭。
   动效：Controls 浮层 180ms 淡入微缩放；Code 抽屉 240ms 从右侧平滑滑出。

## 素材
- icon：在 src/components/CompareArtworks.tsx 中纯手工精绘 3 组 100% 原创博物馆级矢量/Canvas 对照作品画板，外加通过 npm 本地安装的 lucide-react（ISC 协议）提供分割线微箭头与舞台控件图标（ChevronLeft、ChevronRight、Volume2、VolumeX、SlidersHorizontal、Code2、Copy、Check、Play、RotateCcw、X）。
- font：在 src/main.tsx 中通过 @fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1) 与 @fontsource/jetbrains-mono (OFL-1.1) 本地自托管加载，零外部 CDN 链接。

## 禁忌事项
- 严禁在右下角外层固定悬浮控件容器（固定于 bottom-4 right-4、距边 16px）上遗漏精确的 HTML 属性 data-vf-stage-chrome。
- 严禁在摄影棚舞台上渲染任何常驻顶部导航栏、页面大标题、营销段落、侧边栏、常驻工具栏或页脚。
- 严禁在默认 #F4F2EC 暖调雪花石膏摄影棚画布底面铺设背景渐变、聚光灯、纸纹噪点叠层或网格，外层画布必须保持严格均一的纯色 #F4F2EC。
- 严禁在实时演示界面中渲染任何「VibeFather」或「Template by VibeFather」署名文本、徽章或外链——此纯净舞台独立组件直接省略 [CREDIT] 渲染。
- 严禁使用外部照片、图库图片网址或第三方胶片/相机/建筑品牌名称——全部 3 组对照作品必须 100% 通过原创内联 SVG / HiDPI Canvas 代码在本地绘制。
- 严禁使 Before 与 After 作品图层错位：每组对照作品的两半必须共享完全一致的 viewBox 坐标、地平线与建筑轮廓，确保滑动细线呈现真正无缝的视觉转换。
- 严禁在可见界面文案或建筑画板说明中显示任何公历年份或日期。
- 严禁在 HTML、CSS、JS 或 Code 抽屉导出的 TSX 代码字符串中包含任何外部 CDN 网址、Google Fonts 链接、第三方脚本链接或外部音频文件。
- 严禁在用户首次直接点击或键盘手势之前初始化或播放 Web Audio 音效。
- 严禁在 390x844 移动端或 1440x900 桌面端出现横向溢出，严禁通过滚动或 IntersectionObserver opacity-0 门控首屏可见性。

---
— 提示词由 VibeFather 原创 · https://vibefather.ai/t/editorial-before-after-compare-slider · CC BY-NC 4.0（非商业用途；商业使用需 VibeFather Pro 授权） · 侵权下架申诉：https://vibefather.ai/takedown
