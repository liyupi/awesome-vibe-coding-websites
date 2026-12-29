> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 便当盒实时系统状态栏

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中悬浮于均匀纯色深邃黑曜石画布（#070A10）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚精致的暗色 Bento 服务健康度与可用性遥测卡片，配备柔和呼吸发光的翡翠绿运行信标（「[STATUS_HEADLINE] · [UPTIME_VALUE]」）、可切换实时区域遥测数据的分段区域标签胶囊（US-East、EU-Central、AP-Tokyo）、支持悬停或聚焦任意一天即浮现精确延迟与故障详情气泡卡的 60 天交互式状态胶囊条（仅使用相对天数偏移，绝不出现公历年份）、紧凑 3 格等宽遥测微指标条、优雅内嵌于卡片底部的可展开近期事件日志行，以及细腻的交互触发式 Web Audio 遥测脉冲提示音。静音开关、状态模拟 Controls 弹层与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 构建高可信度可观测性与服务状态 Bento 控件的前端工程师、SaaS 创始人与开发者工具设计团队。
- 核心目标：在纯黑曜石舞台中央聚焦呈现一枚标志性的暗色 Bento 系统状态遥测卡片，让发光翡翠信标、带悬浮延迟详情卡的 60 天状态胶囊条、区域切换、可展开故障抽屉与触感 Web Audio 脉冲音清脆灵敏、即开即用。
- 整体调性：手术刀般精准、克制沉稳、暗黑黑曜石精密感、静谧运维信赖感与极简 Bento 秩序美学。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/plus-jakarta-sans`（500, 600, 700）、`@fontsource/inter`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500, 600）；零外部 CDN 链接。
  - 采用清晰模块化目录：`src/content.ts`、`src/types/status.ts`、`src/lib/telemetryAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/UptimePillBar.tsx`、`src/components/BentoSystemStatusBar.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台画布严格保持纯均匀实色 `#070A10`，严禁出现覆盖视口边缘的大面积径向渐变、漫反射光斑或暗角！翡翠绿信标的微弱光晕严格收敛在卡片内 10px 状态指示点周围。
  - 在 `src/content.ts` 中为 3 个可选区域构建确定性、细节丰富的 60 天遥测数组：「US-East」（默认，99.98% 可用率、18ms p95、99.994% 成功率、14/14 边缘节点，含 2 个琥珀色轻微延迟日 + 1 个玫瑰红短暂路由抖动）、「EU-Central」（99.99% 可用率、22ms p95、99.997% 成功率、11/11 边缘节点，含 1 个琥珀色缓存预热日）与「AP-Tokyo」（99.96% 可用率、27ms p95、99.989% 成功率、9/9 边缘节点，含 3 个琥珀色波动日 + 1 个玫瑰红容灾演练）。一律仅用相对时间偏移（「今天」「1天前」…「59天前」）与相对持续时长（「6分钟」「11分钟」）——严禁出现任何公历日期或年份。
  - 在 `src/components/UptimePillBar.tsx` 中于 Bento 内嵌轨道内渲染 60 根雕塑感圆角竖向状态胶囊（390px 手机端与 1440px 桌面端均零水平溢出）。悬停、聚焦或点按任意一天胶囊时平滑抬升并提亮该条，同时在其正上方浮现精密暗色提示卡片（水平方向自动钳制在卡片边界内绝不裁切），展示相对天数偏移、状态圆点/徽章、精确可用率 %、p95 延迟（ms）与单行事件说明。
  - 配备交互式区域标签胶囊（「US-East」「EU-Central」「AP-Tokyo」），内置丝滑滑动高亮指示胶囊，切换后实时同步顶部信标指标、60 天状态条、3 格微指标卡与近期事件日志。
  - 在 Bento 卡片底部内嵌可展开的近期事件日志行：折叠态展示最近一条已恢复事件摘要，点击后平滑手风琴展开（240ms cubic-bezier）呈现该区域 3 条已恢复事件记录，附带严重度圆点、相对时间标记、持续时长徽章与简明根因修复说明。
  - 在 `src/lib/telemetryAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次点击/按键/指针按下解锁）：切换区域时发出轻盈清澈的谐波遥测脉冲音（各区域对应细腻音高差），悬停异常/降级日期胶囊时触发柔和阻尼微滴答（节流 ≥70ms 使连续扫过悦耳克制），展开或收起事件抽屉时发出细腻机械档位轻响。
  - 确保 `BentoSystemStatusBar.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉一键复制导出干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构云平台名称（默认：「矢脉云」）。展示于页面标题与导出 TSX 文件头的虚构基础设施品牌名。
- [STATUS_HEADLINE] — 运行状态主标题（默认：「全部系统运行正常」）。紧邻呼吸翡翠绿信标展示的主健康状态文案。
- [UPTIME_VALUE] — 默认 60 天可用率数值（默认：「99.98%」）。默认 US-East 区域标题栏展示的等宽可用率百分比。
- [SERVICE_LABEL] — 监控服务范围副标（默认：「边缘计算与遥测 API」）。位于运行状态主标题下方的紧凑服务范围说明。
- [INCIDENT_HEADING] — 可展开事件日志标题（默认：「近期事件日志」）。卡片底部可折叠事件历史行的标题文案。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/bento-live-system-status-bar（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

## 设计规范
### 色彩
- 纯黑曜石画布 `#070A10` — 默认 100dvh 均匀纯色舞台画布背景
- 石墨便当主壳 `#0E131D` — 居中主状态遥测卡片外壳与悬浮提示卡底色
- 内嵌便当格 `#131A27` — 60 天胶囊条凹槽面板、微指标便当格与区域分段轨道底色
- 板岩细线边框 `#212B3D` — 锐利 1px 结构便当边框、选中标签环与分隔线
- 冰霜遥测白 `#F1F5F9` — 状态主标题、等宽指标读数与当前区域标签文字（对比度 >15:1）
- 仪表雾岩灰 `#8A96AC` — 服务副标题、60 天坐标轴文案、延迟单位与未选标签（对比度 >6:1）
- 实时翡翠信标 `#10B981` — 脉冲运行状态信标、健康状态 60 天胶囊与实时扩散光环
- 薄荷高光峰 `#34D399` — 悬停健康胶囊提亮发光与可用率高亮徽章
- 降级琥珀信号 `#F59E0B` — 延迟升高日期胶囊与轻微降级状态徽章
- 故障玫瑰信号 `#F43F5E` — 短暂局部波动胶囊高亮与模拟故障告警状态

### 字体排版
- 运行状态标题、区域标签与抽屉标题：Plus Jakarta Sans (OFL)，字重 500/600/700
- 服务范围副标、悬浮提示事件摘要与事件日志正文：Inter (OFL)，字重 400/500/600
- 等宽可用率 %、p95 延迟、相对天数偏移与 TSX 代码：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距规范：全屏 100dvh 居中弹性舞台，将一枚紧凑暗色 Bento 遥测卡片正中置于充裕的 `#070A10` 黑曜石留白之中。桌面端卡片宽 `clamp(500px, 44vw, 592px)`，外内边距 20px，Bento 格间距 12px，内嵌格内边距 14px，可点按钮与标签高度 ≥40px；390×844 手机端宽 `calc(100vw - 24px)`、内边距 14px、0px 水平溢出；右下角控制胶囊严格固定于距边 16px（`bottom-4 right-4`）。
- 圆角规范：Bento 外壳 22px 圆角配 1px 极细边框；内部 Bento 子格（60 天条面板、微指标格、事件抽屉）14px 圆角；悬浮悬停提示卡 12px 圆角；60 根日胶囊、状态信标、区域分段切换器与右下角控制胶囊均为 9999px 全胶囊圆角。
- 动效：发光翡翠绿运行信标：平滑 2.4s 径向脉冲环严格收敛在状态点 20px 半径内（`prefers-reduced-motion` 下定格为柔和常亮光晕）。
- 动效：60 天胶囊悬停与悬浮提示卡：150ms 清脆弹性纵向抬升（`1.0 -> 1.14`）与亮度微晕，同步触发 140ms 平滑定位精密提示卡片。
- 动效：区域标签切换：220ms `cubic-bezier(0.22, 1, 0.36, 1)` 滑动高亮胶囊，跨 US-East、EU-Central 与 AP-Tokyo 平滑更新读数与胶囊状态。
- 动效：可展开事件日志抽屉：240ms 平滑 CSS 网格行手风琴在卡片底部展开，伴随箭头旋转阻尼反馈。
- 动效：减弱动态兼容：遵循 `prefers-reduced-motion: reduce`，停用信标脉冲动画并将过渡切换为干脆的即时淡入淡出。
- 视觉素材：100% 纯代码绘制 Bento 卡片材质、雕塑感 60 天 CSS/SVG 状态胶囊、呼吸翡翠绿信标与 Lucide 矢量图标——零位图图片、外部字体或远程 URL。

## 页面与区块
### [BRAND] — 便当盒实时系统状态栏 (`index.html`)
1. **纯色黑曜石舞台** — 全视口均匀纯色黑曜石画布（`#070A10`），零常驻导航栏、零营销大标题文案、零侧边栏、零页脚、零 VibeFather 署名文字，正中聚焦展示唯一的便当盒实时系统状态栏并保留充裕暗场留白。
   布局：`min-h-[100dvh] w-full bg-[#070A10] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative`。
   动效：静止均匀纯色 `#070A10` 画布，边缘零大范围渐变或外围光晕。
2. **Bento 顶栏、翡翠信标与区域标签切换器** — 居中 `#0E131D` Bento 外壳顶部行，左侧呈现柔和脉冲翡翠绿状态信标及等宽排版的「[STATUS_HEADLINE] · [UPTIME_VALUE]」与下方「[SERVICE_LABEL]」，右侧配备交互式分段区域标签轨（「US-East」「EU-Central」「AP-Tokyo」），点击即切换区域可用率、延迟、60 天健康记录与事件日志，并伴随轻柔 Web Audio 遥测脉冲音。
   布局：`flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3 pb-4 border-b border-[#212B3D]/80`。
   动效：局部 2.4s 翡翠信标脉冲与 220ms 滑动区域高亮胶囊。
3. **60 天交互式状态胶囊条与悬浮延迟提示卡** — 核心内嵌 Bento 面板（`#131A27`）横向排布 60 根雕塑感竖向胶囊条，映射过去 60 天服务健康度（翡翠绿正常、琥珀色延迟升高、玫瑰红短暂波动）。悬停、聚焦或点按任意一根胶囊即点亮抬升，并在其正上方弹出精密悬浮提示卡，展示相对天数偏移（「今天」「4天前」「19天前」——零公历年份）、状态徽章、精确可用率 %、p95 延迟（ms）与单行事件摘要。胶囊下方排布坐标标签（「60 天前」、区域可用率汇总、「今天」），紧接 3 列 Bento 微指标格展示 p95 延迟、请求成功率与在线边缘节点数。
   布局：`mt-4 rounded-[14px] bg-[#131A27] border border-[#212B3D] p-3.5 sm:p-4 relative`；60 根胶囊行 `h-9 gap-[2px] sm:gap-[3px] items-stretch`；3 列 KPI 网格 `mt-3 grid-cols-3 gap-2.5`。
   动效：150ms 悬停胶囊抬升 + 水平防裁切平滑悬浮提示卡显现。
4. **底部可展开近期事件日志行** — 内嵌于卡片底部的 Bento 事件单元，折叠行展示「[INCIDENT_HEADING]」、最近一条已恢复事件摘要胶囊（「边缘缓存重平衡 · 4天前 · 6分钟」）与折叠箭头。点击后在卡片内平滑展开手风琴列表，呈现 3 条该区域已恢复事件，含严重度圆点、相对时间标记、持续时长徽章与简明技术修复说明。
   布局：`mt-3 rounded-[14px] bg-[#131A27] border border-[#212B3D] overflow-hidden`；整行可点击触发按钮 `min-h-[44px] px-3.5 py-2.5`。
   动效：240ms `cubic-bezier(0.22, 1, 0.36, 1)` 手风琴展开与 180deg 箭头旋转。
5. **右下角舞台控制胶囊、模拟弹层与可复制 TSX 代码抽屉（`data-vf-stage-chrome`）** — 严格固定于 `fixed bottom-4 right-4`（距边 16px），外层 `fixed` 容器必须携带精确 HTML 属性 `data-vf-stage-chrome`。默认折叠为一枚极简暗色黑曜石胶囊（高 38px，边框 `#212B3D`，`bg-[#0E131D]/95 backdrop-blur-md`），包含三个触发器：音频静音/开启（Volume2/VolumeX）、「Controls」（SlidersHorizontal）与「Code」（Code2）。点击「Controls」展开紧凑暗色弹层，支持实时模拟运行状态（「正常运行」「延迟波动」「故障告警」）、开关 3 格 KPI 微指标行、一键展开/收起事件日志或重置默认状态；点击「Code」从右侧滑出代码抽屉，展示干净独立、一键可复制的 shadcn/Tailwind + React TypeScript 组件代码（`BentoSystemStatusBar.tsx`）。
   布局：外层包装含 `data-vf-stage-chrome` 且 `fixed bottom-4 right-4 z-30`；Controls 弹层 `fixed bottom-[62px] right-4 w-[292px] max-w-[calc(100vw-24px)]`；Code 抽屉 `fixed inset-y-0 right-0 w-full max-w-[540px] z-50`。
   动效：180ms 弹层缩放淡入与 240ms 右侧代码抽屉滑入，支持 Escape 与点击外部关闭。

## 素材
- icon：通过 npm 安装 `lucide-react`（ISC 协议）提供遥测状态与角落控制栏图标（Activity、CheckCircle2、AlertTriangle、ChevronDown、Globe、Clock、Zap、Volume2、VolumeX、SlidersHorizontal、Code2、Copy、Check、RotateCcw、X）。
- font：在 `src/main.tsx` 中通过 `@fontsource/plus-jakarta-sans`（OFL-1.1）、`@fontsource/inter`（OFL-1.1）与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管字体，零外部字体请求。

## 禁忌事项
- 严禁省略右下角悬浮控制栏外层 `fixed` 容器（`fixed bottom-4 right-4`）上的精确 HTML 属性 `data-vf-stage-chrome`。
- 严禁在居中 Bento 状态卡片之外渲染任何常驻顶部导航栏、页面大标题、营销文案、完整多页状态网站、侧边栏或页面页脚。
- 严禁在 `#070A10` 纯黑曜石舞台边缘绘制全屏径向渐变、外围光晕或彩色暗角；视口外围必须严格保持均匀纯色 `#070A10`。
- 严禁在在线界面中渲染任何「VibeFather」或「Template by VibeFather」署名文字、徽章或链接——本纯净舞台独立组件不渲染 [CREDIT]。
- 严禁在提示卡、坐标轴或事件日志中显示任何公历年份（2024、2025、2026）或绝对日历日期；一律严格使用「今天」「4天前」「60天前」等相对偏移。
- 严禁使用真实云厂商、监控公司或状态页品牌名称。
- 严禁加载外部音频文件、CDN 字体或外部网络请求；遥测脉冲音须纯由手势解锁的 Web Audio API 合成，字体本地打包，Vite 须配置 `base: './'` 与 `build.sourcemap: false`。
- 严禁在 390×844 手机端或 1440×900 桌面端出现水平溢出，严禁让 60 天悬停提示卡被卡片或视口边界裁切。
- 严禁在 `BentoSystemStatusBar.tsx` 或导出的一键复制 TSX 代码中导入任何演示外框组件。

---
— Prompt by VibeFather · https://vibefather.ai/t/bento-live-system-status-bar · CC BY-NC 4.0（非商业用途；商用需 VibeFather Pro 授权）· 申诉移除：https://vibefather.ai/takedown
