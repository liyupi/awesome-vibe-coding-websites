> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端物理滑动匹配卡片堆叠

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的独立零装饰（zero-chrome）移动端物理滑动匹配卡片堆叠组件（「[DECK_LABEL]」，首卡呈现「[LEAD_CARD_TITLE]」· [LEAD_CARD_META]），纯净居中陈列于明亮洁净的工作室画布（#F5F7FA）。实现三向指针拖拽角旋转物理（左滑跳过 Skip、右滑收藏 Save、上滑星标 Star）、连续响应的倾斜磨砂印章徽章、随前景拖拽平滑递进的景深三层卡叠、带弹性回溯按钮的触感操作坞，并在 `fixed bottom-4 right-4` 严格固定唯一紧凑的 Controls & Code 悬浮工具胶囊（标注 `data-vf-stage-chrome`）。

- 目标受众：打造物理驱动卡片堆叠与滑动匹配体验的移动端产品设计师、前端交互工程师与消费级应用开发者。
- 核心目标：以真实可复用的移动端组件比例，居中呈现单一博物馆级俏皮磨砂日光滑动卡片堆叠，加载即展示色彩明快的 5 张层叠卡片随时可拖可点，零外围页面杂质并支持一键导出 TSX/CSS 代码片段。
- 语气风格：俏皮磨砂日光感、现代主义海报级饱满色彩、轻盈弹性弹簧物理、直觉手势反馈与轻松愉悦的微交互体验。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/plus-jakarta-sans`、`@fontsource-variable/inter` 与 `@fontsource-variable/jetbrains-mono`，并在 `tailwind.config.ts` 中完成字体映射。
  - 在 `src/content.ts` 中集中维护全部可配置默认值（[BRAND]、[DECK_LABEL]、[LEAD_CARD_TITLE]、[LEAD_CARD_META]、[LEAD_BADGE]）、5 张鲜活周末去处卡片（每张具备独立配色、真实住宿参数、氛围标签与专属 SVG 场景 ID）、物理手感预设（俏皮 Playful、利落 Snappy、轻飘 Floaty）、滑动阈值设置以及干净可复制的 TSX 与 CSS 代码片段。
  - 在 `src/components/CardSceneArt.tsx` 中绘制 5 幅色彩丰富的现代主义建筑风景 SVG 场景，在 `src/components/SwipeCardDeck.tsx` 中构建三向指针拖拽角旋转与景深卡叠引擎，在 `src/components/SwipeActionDock.tsx` 中实现磨砂弹性回溯/跳过/星标/收藏操作坞，并在 `src/components/StageControls.tsx` 中封装右下角悬浮 Controls & Code 工具栏（严格标注 `data-vf-stage-chrome`）。

## 变量
- [BRAND] — 虚构周末短途探索品牌（默认：「漫栖宿集」）。低调呈现在顶部紧凑状态胶囊中的虚构精品短途住宿应用品牌。
- [DECK_LABEL] — 精选卡堆标题标签（默认：「周末秘境」）。展示在顶部磨砂状态条中的 2–4 字精选主题名。
- [LEAD_CARD_TITLE] — 首张精选去处卡片标题（默认：「欧泊悬崖玻璃屋」）。展示在滑动卡堆最前方首张卡片的主标题。
- [LEAD_CARD_META] — 首卡地点与价格摘要（默认：「雪松海岸 · 车程 2h · $240/晚」）。首张卡片的简短虚构地点、车程与每晚价格。
- [LEAD_BADGE] — 首卡匹配度徽章（默认：「96% 契合」）。固定在首张卡片右上角的俏皮磨砂高亮胶囊。
- [CREDIT] — 在页脚（Controls 抽屉底部）保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-swipe-card-match-stack（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

## 设计规范
### 色彩
- 工作室瓷白底 `#F5F7FA` — 纯净明亮的零装饰工作室舞台画布，鲜明衬托多彩俏皮的滑动卡片堆叠
- 磨砂卡片纯白 `#FFFFFF` — 利落白色卡片外描框、半透明磨砂底部信息浮层（`rgba(255,255,255,0.86)`）与悬浮印章胶囊
- 玻璃细钢边 `#E2E8F0` — 1px 磨砂卡片边框、计数胶囊描边与操作坞光晕外缘
- 深邃曜墨字 `#0F172A` — 卡片去处主标、匹配度数字、操作提示与 WCAG AAA 高对比文字
- 石墨静谧灰 `#64748B` — 车程信息、次级氛围标签、卡堆序号遥测与未激活回溯状态
- 收藏翡翠绿 `#10B981` — 右滑 SAVE 悬浮印章、操作坞收藏按钮强调色与已收藏计数圆点
- 跳过珊瑚红 `#F43F5E` — 左滑 SKIP 悬浮印章、珊瑚红跳过按钮与俏皮晚霞点缀
- 星标琥珀金 `#F59E0B` — 上滑 STAR 超级精选悬浮印章、弹性回溯按钮强调色与暖阳卡片高光
- 海岸晴空蓝 `#0EA5E9` — 首卡几何海天建筑插画主色与清凉环境反光
- 暖陶珊瑚粉 `#FB7185` — 精选 SVG 卡片插画中明媚俏皮的珊瑚蜜桃地平线渐变

### 字体排印
- 卡片标题、悬浮动态 SAVE/SKIP/STAR 印章与卡堆完成页主标：Plus Jakarta Sans Variable (OFL)，字重 600/700/800
- 地点副标题、氛围标签、操作文字与舞台控件：Inter Variable (OFL)，字重 400/500/600
- 匹配度百分比、卡堆进度计数器与 TSX/CSS 代码片段：JetBrains Mono Variable (OFL)，字重 500/600

### 布局与动效
- 间距与布局：全视口居中零装饰明亮工作室舞台（390px 移动端为 `min-h-[100dvh] w-full flex flex-col items-center justify-center px-4 py-6`，1440px 桌面端为 `p-8`），严格 0px 水平溢出。居中滑动卡堆整体限宽 `w-full max-w-[368px]`，自上而下排布紧凑磨砂计数条、344x444px（响应式 `w-full h-[436px]`）景深层叠卡片区（底部预留 32px 呈现后方景深卡片层次）以及 68px 高磨砂触感操作坞（圆形按钮均不小于 48px）。
- 圆角规范：滑动卡片 28px（`rounded-[28px]`），磨砂底部信息浮层 20px（`rounded-[20px]`），动态 SAVE/SKIP/STAR 印章徽章 14px（`rounded-[14px]`），操作坞外框全胶囊（9999px），动作按钮正圆（9999px），氛围标签全胶囊（9999px），角落 Controls/Code 胶囊全胶囊（9999px）。
- 动效规范：拖拽顶层卡片时以 60fps 实时驱动 MotionValue（`x`、`y`）；角旋转根据水平位移（`-200px..200px -> -18deg..+18deg`）并按纵向抓握点加权计算，使捏住卡片下缘拖拽时自然呈现与上缘相反的真实物理倾角
- 动效规范：动态 SAVE（右）、SKIP（左）与 STAR（上）磨砂印章随指针位移逼近触发阈值（默认水平 105px 或向上 -95px）连续平滑插值透明度（`0 -> 1`）与弹跳缩放（`0.78 -> 1.04`）
- 动效规范：后方两张景深卡片（第 +1 张：`scale 0.94 / y +14px / rotate -1.6deg`；第 +2 张：`scale 0.88 / y +28px / rotate +1.4deg`）随前景卡片拖离中心实时顺滑递进放大至 `scale 1.0 / y 0px / rotate 0deg`
- 动效规范：确认滑出（或点击操作按钮 / 按下 `ArrowLeft`、`ArrowRight`、`ArrowUp`）时，卡片沿速度向量干脆飞离舞台，同时以轻盈 Motion 弹簧（默认 Playful：stiffness 360、damping 24、mass 0.9）承接下一张卡片跃升至前景
- 动效规范：点击弹性回溯按钮（或按 `Z` 键）时，上一张滑出的卡片自退出边缘带利落弹簧过冲倒飞回卡堆顶层，同时回溯箭头逆时针轻旋 `-360deg`
- 动效规范：所有拖拽旋转、印章弹显与卡叠递进均严格遵循 `prefers-reduced-motion: reduce`，降级为利落淡入淡出过渡
- 图像与视觉：100% 纯代码绘制的 5 幅俏皮现代主义建筑风景 SVG 卡片插画（1：欧泊悬崖玻璃屋，日光珊瑚蜜桃与晴空海岸；2：松岭雪松 A 字木屋，高山琥珀与冷杉绿；3：索利斯赤陶庭院，沙漠陶土与丁香暮色；4：峡湾泊舟木舍，北欧钴蓝与海沫薄荷；5：日石葡萄园阁楼，暖蜜金与深靛蓝），叠加磨砂玻璃信息层，零位图照片、零外部链接。

## 页面与区块
### [BRAND] — 移动端物理滑动匹配卡片堆叠 (`index.html`)
1. **零装饰明亮工作室陈列舞台** — 纯净明亮的工作室画布（`#F5F7FA`），仅在居中卡堆正后方晕染轻柔的粉彩环境光晕，严格零外围杂质：无页面大标题、无顶部导航栏、无营销介绍文字、无虚假智能手机硬件边框/刘海/状态栏，也无页面页脚。
   布局：全视口居中 Flex 舞台（`min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6 sm:p-8`），仅呈现居中的独立滑动卡片匹配堆叠及其集成计数条与弹簧操作坞（`w-full max-w-[368px]`，在 390x844 与 1440x900 视口严格 0px 水平溢出）。
   动效：280ms 细腻环境光晕微弱呼应收藏翡翠绿、跳过珊瑚红或星标琥珀金。
2. **顶部紧凑磨砂卡堆状态条** — 精致极简的磨砂胶囊紧贴卡堆正上方，呈现 [BRAND] 迷你几何徽标、主题名称「[DECK_LABEL]」、当前进度计数（如「1 / 5」）以及紧凑等宽的已收藏与已星标彩点计数，让每次滑动均获得即时愉悦反馈而无冗余外框。
   布局：单行紧凑横向磨砂胶囊（`h-10 px-3.5 rounded-full bg-white/85 backdrop-blur-xl border border-[#E2E8F0]`），与 344px 卡片宽度齐平对齐。
   动效：每次收藏或星标计数递增时触发 180ms 弹性缩放微弹。
3. **三向物理景深滑动卡片堆叠** — 核心 5 卡交互堆叠，首屏即露出 3 层清晰景深错落卡片，立体堆叠质感一目了然：
1. **「[LEAD_CARD_TITLE]」** — 「[LEAD_CARD_META]」、「[LEAD_BADGE]」，标签 `海景露台`、`柴火壁炉`、`星空观景`，配日光海岸玻璃屋 SVG 插画。
2. **「松岭雪松 A 字木屋」** — 「林线山脊 · 车程 90m · $195/晚」、「94% 契合」，标签 `雪松桑拿`、`林间步道`、`暖炉`，配高山琥珀与冷杉绿 SVG 插画。
3. **「索利斯赤陶庭院」** — 「红岩台地 · 车程 3h · $215/晚」、「92% 契合」，标签 `私汤泳池`、`大漠晴空`、`陶土中庭`，配赤陶暖日落 SVG 插画。
4. **「峡湾泊舟木舍」** — 「静港海湾 · 车程 2h · $260/晚」、「95% 契合」，标签 `皮划艇码头`、`玻璃天窗`、`静谧海湾`，配晴空蓝与海沫绿 SVG 插画。
5. **「日石葡萄园阁楼」** — 「金色山谷 · 车程 75m · $230/晚」、「91% 契合」，标签 `露台山景`、`黑胶唱机`、`晨光`，配暖蜜金与暮靛蓝 SVG 插画。
向左/向右/向上拖拽时卡片随真实角旋转物理倾斜，同步浮现倾斜磨砂 **`SKIP`**、**`SAVE`** 或 **`STAR`** 印章。全部 5 张滑完后优雅切换至俏皮磨砂收官卡，展示已收藏与已星标摘要胶囊以及利落的 **`洗牌重置卡堆`** 弹簧按钮。
   布局：相对定位立体层叠卡片舞台（`w-full h-[440px] relative select-none touch-none`），顶卡可自由拖拽（`cursor-grab active:cursor-grabbing`），底部内嵌磨砂详情卡（`bg-white/88 backdrop-blur-xl rounded-[20px] p-4 m-3`），后方两张景深卡片分别向下微露 14px 与 28px。
   动效：60fps MotionValue 拖拽角旋转映射、印章透明度/缩放连续插值、后方景深卡片实时递进以及速度预测甩出。
4. **触感弹簧回溯与滑动操作坞** — 居中悬浮于卡堆正下方的磨砂玻璃圆形操作栏，排布四枚不小于 48px 的触感弹簧按钮：**回溯 Rewind**（琥珀金圆钮配实时可撤回计数徽章，将上一张滑出卡片平滑回弹至栈顶）、**跳过 Skip**（珊瑚红 X 按钮）、**星标 Star**（琥珀金星标超级精选按钮，触发上滑飞出）以及 **收藏 Save**（翡翠绿红心/收藏按钮，触发右滑飞出）。当工具抽屉关闭时同步支持键盘 `ArrowLeft`、`ArrowRight`、`ArrowUp` 与 `Z`（回溯）。
   布局：居中横向磨砂操作坞（`inline-flex items-center gap-3.5 px-4 py-2.5 rounded-full bg-white/88 backdrop-blur-xl border border-[#E2E8F0] shadow-[0_12px_32px_rgba(15,23,42,0.08)]`），跳过与收藏按钮略大（`54px`），星标（`48px`）与回溯（`46px`）错落相伴。
   动效：按下触感弹簧压缩（`scale: 0.90`）、悬停轻抬（`scale: 1.07`），触发回溯时图标逆时针旋转 -360deg。
5. **角落悬浮 Controls & Code 工具胶囊** — 全页唯一紧凑浅色磨砂双功能悬浮胶囊（`Controls` 与 `Code`），严格固定于 `fixed bottom-4 right-4 z-50` 并为外层容器及展开抽屉统一标注强制 HTML 属性 `data-vf-stage-chrome`，确保缩略图与悬停录屏采集时自动隐藏全部舞台控件并干净裁切出纯净滑动卡堆。`Controls` 抽屉支持一键触发任意方向滑动（`跳过` / `星标` / `收藏` / `回溯`）、切换弹簧物理预设（`Playful` / `Snappy` / `Floaty`）、调节最大倾角（`10deg` / `18deg` / `26deg`）、切换景深扇角（`克制` / `俏皮`）、重置整副卡堆，并仅在抽屉底部低调内置可选 `[CREDIT]` 链接（`"Template by VibeFather"` -> `https://vibefather.ai/t/mobile-swipe-card-match-stack`，绝不放在工作室画布上）。`Code` 抽屉提供带标签切换的干净可复用 `TSX` 与 `CSS` 代码片段及一键复制确认。
   布局：外层容器严格使用 `fixed bottom-4 right-4 z-50` 与 `data-vf-stage-chrome`；向上展开磨砂玻璃抽屉（Controls 宽 `w-[324px]`、Code 宽 `w-[460px]`，均限宽 `max-w-[calc(100vw-32px)]`），支持 Escape 与点击外部关闭。
   动效：以右下角为原点执行 180ms 弹簧缩放淡入展开。

## 素材
- 图标：使用 `lucide-react` (ISC) 呈现 1.85px 细线回溯（rotate-ccw）、关闭/跳过（x）、星标（star）、红心收藏（heart）、定位（map-pin）、微光（sparkles）、参数滑块（sliders-horizontal）、代码（code-2）、复制（copy）、勾选（check）与洗牌（shuffle）图标。
- 图像：全部 5 幅鲜活现代主义建筑风景卡片插画均以 React/SVG 纯代码绘制，结合多层次渐变、几何山海木屋剪影与柔滑玻璃反光层，零外部位图或链接。
- 字体：通过 `@fontsource-variable` npm 包自托管 Plus Jakarta Sans Variable、Inter Variable 与 JetBrains Mono Variable，直接打包进 `dist/`。

## 禁忌事项
- 严禁在 `#F5F7FA` 画布居中的独立滑动卡片匹配堆叠外围添加任何页面顶栏、英雄大标题、导航条、营销介绍文字或页面页脚。
- 严禁遗漏 `fixed bottom-4 right-4` 的 Controls/Code 胶囊外层容器及展开抽屉上的 `data-vf-stage-chrome` 属性。
- 严禁在 `#F5F7FA` 工作室画布上直接放置 "Template by VibeFather" 或任何 VibeFather 署名；仅将可选 [CREDIT] 链接收置于 Controls 抽屉底部。
- 严禁在滑动卡堆外围绘制虚假商用智能手机边框、刘海、灵动岛或移动操作系统状态栏。
- 严禁使用测试台标签或占位文案（如「卡片 1」「滑动演示」「Lorem ipsum」）；每张去处卡片都必须生动具体且真实可信。
- 严禁在文案、代码或注释中使用任何真实旅行、酒店、社交交友或预订品牌名。
- 严禁在前端界面任何位置显示公历年份、具体日历日期或墙钟日期时间戳。
- 严禁发起外部网络请求、加载图库照片或 CDN 字体，或在 `dist/` 中输出 source maps；确保左/右/上三向指针拖拽物理丝滑顺畅，且在 390x844 移动端与 1440x900 桌面端严格 0px 水平溢出。

---
— 提示词由 VibeFather 原创 · https://vibefather.ai/t/mobile-swipe-card-match-stack · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 授权）· 下架申诉：https://vibefather.ai/takedown
