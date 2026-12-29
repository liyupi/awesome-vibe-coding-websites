> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 触感双滑块价格区间筛选器

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色暖调典藏亚麻画布（#F7F4EE）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚精密工业质感双滑块价格区间筛选控件：轨道正上方紧密排布 28 根实时分布直方图柱（落入选定最低–最高区间内的柱条平滑点亮，悬停任意柱条即浮现精确价格分桶提示卡）、两枚带放射滚花纹理与磁吸刻度定位的可拖拽机加工触感手柄、默认开启于 [CURRENCY_SYMBOL]120 至 [CURRENCY_SYMBOL]640 并双向实时联动的等宽货币输入胶囊、快捷预算预设胶囊（「入门」「工作室」「旗舰」）、实时匹配商品数量徽章，以及清脆的手势解锁 Web Audio 机械棘轮阻尼滴答音效。静音开关、Controls 参数弹层与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 打造触感精密价格筛选器与交互式区间直方图的设计工程师、电商团队与前端工匠。
- 核心目标：在暖调典藏亚麻舞台中央聚焦呈现一枚传世级触感双滑块价格区间筛选器，让 28 柱实时分布直方图、磁吸刻度机加工手柄、双向联动 `$120–$640` 货币胶囊、快捷预算预设与清脆机械阻尼音效具备物理校准般的即时爽感。
- 整体调性：暖调典藏亚麻、机加工工业极简主义、触感模拟仪表精密感与沉静编排清晰度。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/space-grotesk`（500, 600, 700）、`@fontsource/inter`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500, 600）；零外部 CDN 链接。
  - 采用清晰模块化目录：`src/content.ts`、`src/types/range.ts`、`src/lib/detentAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/DistributionHistogram.tsx`、`src/components/DualThumbTrack.tsx`、`src/components/TactilePriceRange.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台画布严格保持纯均匀实色 `#F7F4EE`，严禁出现覆盖视口边缘的大面积径向渐变、触边纸张噪点贴图或暗角边框！
  - 在 `src/content.ts` 中定义横跨 0 至 1000 的 28 个确定性直方图价格分桶，并提供 3 套可选分布曲线（「匠心钟形」默认、「双峰精品」「入门密集」），每个分桶记录精确件数，使顶部徽章随区间滑动实时汇总展示当前区间内的「[ITEMS_NOUN]」数量。
  - 默认严格打开在标志性初始区间：`min = 120`、`max = 640`（双向同步货币输入胶囊分别显示 `[CURRENCY_SYMBOL]120` 与 `[CURRENCY_SYMBOL]640`，预设栏高亮选中「工作室」），默认磁吸步进 `step = 20`、最小间距 `40`。
  - 在 `src/components/DistributionHistogram.tsx` 中紧贴轨道上方构建 28 根圆角顶竖向直方图柱，与滑轨左右边缘精准对齐。中点落在 `[min, max]` 区间内的柱条平滑点亮为暖窑陶土色（`#C85A32`），区间外的柱条退为柔和典藏砂色（`#DDD5C7`）。悬停、聚焦或点按任意柱条时高亮为 `#E27A53`，并在其正上方浮现水平防裁切的分桶提示卡，显示精确价格段与匹配件数。
  - 在 `src/components/DualThumbTrack.tsx` 中构建凹槽式仪表滑轨（`#EFEAE0`）、暖窑陶土选中区间填充条、轨道底缘精细磁吸刻度线与清晰标尺刻度（`$0`、`$250`、`$500`、`$750`、`$1,000`），配两枚机加工圆形触感手柄（28px–30px 雕塑金属旋钮配 ≥44px 触控热区、微倒角光泽、居中 3 条精密防滑滚花竖棱、指针捕获丝滑拖拽、点击轨道就近跳转、防交叉碰撞保护与完整 ARIA 键盘 `ArrowLeft`/`ArrowRight`/`Home`/`End` 调节）。
  - 内置两枚可编辑双向联动货币输入胶囊（「最低」预填 `120`、「最高」预填 `640` 并带货币符号前缀，采用 JetBrains Mono 等宽数字）及三枚快捷预算预设胶囊：「入门」（`$80–$240`）、「工作室」（`$120–$640`）与「旗舰」（`$480–$960`）。点击预设平滑驱动双滑块滑行至对应区间并点亮当前预设。
  - 在 `src/lib/detentAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次交互手势解锁）：每当手柄滑过磁吸刻度步进时触发清脆真实的机械游标阻尼滴答（带通滤波瞬态脉冲 + 随价位微调音高的短促木质谐振轻响），切换预算预设时触发温润双段棘轮确认音。
  - 确保 `TactilePriceRange.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉一键复制导出干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构工业设计器物商店（默认：「科瓦工坊」）。展示于页面标题与导出 TSX 文件头的虚构设计品牌名。
- [WIDGET_TITLE] — 筛选控件主标题（默认：「价格区间」）。显示在触感价格区间卡片左上角的凝练标题。
- [CATALOG_LABEL] — 当前筛选品类副标（默认：「模块化桌面器物」）。紧贴控件主标题下方的简短品类说明。
- [CURRENCY_SYMBOL] — 货币前缀符号（默认：「$」）。显示在输入框、预设与直方图提示卡中的单一货币符号。
- [ITEMS_NOUN] — 匹配商品计数名词（默认：「件」）。用于顶部实时匹配数量徽章的量词/名词（如「168 件」）。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/tactile-dual-thumb-price-range（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/tactile-dual-thumb-price-range?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
