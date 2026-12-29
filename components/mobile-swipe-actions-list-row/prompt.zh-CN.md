> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端滑动操作列表行

请严格按照以下规范构建此页面。将所有 [VARIABLES] 替换为你自己的值，其余布局、配色、字体与动效规范保持不变。

## 简介
为 [BRAND] 构建一个独立、零装饰外框的「移动端滑动操作列表行」交互 UI 组件，居中呈现在纯净的浅色摄影棚画布（`#F6F7F9`）之上。核心主体是一张利落的移动端列表卡片，展示 [LIST_TITLE] 下的 4 条精致收件箱/订单记录，行间由 1px 极细发丝分割线隔开。向左拖动可触发弹性展开的琥珀色「置顶」、靛蓝色 [SECONDARY_SWIPE_ACTION] 与鲜明珊瑚红 [PRIMARY_SWIPE_ACTION] 操作胶囊，并支持全滑弹性吸附阈值；向右拖动则展开翡翠绿「已读/完成」与暖金「星标」操作托盘。组件配备浮动「撤销」提示胶囊、「恢复演示」按钮，以及固定在 `fixed bottom-4 right-4` 并标记 `data-vf-stage-chrome` 的精简浮动 Controls 与 Code 胶囊。

- 目标受众：需要具备原生手感的横向滑动操作列表组件、追求利落弹簧物理与零外部依赖的前端工程师、移动端 Web 开发者及交互设计师。
- 核心目标：在纯净零装饰的摄影棚舞台上，以高辨识度的默认展开状态呈现博物馆级移动端滑动手势列表，支持流畅的鼠标与触控拖拽、弹性阈值吸附、可逆撤销恢复、实时物理参数调节以及一键复制 TSX 代码。
- 视觉气质：沉静日光精密质感——纯净洁白卡片表面、1px 极细发丝分割线，搭配高饱和度的珊瑚红、琥珀黄与翡翠绿手势展开托盘。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保 `dist/` 在任意静态子路径下正常运行。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/plus-jakarta-sans`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 在 `src/content.ts` 中集中管理默认 4 条收件箱/订单数据、变量绑定（[BRAND]、[LIST_TITLE]、[PRIMARY_SWIPE_ACTION]、[SECONDARY_SWIPE_ACTION]）、操作项元数据及弹簧预设。
  - 在 `src/components/SwipeActionsList.tsx` 中实现独立可复用的组件，采用统一 Pointer Events 搭配 `setPointerCapture`、`touch-action: pan-y`、阻尼横向拉阻力曲线、操作胶囊按位移等比展开、全滑弹性阈值判定，以及兄弟行间的单行展开手风琴联动。
  - 在 `src/audio.ts` 中通过 Web Audio API 纯代码合成细腻的触感点击、阈值棘轮卡扣与柔和撤销音效（仅在首次用户手势后启动，可在 Controls 中开关）。
  - 在 `src/codeSnippet.ts` 中提供干净可一键复制的独立 TSX 组件源码字符串，供右下角 Code 抽屉展示。

## 变量
- [BRAND] — 虚构工作台品牌名（默认：「隼翼调度」）。用于页面 `<title>` 及 Code 抽屉顶部注释。
- [LIST_TITLE] — 精简列表卡片标题（默认：「调度收件箱」）。展示在独立列表卡片的极简顶栏内。
- [PRIMARY_SWIPE_ACTION] — 左滑全滑破坏性操作标签（默认：「删除」）。用于鲜明珊瑚红全滑操作胶囊的简短动词。
- [SECONDARY_SWIPE_ACTION] — 左侧托盘中间操作标签（默认：「归档」）。用于靛蓝色次级左滑操作胶囊的简短动词。
- [CREDIT] — 保留指向 https://vibefather.ai/t/mobile-swipe-actions-list-row 的小号 "Template by VibeFather" 署名链接（默认：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。若你替换了变量值，请保持相同篇幅、语气与结构重写全部标题、摘要、标签与示例数据；布局、配色、字体与动效规范保持不变。
请将所有文案、素材路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续替换内容而无需改动组件代码。

## 设计规范
### 色彩
- 摄影棚日光白 `#F6F7F9` — 纯色全屏零装饰摄影棚画布底色
- 瓷白表面 `#FFFFFF` — 独立移动端列表卡片主体及可滑动前景列表行
- 极细雾线 `#E6E9EF` — 1px 极细横向行分割线与卡片描边
- 石墨深墨 `#0F172A` — 发件人主标题、未读文案与浮动撤销提示胶囊底色
- 岩灰次要 `#64748B` — 消息摘要、订单编号与相对时间标签
- 鲜明珊瑚 `#F43F5E` — 左滑删除操作胶囊及全滑弹性接管托盘
- 暖阳琥珀 `#F59E0B` — 左滑置顶操作胶囊及已置顶状态徽标
- 沉静靛蓝 `#4F46E5` — 左滑归档操作胶囊与未读圆点高亮
- 翡翠完成 `#10B981` — 右滑已读/完成展开托盘与完成确认状态

### 字体排版
- 卡片列表标题与列表行发件人标题：Plus Jakarta Sans (OFL)，字重 500/600/700
- 消息摘要、操作胶囊标签与控制浮层：Inter (OFL)，字重 400/500/600
- 订单参考编号、相对时间与 TSX 代码片段：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距与布局：全视口居中摄影棚舞台（`min-h-screen w-full flex flex-col items-center justify-center px-4 py-8 overflow-x-hidden`），不含任何外部页眉、导航栏或页脚。独立列表卡片尺寸为 `w-full max-w-[440px]`（在 390px 移动端宽度为 358px 且横向溢出为 0px），顶部设 48px 精简卡片内置栏，下方 4 条高度 84px–88px 的可滑动列表行由 1px `#E6E9EF` 细线分隔，卡片下方预留 52px 专属区域放置浮动撤销提示胶囊。
- 圆角：列表卡片外框 20px，展开托盘内悬浮操作胶囊 12px（在齐边托盘模式下为 0px），发件人首字母几何徽标 12px，撤销提示胶囊 9999px，右下角 Controls 与 Code 胶囊 9999px，Code 弹窗 18px。
- 动效：1:1 指针跟手横向位移，拖拽超过卡片宽度 82% 后施加平滑阻尼橡皮筋阻力。
- 动效：左滑操作胶囊（置顶 `#F59E0B`、归档 `#4F46E5`、删除 `#F43F5E`）随拖拽偏移等比展开，释放位移超过 -68px 后弹性吸附定格在完整展开宽度（桌面端 -192px，窄屏移动端 -176px）。
- 动效：全滑弹性阈值（默认左滑 58%）：越过阈值时珊瑚红删除胶囊瞬滑铺满整个展开托盘，并伴随 1.08x 图标微缩放与 Web Audio 棘轮滴答声；松手后执行删除并以 260ms 平滑折叠行高。
- 动效：右滑展开翡翠绿「已读/完成」（`#10B981`）与暖金「星标」（`#D97706`）操作；右滑超过 46% 立即触发已读/完成切换并利落弹回。
- 动效：全部过渡动画遵循 `prefers-reduced-motion`，在减弱动态模式下关闭弹性过冲并降级为 120ms 干脆淡入淡出。
- 图像与视觉：100% 纯代码绘制的 UI 表面、柔和几何首字母徽标、1px 极细分割线与 Lucide 矢量图标，零外部图片、照片或 CDN 请求。

## 页面与区块
### [BRAND] — 移动端滑动操作列表行 (`index.html`)
1. **纯净零装饰摄影棚日光舞台** — 纯净统一的浅色摄影棚画布（`#F6F7F9`）铺满整个视口，为居中的独立交互列表组件留出充裕呼吸感。舞台外围严禁出现页眉、主视觉大标题、营销段落、导航栏、假手机边框或页脚，仅居中展示独立的可滑动列表组件。
   布局：全视口居中纵向弹性容器（`min-h-screen w-full bg-[#F6F7F9] flex flex-col items-center justify-center px-4 py-8 overflow-x-hidden`），在 1440x900 桌面端与 390x844 移动端均严丝合缝且横向溢出为 0px。
   动效：保持静止沉静的摄影棚纯底，让全部视觉焦点汇聚在滑动行位移、展开彩色托盘与浮动撤销胶囊上。
2. **独立滑动操作列表卡片** — 纯白（`#FFFFFF`）独立移动端列表卡片（`w-full max-w-[440px]`、`rounded-[20px]`、`1px solid rgba(15,23,42,0.08)` 描边与多层柔和摄影棚阴影）。卡片内置 48px 精简顶栏，展示 [LIST_TITLE]（「调度收件箱」）、实时未读数量胶囊（「2 条未读」），以及当任意行被修改或移除后显示的柔和「恢复演示」按钮（`RotateCcw` 图标）。1px `#E6E9EF` 细线下方排布 4 条虚构收件箱/订单行，行间严格以 1px `#E6E9EF` 发丝线隔开（绝不出现日历日期或年份，仅展示等宽订单号与相对时间）：(1) 林玛伦 · `#4082` ·「四号装卸位货件已备妥」·「承运员已核验易碎箱铅封并签收交接单。」·「2m」（带靛蓝未读圆点）；(2) 维加 · `#4079` ·「新版面料样卡已发出」·「哑光亚麻与炻瓷辅料已打包等待早班揽收。」·「14m」（未读；初始加载即默认处于高辨识度的左滑展开定格态，让琥珀色「置顶」、靛蓝色 [SECONDARY_SWIPE_ACTION] 与珊瑚红 [PRIMARY_SWIPE_ACTION] 胶囊在首帧即清晰可见）；(3) 佐藤花 · `#4071` ·「仓库提货时段已确认」·「B 号月台已完成托盘清场，可在午间截单前交接。」·「1h」（已读，带星标）；(4) 布鲁克斯 · `#4064` ·「清关核对清单已签署」·「商业发票复核无误并已随货运舱单归档。」·「3h」（已读）。每行均支持顺滑的鼠标与触控横向拖拽：左滑展开「置顶」（`#F59E0B`）、[SECONDARY_SWIPE_ACTION]（`#4F46E5`）与 [PRIMARY_SWIPE_ACTION]（`#F43F5E`）并支持全滑弹性接管；右滑展开翡翠绿「已读/完成」（`#10B981`）与暖金「星标」（`#D97706`）。拖动任一行时自动弹性收回其余已展开行。全部 4 行移除后，卡片内呈现简洁空态与醒目的「恢复演示」按钮。
   布局：居中 `w-full max-w-[440px]` 卡片，每行外壳设置 `overflow-hidden`，确保位移前景行与背后等比展开托盘绝不溢出卡片边界或在 390px 屏幕产生横向滚动。
   动效：实时 1:1 跟手拖拽、操作胶囊等比宽度展开、松手弹簧过冲定格、越过阈值后的全滑弹性接管以及平滑行高折叠退出。
3. **浮动撤销提示胶囊** — 列表卡片正下方（间距 16px）预留专属空间，用于呈现高对比度深墨色浮动撤销提示胶囊（`#0F172A` 底色、纯白文字、对应操作的彩色状态圆点，例如「已删除 #4079 · 维加」，配触感「撤销」按钮及纤细倒计时进度条）。点击「撤销」可立即将被删除或归档的行以弹性行高展开恢复至原位置；当多行被移除时同时提供快捷「恢复演示」入口。
   布局：卡片正下方居中（`w-full max-w-[440px] h-12 flex items-center justify-center mt-4`），与右下角 `fixed bottom-4 right-4` 控制胶囊保持清晰垂直间距。
   动效：180ms 向上弹簧入场（`translateY 8px -> 0`、`scale 0.96 -> 1`），倒计时结束或点击撤销后平滑淡出。
4. **右下角浮动 Controls 与 Code 胶囊** — 极简摄影棚控制条严格固定在 `fixed bottom-4 right-4`，并由带精确属性 `data-vf-stage-chrome` 的单一容器包裹，使自动缩略图与悬停视频录制自动隐藏该条而交互预览完整保留。容器内仅放两枚精简磨砂日光胶囊：(1)「Controls」（`SlidersHorizontal` 图标），点击向上展开磨砂浮层，内含弹簧手感切换（利落 / 弹性 / 柔顺）、全滑阈值滑块（45%–75%）、托盘样式切换（圆角胶囊 / 齐边托盘）、Web Audio 触感音效开关、快捷演示触发按钮（「展开第 2 行」「恢复全部行」），以及静置在 Controls 浮层最底部的 11px [CREDIT] 署名链接；(2)「Code」（`Code2` 图标），点击打开居中代码弹窗，展示带语法高亮风格的独立可复制 `SwipeActionsList.tsx` React + Tailwind 源码及一键复制确认。
   布局：`fixed bottom-4 right-4 z-50 flex items-center gap-2` 容器并标注 `data-vf-stage-chrome`；Controls 浮层与 Code 弹窗在 390px 移动端严格不超出视口宽度。
   动效：160ms 利落向上缩放淡入浮层，以及复制代码后的勾选图标平滑切换。

## 素材
- icon：通过 `lucide-react` (ISC) 安装：`Pin`、`Archive`、`Trash2`、`Check`、`CheckCheck`、`Star`、`RotateCcw`、`Undo2`、`SlidersHorizontal`、`Code2`、`Copy`、`X`、`Volume2`、`VolumeX`、`Inbox`。
- font：通过 `@fontsource/plus-jakarta-sans`、`@fontsource/inter` 与 `@fontsource/jetbrains-mono` 自托管 OFL 字体，零外部字体 CDN 请求。

## 禁忌事项
- 严禁在独立列表卡片外部渲染任何页眉、主视觉大标题、介绍段落、导航栏、侧边栏或可见页脚——保持 `#F6F7F9` 摄影棚画布 100% 零装饰。
- 严禁遗漏固定在 `fixed bottom-4 right-4` 的 Controls 与 Code 胶囊外层容器上的精确属性 `data-vf-stage-chrome`，并务必将可选 [CREDIT] 链接收入 Controls 浮层内部而非直接悬浮在舞台上。
- 严禁在列表卡片外围绘制假手机硬件边框、系统状态栏、刘海或操作系统壳体。
- 严禁提及任何真实品牌名、邮箱应用或操作系统商标（禁止出现 Apple、iOS、Gmail、Outlook、WhatsApp 等）。
- 严禁在界面任何位置显示日历日期、月/日戳或年份——仅使用如 `2m`、`14m`、`1h`、`3h` 的相对时长与订单编号。
- 严禁在首屏加载时让全部 4 行都处于合拢状态——第 2 行须默认平滑预展开至左侧，让琥珀色置顶、靛蓝色归档与鲜明珊瑚红删除滑动胶囊在静态帧与实时预览中一眼可辨。
- 严禁在 390x844 移动端视口出现任何横向溢出；每行设置 `overflow-hidden` 并将展开托盘宽度安全约束在卡片宽度之内。
- 严禁加载外部 CDN 字体、外部图片或音频文件；字体通过 Fontsource 打包，可选触感点击通过 Web Audio API 合成，在 `vite.config.ts` 中设置 `base: './'` 与 `sourcemap: false`，并在 `ASSETS.md` 中列明依赖包协议。

---
— 提示词由 VibeFather 制作 · https://vibefather.ai/t/mobile-swipe-actions-list-row · CC BY-NC 4.0（非商用免费；商业用途需 VibeFather Pro 授权）· 下架申诉：https://vibefather.ai/takedown
