> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 交互式可排序数据表格

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色深黑曜石画布（#080B10）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚利落的深色 Bento 开发者部署与遥测数据表格卡片：包含 6 行逼真的虚构云服务数据、可点击的列排序表头（驱动丝滑 FLIP 行重排动画）、带实时计数的分段状态筛选胶囊（「全部」「健康」「灰度」「降级」）、行内实时搜索框，以及支持多选复选框（含表头三态全选）并在勾选后平滑弹出的悬浮批量操作栏（「重启」「导出 CSV」「清空」），配以清脆的手势解锁 Web Audio 点击滴答音效。静音开关、Controls 参数弹层（行密度「舒适/紧凑」、快捷预选演示行、重置）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 打造高密度深色数据表格、丝滑排序与批量工作流的前端工程师、开发者工具创始人与产品设计师。
- 核心目标：在纯粹的 `#080B10` 黑曜石舞台中央交付一枚利落精准的深色部署遥测表格，使可点击 FLIP 行重排排序、分段状态筛选、实时搜索、多选复选框搭配悬浮批量操作栏及清脆微点击音效具备旗舰级可观测性控制台的工程质感。
- 整体调性：深黑曜石工程精密感、深色 Bento 结构清晰度、等宽数据排版纪律与克制触感工艺。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/space-grotesk`（500, 600, 700）、`@fontsource/inter`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500, 600）；零外部 CDN 链接。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/telemetry.ts`、`src/lib/tableAudio.ts`、`src/lib/exportCsv.ts`、`src/lib/exportTsx.ts`、`src/hooks/useFlipReorder.ts`、`src/hooks/useReducedMotion.ts`、`src/components/StatusPill.tsx`、`src/components/BulkActionBar.tsx`、`src/components/SortableTelemetryTable.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台画布严格保持纯均匀实色 `#080B10`，严禁出现覆盖视口边缘的大面积径向渐变、触边星云辉光或暗角边框！
  - 在 `src/content.ts` 中为 [BRAND] 配置 6 行逼真的虚构开发者服务数据（全程严禁任何公历年份或日期）：(1) `edge-router-eu`（fra-02，健康，v4.18.2，14 ms，99.99%，18420 req/s）、(2) `auth-token-mesh`（iad-01，健康，v3.11.0，22 ms，99.98%，12650 req/s）、(3) `vector-index-shard`（sjc-04，灰度，v5.2.0-rc3，46 ms，99.91%，7410 req/s）、(4) `billing-ledger-api`（lhr-01，健康，v2.29.4，29 ms，99.99%，5280 req/s）、(5) `webhook-fanout-bus`（nrt-03，降级，v3.8.1，138 ms，98.64%，3920 req/s）以及 (6) `media-transcode-gpu`（ord-02，灰度，v1.14.0-beta，64 ms，99.85%，2140 req/s）。
  - 默认初始状态：状态筛选为「全部」，默认按 P95 延迟升序排序（立即高亮当前排序列表头），无搜索关键词，且初始不预选行以呈现干净沉静的默认表格并在顶栏给出轻巧提示，点击任意行复选框即顺滑弹出悬浮批量操作栏。
  - 在 `src/hooks/useFlipReorder.ts` 中实现真实 FLIP 行重排动画：在排序或筛选提交前捕获每个可见行的垂直边界位置，在 `useLayoutEffect` 中施加反向 `translateY(deltaY)` 并在 260ms `cubic-bezier(0.22, 1, 0.36, 1)` 内平滑过渡回 `translateY(0)`，使按服务名、状态、P95 延迟、可用率或吞吐量排序时各行肉眼可见地丝滑滑行落位（在 `prefers-reduced-motion` 下退化为即时切换）。
  - 在卡片工具栏内排布分段状态筛选胶囊（「全部」「健康」「灰度」「降级」），每枚均展示实时计数角标（6、3、2、1）与语义状态圆点，右侧搭配紧凑实时搜索框（占位符「[SEARCH_PLACEHOLDER]」，配放大镜图标与一键清空 X 按钮）。
  - 构建自定义无障碍复选框，清晰区分选中对勾与表头半选短横状态。当 `selectedIds.size > 0` 时，在表格卡片底缘居中平滑浮现 `src/components/BulkActionBar.tsx` 悬浮黑曜石玻璃操作栏：左侧展示「已选 <N> 项」，右侧提供「重启」按钮（触发 1.1s 模拟滚动重启脉冲，选中行短暂显现青色「重启中…」徽章并在完成后轻微优化延迟读数配行内确认提示）、「导出 CSV」按钮（客户端真实生成并下载名为 `[EXPORT_FILENAME]` 的所选行 CSV 文件，不含日期）与「清空」按钮。
  - 在 JetBrains Mono 等宽 P95 延迟毫秒读数旁呈现比例微柱条（≤35ms 翠绿、36–80ms 琥珀、>80ms 珊瑚红），一眼即可洞察延迟分布。
  - 确保 390×844 手机端响应优雅：视口零水平溢出；工具栏筛选胶囊与搜索框自然换行堆叠，表格外框支持内部顺畅横向滚动（或在窄屏优雅隐藏次要列同时保留复选框、服务名、状态、延迟与可用率清晰可点）。
  - 在 `src/lib/tableAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次交互手势解锁）：合成利落机械微点击音效（列排序 10ms 高通脉冲 + 1150Hz 细腻金属轻鸣、状态筛选切换 820Hz 清脆阻尼、复选框勾选 680Hz/920Hz 双音滴答与取消勾选 520Hz 收音、重启/导出 CSV 轻柔双音确认和弦）。
  - 确保 `SortableTelemetryTable.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉一键复制导出干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构云基础设施品牌（默认：「隼翼运维」）。用于页面标题与导出 TSX 文件头的虚构开发者云平台名。
- [TABLE_TITLE] — 遥测表格主标题（默认：「生产环境服务」）。显示在深色 Bento 遥测表格卡片左上角的主标题。
- [CLUSTER_BADGE] — 集群环境标识胶囊（默认：「global-edge-mesh」）。紧邻表格主标题展示的紧凑等宽环境标签。
- [SEARCH_PLACEHOLDER] — 实时搜索框占位符（默认：「搜索服务名、区域或版本…」）。工具栏搜索输入框内的占位提示文案。
- [EXPORT_FILENAME] — CSV 导出文件名（默认：「kestrel-ops-telemetry.csv」）。点击悬浮批量操作栏「导出 CSV」时下载的文件名。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/interactive-sortable-data-table（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/interactive-sortable-data-table?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
