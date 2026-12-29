> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 小程序胶囊导航栏组件

请严格按照下方规范构建本页面，用你自己的业务内容替换 [VARIABLES] 中的变量值，其余布局、色彩、字体与交互细节保持不变。

## 简介
构建一个独立的零外框移动端小程序顶部胶囊导航栏 UI 组件，居中展示于纯净的冷调日光画布（#F5F7FA）上。组件呈现磨砂半透明顶部导航栏、自适应返回/首页导航、弹簧路由标题切换，以及标志性的右侧双功能胶囊按钮（左侧三点更多图标 | 细分割线 | 右侧同心圆关闭图标），并联动磨砂弹簧操作抽屉（分享、置顶、复制链接、刷新、浮窗模式、权限设置）、随滚动变化的浅色/深色自适应顶栏状态、Web Audio 轻触音效，以及固定于右下角并带有 data-vf-stage-chrome 属性的紧凑 Controls / Code 悬浮胶囊。

- 目标受众：需要在 React 项目中打造原生级嵌入式顶部导航栏与胶囊菜单的移动端前端工程师、设计系统构建者与独立开发者。
- 核心目标：提供一套清爽克制、触感细腻、零外围干扰且附带可复制 TSX 集成代码的移动端胶囊导航标杆组件。
- 语气风格：沉静、通透、精准且视觉均衡——依靠柔和磨砂玻璃、1px 细描边与自然弹簧物理动效传递质感。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS v4
- 依赖库：motion (MIT), lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 Vite 中配置 base: './' 与 build.sourcemap: false，确保静态资源按相对路径加载且不输出 source map。
  - 在 src/main.tsx 中直接引入 @fontsource-variable/plus-jakarta-sans、@fontsource-variable/inter 与 @fontsource/jetbrains-mono，零外部 CDN 链接。
  - 将全部文案、路由页面、操作抽屉磁贴标签、权限开关与可复制 TSX 代码统一存放在 src/content.ts 中，便于一键替换品牌内容。
  - 在 src/lib/sound.ts 中通过 Web Audio API 合成轻脆玻璃轻点声、抽屉弹起气音与确认提示音，严格在首次用户交互后激活。
  - 将可复用导航栏核心组件导出在 src/components/MiniAppCapsuleHeader.tsx，将操作抽屉导出在 src/components/CapsuleActionSheet.tsx，使 Code 抽屉展示真实生产级 Props。

## 变量
- [BRAND] — 虚构轻量应用名称（默认值：「澄光茶研社」）。用于根页面标题、操作抽屉身份栏与重新打开恢复胶囊。
- [PRIMARY_ROUTE] — 首屏默认打开的二级路由标题（默认值：「抹茶品鉴通票」）。居中显示在导航栏内，使左侧返回与右侧胶囊第一时间完整呈现。
- [ITEM_SUBTITLE] — 活跃视图内的精炼副标题（默认值：「头采仪典抹茶 · 吧台 B 区」）。不含日期的简短详情信息。
- [IMMERSIVE_ROUTE] — 深色磨砂沉浸式头图路由标题（默认值：「焙火风味探索」）。用于演示深色背景下的浅色半透明胶囊自适应对比。
- [PASS_CODE] — 不含日期的简短通票或编号标识（默认值：「通票 #LT-309」）。以等宽字体展示在卡片内。
- [CREDIT] — 保留指向 https://vibefather.ai/t/mobile-miniapp-capsule-nav-header 的低调「Template by VibeFather」署名链接（默认：保留，仅放置于 Controls 控制抽屉底部而非开放画布；删除此行即可移除）

下方「页面与区块」中的文案以默认变量值编写。如果你的变量值不同，请按同等篇幅、语气与结构改写全部标题、说明与标签；布局、配色、字体与动效保持不变。
请将全部文案、配置与链接集中存放在同一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

## 设计规范
### 配色
- 冷调日光展台 `#F5F7FA` — 独立组件卡片外围的纯净统一画布底色。
- 瓷白视口面 `#FFFFFF` — 小程序主视口底面、卡片背景与浅色磨砂导航基底色。
- 雾灰细描边 `#E2E8F0` — 1px 外框描边、卡片细分割线与胶囊外圈描边色。
- 深岩曜黑 `#0F172A` — 高对比度导航标题、浅色模式下胶囊图标与主文字色。
- 冷岩次灰 `#64748B` — 次级元信息、路由路径与操作抽屉磁贴说明文字色。
- 钴蓝清霜 `#2563EB` — 主交互强调色、当前路由徽章与聚焦态描边色。
- 冰川天青晕 `#E0F2FE` — 置于磨砂导航栏背面的柔和半透明氛围渐层。
- 薄荷琉璃晕 `#DCFCE7` — 与冰川天青搭配的第二层柔和渐层，凸显毛玻璃折射层次。
- 午夜沉浸底 `#1E293B` — 深色磨砂沉浸式路由头图基底，用于展示胶囊高对比反色自适应。
- 翡翠确认绿 `#10B981` — 已置顶状态指示点、轻提示成功徽章与权限开关激活色。

### 字体排版
- 导航标题与区块标题：Plus Jakarta Sans (OFL)，字重 600/700
- 界面控件与正文文案：Inter (OFL)，字重 400/500/600
- 通票编号与代码抽屉：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：居中展台保留移动端 16px / 桌面端 24px 外边距；独立组件外框最大宽度 404px（390px 移动端零横向溢出），吸顶导航栏高度 56px 且左右功能槽位严格对称 88px 以保证标题居中不偏移，导航触发区与抽屉磁贴触控热区均 >= 44px。
- 圆角：独立组件外框 28px 圆角，右侧双功能胶囊与左侧返回/首页胶囊采用 9999px 全圆角，上滑磨砂操作抽屉顶部 24px 圆角，操作磁贴与内容卡片 18px 圆角。
- 动效：路由切换采用横向轻滑过渡（24px 位移 + 透明度交叉淡入，弹簧参数 stiffness 380, damping 32），同时顶部标题执行细腻的纵向蒙版切换。
- 动效：滚动内部小程序视口时，导航栏背景磨砂透明度（0.45 -> 0.86）、模糊深度与底部细描边以 60fps 平滑插值变化。
- 动效：点击胶囊左侧三点菜单触发器，底部磨砂操作抽屉从卡片底缘弹簧升起，功能磁贴以 20ms 间隔错峰呈现。
- 动效：点击胶囊右侧同心圆关闭图标，组件卡片平滑缩放收纳为居中恢复胶囊（「重新打开 [BRAND]」）或迷你浮窗气泡，点击即流畅弹回。
- 动效：全部过渡动画在 prefers-reduced-motion 下优雅降级为干净利落的即时透明度切换。
- 视觉风格：100% 纯 CSS 磨砂玻璃渐层、原创几何 SVG 胶囊图标（中间略大的三点更多符号与同心圆环关闭符号）、精致 Lucide 图标及顶栏下方柔美 SVG 氛围流光；零外部照片与零网络请求。

## 页面与区块
### [BRAND] — 小程序胶囊导航栏（`index.html`）
1. **纯净冷调日光展台** — 全屏冷白画布（#F5F7FA）上仅居中展示独立的小程序胶囊导航组件容器（最大宽度 404px，rounded-[28px]，细描边 #E2E8F0，无假手机边框、无电量时间状态栏、无任何外围页头、简介或页脚）。点击关闭后画布中央仅显示一枚简洁恢复胶囊（「重新打开 [BRAND]」），可一键弹回。
   布局：min-h-screen w-full flex items-center justify-center p-4 sm:p-6 bg-[#F5F7FA] overflow-x-hidden。
   动效：首屏即刻可见默认二级路由磨砂激活态；最小化与恢复均采用弹性缩放过渡。
2. **磨砂半透明胶囊导航顶栏** — 吸顶 56px 导航栏覆盖在柔和的冰川天青（#E0F2FE）与薄荷琉璃（#DCFCE7）流光背景之上，直观展现 backdrop-filter 毛玻璃质感。左侧区域随路由深度智能演进：根页面显示低调品牌徽标，二级页（默认态）显示清透返回箭头胶囊，三级深层页显示「返回 | 首页」双按钮胶囊。中间居中呈现动画路由标题（默认「[PRIMARY_ROUTE]」），置顶后伴随低调翡翠绿指示点。右侧固定 86x32px 标志性双功能胶囊：左半区为定制 SVG 三点横向更多图标（中点略大），中间为 1px 竖向细分割线，右半区为定制 SVG 同心圆环关闭图标。进入沉浸式深色页时自动切换为深色磨砂高对比样式。
   布局：Sticky top-0 z-20 h-14 px-3.5 grid grid-cols-[92px_1fr_92px] items-center backdrop-blur-xl transition-colors。
   动效：层级加深时左侧控件顺滑淡入缩放；居中标题 12px 纵向淡切；胶囊左右热区按压具备 scale-95 微回弹与 Web Audio 轻脆点击音。
3. **可滚动小程序交互预览视口** — 紧贴吸顶导航栏下方的 456px 高可滚动轻量视口，方便用户真实体验内容在毛玻璃顶栏下滑动穿透的效果及多级路由跳转。首屏默认停留在二级路由（「[PRIMARY_ROUTE]」），展示清透品鉴卡片（「[ITEM_SUBTITLE]」、「[PASS_CODE]」）、三枚快捷演示操作（「进入深层页（返回+首页）」跳转至第 3 层、「预览深色磨砂顶栏」跳转至「[IMMERSIVE_ROUTE]」、「展开胶囊菜单（•••）」直接打开抽屉），下方辅以简洁品鉴笔记卡片用于测试滚动模糊过渡。
   布局：Relative h-[456px] overflow-y-auto px-4 pt-16 pb-5 space-y-3 bg-white。
   动效：横向弹簧入栈/出栈过渡；滚动联动顶栏磨砂浓度渐变；点击刷新呈现 420ms 微光重载动画。
4. **弹簧磨砂胶囊操作抽屉与轻提示** — 点击胶囊三点按钮（或在 Controls 中切换）后，在 404px 组件框内从底缘向上弹起，配柔和暗化遮罩。顶部展示品牌徽标、「[BRAND]」、已验证轻应用徽章及实时置顶标识；主体为两排 4 列圆角磨砂磁贴（第一排：分享、置顶/取消置顶、复制链接、刷新页面；第二排：收起浮窗、权限面板开关、反馈建议、音效开关），内置可展开的内联权限微抽屉（定位与剪贴板开关），底部为通栏「取消」按钮。每项操作均在视口内触发柔和的磨砂胶囊 Toast 提示。
   布局：Absolute inset-0 z-30 严格限定在组件框内，顶部 24px 圆角，4 列均衡磁贴网格。
   动效：弹簧升起（stiffness 420, damping 34），磁贴错峰弹入，悬浮 Toast 2.2 秒后优雅淡出。
5. **角落工作台悬浮胶囊与抽屉（data-vf-stage-chrome）** — 严格固定在 fixed bottom-4 right-4 且外层带有 data-vf-stage-chrome 属性的紧凑瓷白双胶囊：「Controls」与「Code」。展开 Controls 浮层（同样标注 data-vf-stage-chrome）可切换顶栏主题（自动适配 / 浅色磨砂 / 深色半透明）、路由深度（根页面 / 二级返回 / 三级返回+首页）、一键开关胶囊操作抽屉、切换 Web Audio 音效开关，并在面板最底部低调放置可选的 [CREDIT] 链接（「Template by VibeFather」）。展开 Code 浮层（标注 data-vf-stage-chrome）展示规范的 MiniAppCapsuleHeader 与 CapsuleActionSheet TypeScript React 调用代码及一键复制按钮。
   布局：fixed bottom-4 right-4 z-40 flex items-center gap-1.5；浮层在 390px 移动端严格不越界、零横向溢出。
   动效：右下角原点 200ms 轻快缩放弹出，支持点击外部与 Escape 键关闭。

## 素材
- 图标：安装 lucide-react (ISC) 提供返回箭头、首页、分享、置顶、链接、刷新、浮窗、安全权限、消息、音量、滑块、代码、勾选与复制图标；胶囊内标志性的三点更多图标与同心圆关闭环使用原创内联 SVG 路径精准绘制。
- 图像：全部磨砂氛围渐层、品牌徽标与半透明玻璃质感均由纯 CSS 与内联 SVG 实现，零外部位图素材。
- 字体：通过 Fontsource 自托管 Plus Jakarta Sans (@fontsource-variable/plus-jakarta-sans)、Inter (@fontsource-variable/inter) 与 JetBrains Mono (@fontsource/jetbrains-mono)，均为 OFL-1.1 协议，在 src/main.tsx 中直接引入。

## 禁忌事项
- 严禁在独立组件框外围添加任何页头、导航栏、营销大标题、说明段落、侧边栏或画布页脚。
- 严禁在组件外围绘制假手机边框、刘海、灵动挖孔、信号电量状态栏或商用设备轮廓。
- 严禁遗漏 fixed bottom-4 right-4 处的 Controls/Code 胶囊容器及其展开抽屉/弹窗上的 data-vf-stage-chrome 属性。
- 严禁将 VibeFather [CREDIT] 链接放在开放画布上；必须严格收纳于可折叠的 Controls 抽屉底部。
- 严禁在任何界面文案或代码中提及或模仿任何真实超级应用、支付平台、通讯软件或移动操作系统品牌名与商标。
- 严禁在前端界面任何位置显示公历日期、时间戳或年份。
- 严禁通过网络加载外部字体、图片、脚本或音频；所有点击音效须使用 Web Audio API 本地合成。
- 严禁在 390px 视口宽度下产生任何横向溢出，严禁在 dist/ 中残留 source map。
- 严禁使用 opacity-0 或 clip-path 滚动触发隐藏初始内容；首屏必须立即清晰呈现磨砂激活态。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-miniapp-capsule-nav-header · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
