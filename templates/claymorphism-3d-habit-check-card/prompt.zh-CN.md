> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 黏土软塑习惯打卡卡片

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色柔暖奶油白画布（#FBF6F0）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚丰盈哑光 3D 黏土软塑每日习惯打卡卡片：采用 32px 大圆角与地道多层黏土光影（柔和外扩散浮雕投影 + 左上通透内高光 + 右下温润内阴影），内置 5 条 Q 弹可捏的黏土习惯切换行（「晨间散步」「深度速写」「饮水 2L」「阅读 20 页」「睡前拉伸」，初始加载默认完成 3/5），顶栏配一枚动态圆形 3D 黏土进度环，流畅呈现从 3/5 到 5/5 的进度推进，并在达成 5/5 时触发欢快弹性庆祝回弹与克制柔和马卡龙圆点礼花，配合指针按压软糯形变物理与温暖五声音阶马林巴 Web Audio 音效。静音开关、Controls 参数弹层（黏土卡片色调、软弹手感预设、重置为 3/5）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：为消费级 Web 与移动应用打造愉悦触感 3D 黏土软塑卡片与习惯打卡微件的产品设计师、独立开发者与前端工程师。
- 核心目标：在纯粹的 `#FBF6F0` 柔暖奶油画布中央交付一枚令人爱不释手的哑光 3D 黏土习惯打卡卡片，每次点击都如轻捏软陶般回弹并平滑驱动 3D 完成度圆环，集齐 5/5 即刻绽放弹性庆祝与温暖马林巴和弦。
- 整体调性：丰盈哑光 3D 软陶黏土、柔和马卡龙愉悦感、Q 弹弹簧趣味性与清晰易读对比度。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/nunito (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/nunito`（600, 700, 800）、`@fontsource/plus-jakarta-sans`（500, 600, 700）与 `@fontsource/jetbrains-mono`（500）；零外部 CDN 链接。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/habit.ts`、`src/lib/marimbaAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/ClayProgressRing.tsx`、`src/components/ClayHabitRow.tsx`、`src/components/ClayHabitCheckCard.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx` 与 `src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台画布严格保持纯均匀实色 `#FBF6F0`，严禁出现覆盖视口边缘的大面积渐变、漂浮背景色块或暗角。
  - 为 32px 圆角主卡片（`#FFFBF6`）精雕地道哑光 3D 黏土投影：多层柔和暖调外投影（`0 24px 48px -12px rgba(154,118,92,0.22), 0 8px 18px -6px rgba(154,118,92,0.12)`）+ 左上内高光（`inset 6px 6px 14px rgba(255,255,255,0.92)`）+ 右下暖调内阴影（`inset -8px -10px 18px rgba(212,186,162,0.42)`），并为每条 22px 圆角习惯行、图标软垫与圆形勾选键配置等比例黏土浮雕阴影。
  - 在 `src/content.ts` 中配置 5 条每日习惯（初始加载默认已完成 3/5）：（1）「晨间散步」（户外慢走 20 分钟，薄荷绿 `#86DFB2`，默认勾选）、（2）「深度速写」（专注创作 45 分钟，珊瑚蜜桃 `#FF9F89`，默认勾选）、（3）「饮水 2L」（全天 8 杯温水，晴空蓝 `#8EC5FC`，默认勾选）、（4）「阅读 20 页」（静心翻阅一章，柔薰衣草 `#C4B5FD`，默认未勾）与（5）「睡前拉伸」（舒展放松 15 分钟，奶油杏黄 `#FCD34D`，默认未勾）。全程零公历年份或日期。
  - 在 `src/components/ClayHabitRow.tsx` 中实现软糯按压形变物理：指针按下时轻柔压扁（`scale(0.975, 0.955)` 且内阴影微深），抬起时以弹性曲线 `cubic-bezier(0.34, 1.56, 0.64, 1)` 欢快回弹；已勾选行透出柔和马卡龙黏土浅晕，配鼓起 3D 勾选徽章与利落完成态删除线。
  - 在 `src/components/ClayProgressRing.tsx` 中构建卡片顶栏 84px 哑光 3D 圆形黏土进度表：内凹黏土槽底、圆润加粗 SVG 进度弧在 0/5 至 5/5 间丝滑过渡、正中醒目 Nunito 等宽数字比例（「3/5」），在达成 5/5 的瞬间触发欢快过冲弹性跳动与 8 枚柔和马卡龙黏土小圆点在顶栏边界内轻盈绽放。
  - 在卡片底栏内置紧凑状态与操作带：左侧实时展示剩余进度（「还差 2 项圆满」->「[COMPLETION_BADGE]」），右侧在状态变动后呈现小巧软塑「重置 3/5」微按钮，方便反复体验 3/5 → 5/5 庆祝动效。
  - 在 `src/lib/marimbaAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次交互手势解锁）：勾选习惯时奏出温暖木质马林巴单音（正弦基音 + 柔和 4 倍泛音起振，260ms 暖调衰减），按行序沿 C 大调五声音阶（C5、D5、E5、G5、A5）轻快上行；取消勾选时发出温润低沉微啵声；集齐 5/5 时奏响清甜愉悦的 C5-E5-G5-C6 马林巴分解和弦。
  - 确保 `ClayHabitCheckCard.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉一键导出干净独立且具备完整键盘无障碍支持的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构健康生活应用名（默认：「卵石拾光」）。用于页面标题与导出 TSX 文件头的虚构亲和品牌名。
- [CARD_TITLE] — 习惯卡片主标题（默认：「每日轻仪式」）。展示在黏土卡片左上角的圆润展示主标题。
- [CARD_SUBTITLE] — 习惯卡片副标题（默认：「轻按每块软陶卡片，点亮今日节奏」）。紧贴主标题下方的简短鼓励副标题。
- [COMPLETION_BADGE] — 5/5 全部完成庆祝文案（默认：「今日 5 项全部达成！」）。当 5 条习惯全部勾选时展示的欢快状态标签。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/claymorphism-3d-habit-check-card（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

## 设计规范
### 色彩
- 柔暖奶油白 `#FBF6F0` — 默认 100dvh 均匀纯色画廊舞台画布
- 哑光瓷陶壳 `#FFFBF6` — 居中 32px 软塑 3D 黏土卡片表面与角落控制胶囊
- 杏仁黏土块 `#F7EFE6` — 未勾选软塑习惯行底色与进度环内凹槽底
- 浓缩可可墨 `#2E241F` — 卡片主标题、习惯名称与 3/5 圆形计数文字（对比度 >12:1）
- 暖栗子副墨 `#756256` — 习惯时长提示、副标题与底栏计数（对比度 >5.2:1）
- 薄荷软陶绿 `#7ED9A8` — 「晨间散步」激活黏土徽章、进度环主色与 5/5 完成微光
- 珊瑚蜜桃黏土 `#FF9F89` — 「深度速写」激活黏土徽章与暖色礼花点缀
- 晴空蓝黏土 `#8EC5FC` — 「饮水 2L」激活黏土徽章与柔和触感高光
- 柔薰衣草黏土 `#C4B5FD` — 「阅读 20 页」激活黏土徽章与庆祝圆点缀色
- 奶油杏黄黏土 `#FCD34D` — 「睡前拉伸」激活黏土徽章与愉悦满格星点

### 字体排版
- 卡片主标题、3/5 完成度数字与庆祝徽章：Nunito (OFL)，字重 600/700/800
- 习惯行标题、时长提示与 Controls 界面：Plus Jakarta Sans (OFL)，字重 500/600/700
- 完成百分比读数与 TSX 代码片段：JetBrains Mono (OFL)，字重 500

### 布局与动效
- 间距规范：全屏 100dvh 居中弹性画廊舞台，将一枚丰盈 3D 黏土习惯卡片正中置于充裕的 `#FBF6F0` 柔暖奶油留白之中。桌面端卡片宽 `clamp(410px, 37vw, 480px)`，内边距 28px，5 条软塑习惯行垂直间距 12px、行内边距 14px、每行触控高度 ≥54px，顶栏内置 84px 圆形黏土进度环；390×844 手机端宽 `calc(100vw - 24px)`、内边距 20px、0px 水平溢出；右下角控制胶囊固定于距边 16px（`bottom-4 right-4`）。
- 圆角规范：外层哑光黏土卡片 32px 大圆角；软塑习惯行 22px 圆角；马卡龙图标软垫 16px 圆角；圆形进度槽、勾选圆钮、庆祝徽章与右下角控制胶囊均为 9999px 全圆角。
- 动效：按压软糯形变物理：指针按下 90ms 柔和压扁至 `scale(0.975, 0.955)`，松开后以 340ms `cubic-bezier(0.34, 1.56, 0.64, 1)` 弹性回弹。
- 动效：圆形黏土进度环：420ms `cubic-bezier(0.34, 1.56, 0.64, 1)` SVG `stroke-dashoffset` 顺滑推进，配数字比例更新与轻柔回弹。
- 动效：5/5 庆祝弹性跳动：集齐 5 项触发 560ms 圆环过冲弹跳，同步 8 枚马卡龙黏土圆点在顶栏内柔和散开淡出。
- 动效：减弱动态兼容：遵循 `prefers-reduced-motion: reduce`，关闭弹跳与圆点礼花，转为干净即时的勾选与进度环更新。
- 视觉素材：100% 纯代码多层 CSS 3D 黏土浮雕光影、圆润 SVG 进度弧与微粒圆点及 Lucide 矢量图标——零位图或外部 URL。

## 页面与区块
### [BRAND] — 3D 黏土软塑习惯打卡卡片 (`index.html`)
1. **柔暖奶油白舞台** — 全视口均匀纯色柔暖奶油白画布（`#FBF6F0`），零常驻导航栏、零营销首屏文案、零侧边栏、零页脚、零 VibeFather 署名文字，正中呈现唯一的丰盈 3D 黏土习惯打卡卡片并保留充裕画廊留白。
   布局：`min-h-[100dvh] w-full bg-[#FBF6F0] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative`。
   动效：静止均匀纯色 `#FBF6F0` 舞台，边缘零渐变或背景色块。
2. **卡片顶栏与圆形 3D 黏土进度环** — 32px 软塑哑光黏土卡片顶区。左侧排布粗体 Nunito 标题「[CARD_TITLE]」、暖栗色副标题「[CARD_SUBTITLE]」以及动态状态胶囊（「已完成 60%」->「[COMPLETION_BADGE]」）；右侧内置 84px 圆形 3D 黏土进度环，带内凹槽、圆润马卡龙进度弧、居中「3/5」计数及 5/5 庆祝弹跳与软陶礼花点。
   布局：`flex items-center justify-between gap-4 pb-5`。
   动效：420ms 弹性进度弧推进与 5/5 时刻 560ms 庆祝弹跳和圆点礼花。
3. **五条 Q 弹 3D 黏土习惯切换行** — 纵向排列 5 条丰盈 22px 圆角软塑黏土行，初始默认前 3 项已勾选（3/5）：「晨间散步」（户外 20 分钟，薄荷绿）、「深度速写」（专注 45 分钟，珊瑚蜜桃）、「饮水 2L」（8 杯水，晴空蓝）、「阅读 20 页」（静心一章，柔薰衣草）与「睡前拉伸」（放松 15 分钟，奶油杏黄）。每行由 3D 柔和图标软垫、清晰标题、轻盈频率提示与右侧鼓起圆形黏土勾选键组成。
   布局：`flex flex-col gap-3`。
   动效：90ms 按压软糯压缩 + 340ms 弹性回弹与五声音阶马林巴 Web Audio 音效。
4. **紧凑黏土卡片底栏操作带** — 卡片底部柔和分区，左侧展示剩余进度提示（「再完成 2 项即可满格」->「[COMPLETION_BADGE]」），右侧提供小巧软塑「重置 3/5」微按钮，便于访客随时重播 5/5 庆祝动效。
   布局：`mt-5 pt-4 border-t border-[#EFE5DA] flex items-center justify-between gap-3`。
   动效：180ms 柔润色彩过渡与按压回弹反馈。
5. **右下角舞台控制胶囊、参数弹层与可复制 TSX 抽屉（`data-vf-stage-chrome`）** — 严格固定于 `fixed bottom-4 right-4`（距边 16px），外层 `fixed` 容器必须携带精确 HTML 属性 `data-vf-stage-chrome`。默认折叠为一枚柔润哑光黏土胶囊（高 40px，`bg-[#FFFBF6]` 配立体高光与阴影），含三个触发器：马林巴音效静音/开启（Volume2/VolumeX）、「Controls」（SlidersHorizontal）与「Code」（Code2）。点击「Controls」展开软塑参数弹层，支持切换卡片黏土色调（「暖调奶油」「淡粉陶釉」「薄荷云朵」）、按压回弹手感（「温润」「超 Q 弹」）及「重置 3/5」；点击「Code」从右侧滑出代码抽屉，展示干净独立、一键可复制的 shadcn/Tailwind + React TypeScript 组件代码（`ClayHabitCheckCard.tsx`）。
   布局：外层包装含 `data-vf-stage-chrome` 且 `fixed bottom-4 right-4 z-30`；Controls 弹层 `fixed bottom-[64px] right-4 w-[296px] max-w-[calc(100vw-24px)]`；Code 抽屉 `fixed inset-y-0 right-0 w-full max-w-[540px] z-50`。
   动效：200ms 弹性弹层显现与 240ms 右侧代码抽屉滑入，支持 Escape 与点击外部关闭。

## 素材
- icon：通过 npm 安装 `lucide-react`（ISC 协议）提供 5 项习惯图标与角落控制栏图标（Footprints、PenTool、Droplets、BookOpen、Sparkles、Check、Volume2、VolumeX、SlidersHorizontal、Code2、Copy、RotateCcw、X）。
- font：在 `src/main.tsx` 中通过 `@fontsource/nunito`（OFL-1.1）、`@fontsource/plus-jakarta-sans`（OFL-1.1）与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管字体，零外部 CDN 请求。

## 禁忌事项
- 严禁省略右下角悬浮控制栏外层 `fixed` 容器（`fixed bottom-4 right-4`）上的精确 HTML 属性 `data-vf-stage-chrome`。
- 严禁在居中黏土习惯卡片之外渲染任何常驻顶部导航栏、营销首屏文案、侧边栏或页面页脚。
- 严禁在 `#FBF6F0` 柔暖奶油舞台边缘绘制全屏渐变、漂浮马卡龙色块或暗角投影；视口外围必须严格保持均匀纯色 `#FBF6F0`。
- 严禁使用生硬深黑描边或高光镜面玻璃效果；必须保持温润哑光 3D 软陶黏土光影（柔和外投影 + 左上内高光 + 右下内阴影）。
- 严禁在在线界面中渲染任何「VibeFather」或「Template by VibeFather」署名文字、徽章或链接——本纯净舞台独立组件不渲染 [CREDIT]。
- 严禁在界面文案中显示任何公历年份（如 2024、2025、2026）或绝对日历日期。
- 严禁使用真实习惯养成应用品牌名、吉祥物形象或第三方商标。
- 严禁加载外部音频文件、CDN 字体或外部网络请求；马林巴音效须纯由手势解锁的 Web Audio API 合成，字体本地打包，Vite 须配置 `base: './'` 与 `build.sourcemap: false`。
- 严禁在 390×844 手机端或 1440×900 桌面端出现庆祝礼花点裁切或水平溢出。
- 严禁在 `ClayHabitCheckCard.tsx` 或导出的一键复制 TSX 代码中导入任何演示外框组件。

---
— Prompt by VibeFather · https://vibefather.ai/t/claymorphism-3d-habit-check-card · CC BY-NC 4.0（非商业用途；商用需 VibeFather Pro 授权）· 申诉移除：https://vibefather.ai/takedown
