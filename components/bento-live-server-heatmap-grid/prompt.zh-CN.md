> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 便当格实时服务器热力网格

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色深黑曜石画布（#070A10）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚极致利落的 Bento 便当格可观测性卡片：内含 16×7（共 112 格）实时服务器吞吐热力矩阵与 5 级精密校准亮度阶梯、可平滑滑移检视悬停/选中格精确指标的悬浮浮层（如「Slot 14 · 4,210 req · 12ms p99」）、分段周期标签（「7D」「30D」「90D」）、3 色板切换器（「Emerald」「Cyan」「Amber」）、底部等宽 KPI 摘要微砖，以及手势解锁的细腻悬停微滴答 Web Audio 音效。音频静音开关、Controls 参数弹层（实时负载微脉冲开关、坐标轴开关、定位峰值格、重置视图）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 构建暗色便当格遥测微件与贡献/吞吐热力图的开发者基础设施团队、可观测性创业公司与前端工程师。
- 核心目标：在纯粹的 `#070A10` 深黑曜石舞台中央呈现一枚清晰凌厉的 16×7 暗色 Bento 服务器热力网格卡片，让访客自由滑过 112 枚校准微格并透过丝滑悬浮指标浮层读数、切换 7D/30D/90D 周期与翡翠/青蓝/琥珀色阶，并感受克制的悬停微滴答听觉反馈。
- 整体调性：技术感暗色 Bento 精密排版、清晰可观测性遥测、沉静视觉层级与轻快开发者实用美学。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/inter`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500, 600）；零外部 CDN 链接。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/heatmap.ts`、`src/lib/heatmapData.ts`、`src/lib/tickAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/ServerHeatmapCard.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台画布严格保持纯均匀实色 `#070A10`，严禁出现覆盖视口边缘的大面积径向渐变、触边网格线或暗角边界。
  - 在 `src/lib/heatmapData.ts` 中为 3 个分段周期（「7D」「30D」「90D」，默认「30D」）编写确定性、真实感十足的 16×7（112 格）服务器吞吐数据集。全程严禁任何公历年份或日历日期——7 行清晰标注为边缘分片（`N01`..`N07`），16 列标注为时间槽位（`01`..`16`）。确保第 N03 行 Slot 14（首次加载默认预聚焦的热点格！）精确呈现 `Slot 14 · 4,210 req · 12ms p99`（其中 `req` 读取 `[METRIC_UNIT]`），使悬浮提示框在首帧即刻生动鲜活。
  - 在 `src/content.ts` 中为全部 3 套色板精密校准 5 级视觉感知亮度阶梯（从闲置 L0 至峰值 L4）：(1)「Emerald」（默认激活：`#131A26`、`#0D3B2E`、`#0F6B4E`、`#10B981`、`#34D399`）、(2)「Cyan」（`#131A26`、`#0C3347`、`#0E6085`、`#06B6D4`、`#38BDF8`）、(3)「Amber」（`#131A26`、`#3D280A`、`#78480E`、`#D97706`、`#FBBF24`）。点击切换 Emerald、Cyan 或 Amber 时，112 枚微格、焦点微光、在线指示灯与 5 级图例均在 240ms 内同步丝滑过渡。
  - 在热力矩阵凹槽内构建平滑悬浮检视提示框：指针悬停或点击/键盘聚焦任意一格时，暗色半透明玻璃提示胶囊（`#090E16/95`、边框 `#273449`、柔和投影）顺滑滑移至目标格上方（自动对左右边界做防裁切钳位，首行自动翻转至下方）。展示清晰结构化等宽遥测：`Slot {col} · {requests} [METRIC_UNIT] · {p99}ms p99`，并配分片编号（如 `N03`）与色阶指示点。
  - 在卡片顶栏内置利落的交互控件：左侧展示集群身份（「[BRAND]」眉标、`[CLUSTER_NAME]` 等宽编号与「[UPTIME_BADGE]」脉冲在线胶囊），右侧并排放置分段周期标签（「7D」「30D」「90D」）与带迷你色点的色板切换胶囊（「Emerald」「Cyan」「Amber」）。
  - 在 16×7 网格下方配置克制的 Bento 底部摘要条：包含 3 组根据当前周期实时计算的等宽指标（峰值槽位吞吐、中位 p99 延迟、周期总请求量），右侧配 5 格校准强度图例（「Idle」至「Peak」）。
  - 在 `src/lib/tickAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次交互手势解锁）：指针滑过矩阵微格时按强度等级映射极轻柔的 18ms 滤波正弦微滴答（620Hz–1180Hz，节流 ≥45ms 确保快速扫过如丝顺滑不噪耳），切换周期与色板伴随利落段落微响。
  - 确保 `ServerHeatmapCard.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉一键复制导出干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构边缘基础设施品牌（默认：「隼翼边缘」）。展示在卡片头部的虚构云可观测性或边缘路由品牌名。
- [CLUSTER_NAME] — 等宽服务器集群标识（默认：「us-east-mesh-01」）。展示在在线状态灯旁的技术集群编号。
- [METRIC_UNIT] — 吞吐量单位后缀（默认：「req」）。悬浮检视提示框中显示的简短吞吐单位（如 req、ops、jobs）。
- [UPTIME_BADGE] — 实时可用性胶囊文案（默认：「99.98% LIVE」）。卡片头部的紧凑可用率读数（严禁日期或年份）。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/bento-live-server-heatmap-grid（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

## 设计规范
### 色彩
- 深黑曜石舞台 `#070A10` — 默认 100dvh 均匀纯色画廊舞台画布
- 便当遥测卡面 `#0D121B` — 居中可观测性 Bento 卡片外壳与角落控制胶囊
- 凹嵌矩阵展槽 `#090D14` — 16×7 热力网格容器槽、分段标签轨与 KPI 微砖
- 技术极细边线 `#1C2535` — 1px 卡片外框、内部 Bento 分隔线与网格微描边
- 闲置格石墨灰 `#131A26` — 全部色板通用的 0 级闲置热力格底色
- 翡翠峰值色阶 `#10B981` — 默认 Emerald 色板核心高亮强调（#0D3B2E -> #34D399）
- 青蓝峰值色阶 `#06B6D4` — Cyan 色板核心高亮强调（#0C3347 -> #38BDF8）
- 琥珀峰值色阶 `#F59E0B` — Amber 色板核心高亮强调（#3D280A -> #FBBF24）
- 清冽遥测白墨 `#F1F5F9` — 集群主标题、悬浮提示读数与 KPI 数值（对比度 >15:1）
- 沉静坐标灰蓝 `#8896AC` — 分片行标（N01–N07）、槽位序号、图例说明与未选中标签（对比度 >5.7:1）

### 字体排版
- 卡片标题、色板名称、KPI 说明与 Controls 界面：Inter (OFL)，字重 400/500/600
- 集群编号、悬浮格遥测提示、坐标轴、KPI 数值与 TSX 代码：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距规范：全屏 100dvh 居中弹性画廊舞台，居中呈现一枚紧凑暗色 Bento 热力图卡片（桌面宽 `clamp(540px, 48vw, 660px)`，内边距 22px–24px）于充裕的 `#070A10` 黑曜石留白之中。16×7 网格采用均匀方格（桌面 26px–30px 格宽、5px 间距），矩阵凹槽顶部留足净空使悬浮提示框绝不遮挡顶栏；390×844 手机端宽 `calc(100vw - 24px)`，16 列等比收缩为紧凑微格（14px–16px 格宽、3px 间距），顶栏控件优雅折行且 0px 横向溢出；右下角控制胶囊严格固定于距边 16px（`bottom-4 right-4`）。
- 圆角规范：暗色 Bento 外壳 22px 圆角配 1px 技术细线；矩阵凹槽与底部 KPI 微砖 14px 圆角；桌面 6px（手机 3px）校准热力微格；悬浮检视提示框 10px 圆角；分段周期标签、色板切换胶囊、状态角标与右下角控制胶囊均为 9999px 全圆角。
- 动效：悬浮提示框顺滑追踪：150ms `cubic-bezier(0.22, 1, 0.36, 1)` 丝滑滑移指标胶囊至任意悬停或聚焦微格上方。
- 动效：周期切换波浪过渡：280ms 细腻按列微错峰亮度过渡，在 7D、30D 与 90D 数据集间流畅演进 16×7 矩阵。
- 动效：色板同步变色：220ms 全格同步色彩过渡，即时刷新 Emerald、Cyan、Amber 的 5 级强度色阶、图例色块与焦点环。
- 动效：微格悬停聚焦与微滴答：120ms 锐利内高光框与轻微 `scale(1.08)` 浮起，联动节流手势解锁 Web Audio 悬停微滴答。
- 动效：减弱动态兼容：遵循 `prefers-reduced-motion: reduce`，暂停实时微脉冲且微格与提示框清爽无抖动落位。
- 视觉素材：100% 纯代码 Bento 遥测热力网格，采用精密校准 CSS 亮度色阶令牌与利落 Lucide 矢量图标——零外部图片或图表 CDN。

## 页面与区块
### [BRAND] — 便当格实时服务器热力网格 (`index.html`)
1. **深黑曜石纯净画廊舞台** — 全视口均匀纯色深黑曜石画布（`#070A10`），零常驻导航栏、零营销首屏文案、零侧边栏、零页脚、零 VibeFather 署名文字，正中留白呈现唯一的便当格实时服务器热力网格卡片。
   布局：`min-h-[100dvh] w-full bg-[#070A10] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative`。
   动效：静止均匀纯色 `#070A10` 画布，边缘零大范围渐变或暗角。
2. **Bento 遥测顶栏、周期标签与色板切换器** — 居中 `#0D121B` Bento 卡片顶栏，左侧展示「[BRAND]」眉标、`[CLUSTER_NAME]` 标题与脉冲「[UPTIME_BADGE]」在线胶囊，右侧排布分段周期标签（「7D」「30D」「90D」）与带色点标识的可点击色板切换按钮（「Emerald」「Cyan」「Amber」）。
   布局：`flex items-start sm:items-center justify-between gap-3 flex-wrap`。
   动效：180ms 平滑分段激活切换与同步色板过渡。
3. **16×7 校准吞吐矩阵与悬浮指标提示框** — 凹嵌 `#090D14` 热力矩阵展槽，以 5 级校准亮度呈现 16 列 × 7 行（112 格）服务器吞吐分布，配清晰等宽行标（`N01`–`N07`）与列槽刻度（`01`–`16`）。首次加载即预聚焦于热点格 Slot 14 并展示平滑悬浮玻璃提示框（`Slot 14 · 4,210 [METRIC_UNIT] · 12ms p99`），随指针或键盘滑移实时检视任意单元格并伴随克制节流 Web Audio 微滴答。
   布局：`mt-4 relative rounded-[14px] bg-[#090D14] border border-[#1C2535] px-3.5 pt-12 pb-4 sm:px-5 sm:pt-12 sm:pb-5`。
   动效：150ms 悬浮提示框滑移追踪、120ms 微格聚焦浮起与 280ms 周期切换强度演进。
4. **等宽摘要 KPI 条与 5 级强度图例** — 卡片底部紧凑横栏，左侧呈现由当前周期实时汇总的 3 组等宽遥测读数（峰值槽位、中位 p99、周期总量），右侧配 5 级校准强度图例（「Idle」至「Peak」）。
   布局：`mt-4 pt-3.5 border-t border-[#1C2535] flex items-center justify-between gap-3 flex-wrap`。
   动效：220ms 切换 7D/30D/90D 时的平稳等宽数值更新。
5. **右下角舞台控制胶囊、参数弹层与可复制 TSX 抽屉（`data-vf-stage-chrome`）** — 严格固定于 `fixed bottom-4 right-4`（距边 16px），外层 `fixed` 容器必须携带精确 HTML 属性 `data-vf-stage-chrome`。默认折叠为一枚极简黑曜石 Bento 胶囊（高 38px，边框 `#1C2535`，`bg-[#0D121B]/95 backdrop-blur-md`），包含三个触发器：音频静音/开启（Volume2/VolumeX）、「Controls」（SlidersHorizontal）与「Code」（Code2）。点击「Controls」打开紧凑弹层，支持开关「实时负载微脉冲」（轻柔实时微调 2–3 格）、开关「坐标轴标签」、一键「定位峰值槽位」与「重置视图」；点击「Code」从右侧滑出代码抽屉，展示干净独立、一键可复制的 shadcn/Tailwind + React TypeScript 组件代码（`ServerHeatmapCard.tsx`）。
   布局：外层包装含 `data-vf-stage-chrome` 且 `fixed bottom-4 right-4 z-30`；Controls 弹层 `fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]`；Code 抽屉 `fixed inset-y-0 right-0 w-full max-w-[540px] z-50`。
   动效：180ms 弹层缩放淡入与 240ms 右侧代码抽屉滑入，支持 Escape 与点击外部关闭。

## 素材
- icon：通过 npm 安装 `lucide-react`（ISC 协议）提供遥测角标、色板控件与角落控制栏图标（Activity、Server、Sparkles、SlidersHorizontal、Volume2、VolumeX、Code2、Copy、Check、RotateCcw、X）。
- font：在 `src/main.tsx` 中通过 `@fontsource/inter`（OFL-1.1）与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管字体，零外部字体请求。

## 禁忌事项
- 严禁省略右下角悬浮控制栏外层 `fixed` 容器（`fixed bottom-4 right-4`）上的精确 HTML 属性 `data-vf-stage-chrome`。
- 严禁在居中 Bento 热力图卡片之外渲染任何常驻顶部导航栏、可观测性侧边栏、营销首屏文案或页面页脚。
- 严禁在 `#070A10` 深黑曜石画布边缘绘制全屏径向渐变、点阵网格或暗角边界；视口外围必须严格保持均匀纯色 `#070A10`。
- 严禁在在线界面中渲染任何「VibeFather」或「Template by VibeFather」署名文字、徽章或链接——本纯净舞台独立组件不渲染 [CREDIT]。
- 严禁在坐标轴、头部或提示框中显示任何公历年份（如 2024、2025、2026）或具体日历日期；统一使用相对槽位（Slot 01–16）与相对周期（7D、30D、90D）。
- 严禁在悬停最左列或最右列微格时让悬浮检视提示框裁切溢出卡片边界。
- 严禁发起任何外部网络请求、加载 CDN 图表库或字体或外部音频文件；须通过手势解锁 Web Audio API 合成悬停微滴答，本地打包字体，Vite 须配置 `base: './'` 与 `build.sourcemap: false`。
- 严禁在 390×844 手机端或 1440×900 桌面端出现水平溢出。
- 严禁在 `ServerHeatmapCard.tsx` 或导出的一键复制 TSX 代码中导入任何演示外框组件。

---
— Prompt by VibeFather · https://vibefather.ai/t/bento-live-server-heatmap-grid · CC BY-NC 4.0（非商业用途；商用需 VibeFather Pro 授权）· 申诉移除：https://vibefather.ai/takedown
