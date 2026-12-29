> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 交互式步骤时间轴卡片

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色暖调典藏纸张画布（#F6F3EC）之上，全屏零常驻页头、零导航栏、零营销首屏文案、零侧边栏与零页脚。舞台中央呈现一枚典藏级编排感工艺订单里程碑追踪卡片，标题为「[DOSSIER_TITLE]」（「[BRAND] · [ORDER_CODE]」），落于棉纸象牙账簿底面（#FCFBF7），纵向串联 5 个可交互工艺阶段（「Specification」「Material Cut」「Kiln Firing」「Quality Check」「Dispatched」），由一条连续动画碳黑墨线进度轴（#1F1B18 与暖赤陶 #B8533A）精准贯穿。首屏默认停驻于第 3 阶段（「Kiln Firing」激活并展开，前两阶段已盖印完成，后两阶段排队待办），一目了然展示全部视觉状态。点击任意里程碑节点即可平滑展开或收起其工坊详细笔记与等宽质检遥测胶囊（严禁出现公历年份，仅展示相对耗时、批次编号与窑炉参数）。卡片底部内置可交互的「[ADVANCE_LABEL]」演示主按钮，点击后墨线进度轴顺滑向下延伸，以弹簧过冲节奏在新完成的节点上盖印清晰对勾徽记、自动展开下一阶段详情，并奏响清脆手势解锁 Web Audio 机械棘轮提示音（全部 5 阶段派发完成后切为「重播周期」按钮）。静音开关、Controls 参数弹层（直跳 1–5 阶段、展开全部备注开关、重置至第 3 阶段）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 打造编排感交互式时间轴的定制电商品牌工作室、设计驱动型 SaaS 团队、高端订单追踪体验与前端工程师。
- 核心目标：在纯粹的 #F6F3EC 暖调典藏纸张舞台中央呈现一枚隽永的编排步骤时间轴卡片，让点开里程碑查阅工艺遥测、推进动画墨线进度轴与触发盖章式推进交互都从容克制、宛若手工精装。
- 整体调性：暖调典藏纸张编排美学、精密活版细线排版、赤陶火漆墨色点缀与清脆机械克制触感。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/cormorant-garamond`（500, 600, 700）、`@fontsource/inter`（400, 500, 600）与 `@fontsource/ibm-plex-mono`（400, 500, 600）；零外部 CDN 链接。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/timeline.ts`、`src/lib/mechanicalAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/TimelineStageRow.tsx`、`src/components/StepTimelineCard.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx` 与 `src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台视口严格保持均匀纯色 #F6F3EC 暖调典藏纸张，严禁出现触及视口边缘的边框、噪点画框或暗角。
  - 在 `src/content.ts` 中定义 5 阶段详实工艺订单数据（严禁公历年份或绝对日期，仅使用相对耗时、批次编号、窑温指标与虚构质检员代号）：（1）「Specification」（工艺说明：釉面配方与壁厚 CAD 锁定至 ±0.4 mm 公差；遥测：SPEC #04A、耗时 42m、质检 E. Holm）；（2）「Material Cut」（工艺说明：粗陶泥料揉练真空除泡，并于雪松转盘手工修坯；遥测：泥料 2.4 kg、耗时 2h 15m、质检 T. Vance）；（3）「Kiln Firing」（首屏默认激活阶段——工艺说明：主还原烧成稳定维持峰值保温，随后缓慢退火；遥测：峰值 1,240°C、保温 18h、3 号窑位 · M. Lind）；（4）「Quality Check」（工艺说明：声学叩击共振测试、微裂光学扫描与足圈精磨；遥测：公差 ±0.3 mm、预计 50m、质检台 · S. Patel）；（5）「Dispatched」（工艺说明：瓦楞亚麻套包覆，封缄蜡印档案并交接区域专运；遥测：木箱 #KM-408、保价直运、2 号站台 · A. Sato）。
  - 沿 5 枚圆形阶段节点的精确几何中心渲染连续纵向进度轨：底轨为雅致暖灰 #E2DACB，前景为平滑高度过渡的碳黑墨线 #1F1B18（`transition: height 420ms cubic-bezier(0.22, 1, 0.36, 1)`），由节点 1 流畅延伸至当前激活或最终完成节点圆心；通过分段弹性/栅格连线架构确保无论任意阶段手风琴展开或收起，墨线始终严丝合缝零偏移。
  - 令全部 5 行里程碑皆可点击（语义化 `button` 配 `aria-expanded`），以平滑 CSS `grid-template-rows`（`0fr` -> `1fr`，240ms）展开/收起工艺笔记与等宽质检胶囊，零高度跳变。默认激活并展开第 3 阶段「Kiln Firing」（`currentStageIndex = 2`、`expandedStageIndex = 2`）。
  - 雕琢完成节点的盖章对勾动效：点击「[ADVANCE_LABEL]」后，当前节点立即以触感弹簧过冲（360ms `scale 1.3 -> 0.94 -> 1.0`）盖印为实心碳墨或赤陶对勾徽章，同时下方连接墨线顺滑注满并自动展开下一阶段详情。当第 5 阶段「Dispatched」完成后（`completedAll = true`），呈现沉稳鼠尾草绿「全部 5 阶段已核验」徽章并将按钮切换为「重播周期」（只要 `currentStageIndex !== 2 || completedAll`，旁侧常驻轻巧重置图标按钮）。
  - 在 `src/lib/mechanicalAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次交互手势解锁）：展开或收起里程碑行时触发清脆轻微的机械擒纵嘀嗒声（2400Hz 14ms 带通点击），点击推进阶段触发质感双段盖章声（柔和 160Hz 印章落墨闷响接轻盈 880Hz 黄铜铃微鸣），全部 5 阶段完成时奏响温润三和弦提示音。
  - 确保 `StepTimelineCard.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉可一键复制干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构工艺工坊品牌名（默认：「泥火器物」）。用于页面标题、眉标与导出 TSX 文件头的虚构陶瓷或手作工坊名。
- [DOSSIER_TITLE] — 里程碑卡片主标题（默认：「器物窑烧工艺档案」）。卡片顶部雅致 Cormorant Garamond 衬线主标。
- [ORDER_CODE] — 典藏订单参考编号（默认：「ORDER #KM-408 · BATCH 14」）。位于标题上方的紧凑等宽批次代码（严禁公历年份）。
- [ADVANCE_LABEL] — 推进演示主按钮文案（默认：「推进下一阶段」）。卡片底栏用于盖印并推进里程碑的核心交互按钮文字。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/interactive-step-timeline-card（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/interactive-step-timeline-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
