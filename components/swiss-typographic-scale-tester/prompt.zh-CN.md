> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 瑞士字阶比例检测器

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色瑞士雪花石膏画布（#F5F4F0）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚利落 0–2px 锐角瑞士排版层级检测卡片，配备交互式基础字号滑块（`14px`–`20px`，默认 `16px`）与 4 档模数字阶比例选择器（`1.125 Minor`、`1.250 Major`、`1.333 Fourth`、`1.618 Golden`，默认 `1.250 Major`）、以高对比无衬线瑞士字体纵向排布的实时 Display / H1 / H2 / Body / Caption 样张（配信号朱红 `#E03C28` 等宽像素/rem 徽章与计算行高），以及一枚利落的一键「复制 CSS」按钮，支持导出 `:root` CSS Custom Properties（`--text-display` 至 `--text-caption`）并即时反馈复制成功。Controls 参数弹层（样张字重预设、根 rem 基准 16px/10px、重置比例）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮控制栏内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 检验模数字阶比例并生成 CSS Custom Properties 的设计师、设计系统工程师与注重排版的前端开发者。
- 核心目标：在纯粹的 `#F5F4F0` 瑞士雪花石膏舞台中央呈现一枚锋利纯粹的国际主义排版模数字阶检测器，让拖动 `14px–20px` 基准滑块、切换 `1.125/1.250/1.333/1.618` 比例、检视朱红 px/rem 徽章与一键复制整洁 `:root` CSS 变量皆流畅且极具纯正瑞士网格气质。
- 整体调性：国际主义平面风格纪律、克制极细网格线、锐利 0–2px 建筑感几何轮廓与信号朱红数学清晰度。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/inter (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/inter`（400, 500, 600, 700, 800）与 `@fontsource/ibm-plex-mono`（400, 500, 600）；零外部 CDN 链接。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/typeScale.ts`、`src/lib/scaleMath.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/ScaleControlBar.tsx`、`src/components/SpecimenRow.tsx`、`src/components/SwissTypeScaleCard.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制栏外层容器（含 Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台画布严格保持均匀纯色 `#F5F4F0`，严禁出现触及视口边缘的全屏网格线、噪点覆盖、渐变或暗角。
  - 严格执行瑞士风格 0–2px 建筑锐角规范（`rounded-[2px]` 或 `rounded-none`），贯穿主检测卡、比例按钮、朱红 px/rem 徽章、滑块方块手柄与复制 CSS 按钮——严禁出现圆滚滚的 `rounded-2xl` 气泡式 SaaS 卡片。
  - 在 `src/lib/scaleMath.ts` 中实现确定性模数字阶计算：`baseSize` 取 `[14..20]`（整数步进，默认 `16px`），4 档精确比例分别为 `1.125 Minor`（1.125）、`1.250 Major`（1.25，默认选中）、`1.333 Fourth`（1.333）与 `1.618 Golden`（1.618）。按 `baseSize * Math.pow(ratio, step)` 精确计算 5 级纵向样张：Display（`step +3`，紧字距 `-0.035em`，行高 `1.05`，并在容器宽度内妥善视觉约束以确保即便 `1.618 Golden` + `20px` 也绝不水平溢出）、H1（`step +2`，字距 `-0.025em`，行高 `1.12`）、H2（`step +1`，字距 `-0.015em`，行高 `1.22`）、Body（`step 0`，字距 `0em`，行高 `1.55`）与 Caption（`step -1`，字距 `+0.02em`，行高 `1.45`）。信号朱红 `#E03C28` 徽章内严格显示真实精确数学 `px` 与 `rem` 数值（如 `31.3px / 1.95rem`），并通过利落 `truncate` 或 `overflow-hidden` 兜底容器宽度，保证极端黄金比例下全屏零横向滚动条。
  - 每行样张落位于 1px `#141413`/15 细线分隔的瑞士网格：左栏列出层级标识（`DISPLAY`、`H1`、`H2`、`BODY`、`CAPTION`）、信号朱红 `#E03C28` 矩形 `px / rem` 徽章及紧凑行高/字距参数；右栏实时渲染无衬线样张（Display 呈现「[SAMPLE_HEADLINE]」，H1/H2/Body/Caption 呈现精炼瑞士编排短句），拖动滑块或切换比例时即时更新。
  - 在卡片顶/底栏配置醒目的一键「复制 CSS」锐角按钮（`bg-[#141413] text-[#FAFAF8] hover:bg-[#E03C28]`），点击即将标准 `:root` CSS Custom Properties（`--vf-type-base`、`--vf-type-ratio`、`--text-display`、`--text-h1`、`--text-h2`、`--text-body`、`--text-caption`，含 `rem` 值与 `px` 注释）写入剪贴板，并在 2.2s 内利落切换为带朱红对勾的「已复制 CSS」确认态，旁侧配两行实时 `--text-display` / `--text-h1` 简略预览。
  - 确保 `SwissTypeScaleCard.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉可一键复制干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构瑞士平面设计工作室名（默认：「赫尔维提工坊」）。用于页面标题、卡片眉标与导出 TSX 文件头的虚构瑞士排版实验室名称。
- [CARD_TITLE] — 检测卡主标题（默认：「模数字阶系统」）。位于瑞士检测卡左上角左对齐的无衬线标题。
- [SPEC_CODE] — 网格系统编号（默认：「GRID / RATIO-01」）。简洁等宽瑞士规格标识（严禁公历年份）。
- [SAMPLE_HEADLINE] — Display 级样张短语（默认：「形式追随网格」）。展示在最高 Display 字阶的 3–6 字精炼无衬线标题。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/swiss-typographic-scale-tester（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

## 设计规范
### 色彩
- 瑞士雪花石膏 `#F5F4F0` — 默认 100dvh 均匀纯色画廊舞台画布
- 制图纸纯白 `#FDFCF9` — 锐角瑞士检测卡片外壳与角落控制栏底面
- 哑光网格浅槽 `#ECEAE3` — 分段模数比例选择器托盘与滑块凹轨底色
- 建筑纯墨黑 `#141413` — 全部样张字体、卡片主标题、选中比例键与复制 CSS 主按钮（对比度 >16:1）
- 石墨规格灰 `#57554F` — 行高参数、比例说明与未选中比例按钮（对比度 >6.5:1）
- 极细标尺线 `#D4D1C7` — 1px 瑞士建筑网格外框与样张水平分隔线
- 信号朱红 `#E03C28` — 标志性瑞士 `px/rem` 徽章、滑块填充与手柄、选中刻度及按钮悬停强调色
- 朱红浅纸晕 `#FCEAE7` — 高对比朱红 `px/rem` 矩形徽章柔和底衬色

### 字体排版
- 卡片标题、模数比例标签与全部实时无衬线样张（Display/H1/H2/Body/Caption）：Inter (OFL)，字重 400/500/600/700/800
- 朱红 px/rem 徽章、比例数值（1.125-1.618）、CSS Custom Properties 与 TSX 代码：IBM Plex Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距规范：全屏 100dvh 居中弹性画廊舞台，将一枚锐角瑞士排版层级检测卡片正中置于充裕 `#F5F4F0` 雪花石膏留白中。桌面端卡片宽 `clamp(620px, 56vw, 760px)`，严格 0–2px 建筑边框，内边距 24px，上方双栏控制条（`14px–20px` 基础字号滑块 + 4 档模数比例按钮），下方 5 行极细线分隔样张（168px 左规格栏 + 自适应右样张栏）及底部一键复制 CSS 变量操作栏（按钮高 ≥44px）；390×844 手机端宽 `calc(100vw - 24px)`，每行规格徽章叠置于样张上方且 0px 水平溢出；右下角控制栏严格固定于距边 16px（`bottom-4 right-4`）。
- 圆角规范：严格遵循国际主义平面风格 0px–2px 锐利建筑转角，涵盖卡片外壳（2px）、比例选择按钮（2px）、朱红 px/rem 徽章（2px）、方形滑块手柄（0px）、复制 CSS 按钮（2px）与角落控制栏（2px）。
- 动效：实时字阶重算：拖动 `14px–20px` 基础字号滑块时，各级样张字号、行高与信号朱红 px/rem 读数顺滑零抖动同步更新。
- 动效：比例档位切换：在 `1.125 Minor`、`1.250 Major`、`1.333 Fourth` 与 `1.618 Golden` 间切换时，样张字号以 180ms `cubic-bezier(0.2, 0, 0, 1)` 建筑级干脆节奏过渡。
- 动效：复制 CSS 确认反馈：点击复制 CSS 利落翻转为朱红强调的「已复制 :root CSS」确认态并维持 2.2s。
- 动效：减弱动态兼容：遵循 `prefers-reduced-motion: reduce`，比例切换瞬时生效无过渡延迟。
- 视觉素材：100% 纯代码瑞士排版网格、极细标尺线、实时数学字阶样张与 Lucide 矢量图标——零外部图片或 CDN 请求。

## 页面与区块
### [BRAND] — 瑞士字阶比例检测器 (`index.html`)
1. **瑞士雪花石膏纯净舞台** — 全视口均匀纯色瑞士雪花石膏画布（`#F5F4F0`），零常驻导航栏、零营销首屏文案、零侧边栏、零页脚、零 VibeFather 署名文字，正中聚焦呈现锐角瑞士字阶比例检测器并保留充裕画廊留白。
   布局：`min-h-[100dvh] w-full bg-[#F5F4F0] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative`。
   动效：静止均匀纯色 `#F5F4F0` 雪花石膏舞台，边缘零网格线或暗角。
2. **瑞士网格顶栏与模数比例控制条** — `#FDFCF9` 卡片顶部锐边控制带。首行左对齐排布「[CARD_TITLE]」与「[BRAND] / [SPEC_CODE]」，右侧展示实时公式标签（如 `16px × 1.250ⁿ`）。其下为工整双栏工作条：左侧为交互式「基础字号」滑块（`14px`–`20px`）配朱红等宽当前字号读数（`16px`）；右侧为 4 枚锐角模数比例按钮（`1.125 Minor`、`1.250 Major`、`1.333 Fourth`、`1.618 Golden`）。
   布局：`pb-5 border-b border-[#141413]/20 flex flex-col gap-4`。
   动效：滑块 1:1 即时反馈，比例按钮 140ms 干脆反色激活。
3. **Display 至 Caption 纵向实时样张矩阵** — 以 1px `#D4D1C7` 细线分隔的 5 行建筑感样张：Display（`step +3`）、H1（`step +2`）、H2（`step +1`）、Body（`step 0`）、Caption（`step -1`）。每行左侧为结构化规格栏——加粗层级名、标志性信号朱红 `#E03C28` 矩形 `px / rem` 徽章（如 `31.3px · 1.95rem`）与精简行高读数；右侧左对齐呈现实时无衬线样张（Display 渲染「[SAMPLE_HEADLINE]」，其余层级渲染克制凝练的瑞士排版样句）。
   布局：`divide-y divide-[#D4D1C7] w-full overflow-hidden`。
   动效：切换模数比例预设时以 180ms 精准字号过渡。
4. **一键复制 CSS Custom Properties 底栏** — 卡片底部克制规格栏，左侧展示精简等宽 `:root` 变量实时预览（`--text-display: 1.953rem; --text-h1: 1.563rem; ...`），右侧配醒目锐角「复制 CSS 变量」主按钮（点击切换为朱红对勾「已复制 CSS」）及轻巧重置按钮。
   布局：`pt-4 mt-2 border-t border-[#141413]/20 flex items-center justify-between gap-3 flex-wrap`。
   动效：140ms 干脆黑墨转朱红悬停切换与即时复制成功状态反馈。
5. **右下角舞台控制栏、参数弹层与可复制 TSX 抽屉（`data-vf-stage-chrome`）** — 严格固定于 `fixed bottom-4 right-4`（距边 16px），外层 `fixed` 容器必须携带精确 HTML 属性 `data-vf-stage-chrome`。默认折叠为一枚锐利 2px 瑞士控制条（高 38px，`border-[#141413]/20`，`bg-[#FDFCF9]/95`），包含两个利落触发器：「Controls」（SlidersHorizontal）与「Code」（Code2）。点击「Controls」展开锐角参数弹层，支持切换样张字重（「粗体 700」/「中等 500」）、rem 根基准（「16px」/「10px」）与「重置比例」；点击「Code」从右侧滑出代码抽屉，展示干净独立、一键可复制的 shadcn/Tailwind + React TypeScript 组件代码（`SwissTypeScaleCard.tsx`）。
   布局：外层包装含 `data-vf-stage-chrome` 且 `fixed bottom-4 right-4 z-30`；Controls 弹层 `fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]`；Code 抽屉 `fixed inset-y-0 right-0 w-full max-w-[540px] z-50`。
   动效：160ms 利落弹层显现与 220ms 代码抽屉滑出，支持 Escape 与点击外部关闭。

## 素材
- icon：通过 npm 安装 `lucide-react`（ISC 协议）提供复制 CSS、确认对勾、重置与角落控制栏图标（Copy、Check、RotateCcw、SlidersHorizontal、Code2、X）。
- font：在 `src/main.tsx` 中通过 `@fontsource/inter`（OFL-1.1）与 `@fontsource/ibm-plex-mono`（OFL-1.1）自托管字体，零外部字体请求。

## 禁忌事项
- 严禁省略右下角悬浮控制栏外层 `fixed` 容器（`fixed bottom-4 right-4`）上的精确 HTML 属性 `data-vf-stage-chrome`。
- 严禁在居中瑞士字阶比例检测器卡片之外渲染任何常驻顶部导航栏、营销首屏文案、侧边栏或页面页脚。
- 严禁在 `#F5F4F0` 瑞士雪花石膏画布边缘绘制触边网格线、噪点边框或暗角渐变；外层视口必须严格保持均匀纯色 `#F5F4F0`。
- 严禁在此瑞士组件上使用圆润胶囊或 `rounded-2xl` 风格；全组件严格执行 0px–2px 锐利建筑转角。
- 严禁在在线界面中渲染任何「VibeFather」或「Template by VibeFather」署名文字、徽章或链接——本纯净舞台独立组件不渲染 [CREDIT]。
- 严禁在样张文案或元信息中显示任何公历年份（如 2024、2025、2026）或日期。
- 严禁 `1.618 Golden` 搭配 `20px` 基础字号在 1440×900 桌面端或 390×844 手机端引发水平溢出或错乱断行（须妥善裁切/约束超大 Display 样张宽度，同时确保数学 px/rem 徽章读数绝对精确）。
- 严禁加载外部字体、图片或 CDN 脚本；所有字体须本地自托管，Vite 须配置 `base: './'` 与 `build.sourcemap: false`。
- 严禁在 `SwissTypeScaleCard.tsx` 或导出的一键复制 TSX 代码中导入任何演示外框组件。

---
— Prompt by VibeFather · https://vibefather.ai/t/swiss-typographic-scale-tester · CC BY-NC 4.0（非商业用途；商用需 VibeFather Pro 授权）· 申诉移除：https://vibefather.ai/takedown
