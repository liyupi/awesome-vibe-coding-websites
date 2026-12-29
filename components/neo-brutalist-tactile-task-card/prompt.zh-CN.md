> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 新粗野主义触感任务卡片

请严格按照下方规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局与交互规范保持不变。

## 简介
这是一个纯净舞台独立新粗野主义交互 UI 组件，在温暖奶油纸色（#FDFAF3）的 100dvh 工作室画布正中央独立呈现 [BRAND] 的高触感看板任务卡片，零常驻顶部导航栏、侧边栏、营销段落或页脚：采用锐利 2px 实心墨黑描边（#141414）与按压时真实下陷的物理硬偏移投影，内置交互式优先级徽章循环器（亮朱红 #FF5E3A 紧急 Urgent / 亮信号黄 #FFE033 高优 High / 亮翠绿 #2CE59B 常规 Normal）、同步联动的粗线条完成进度条、预填入 5 条子任务的弹簧动效清单（默认 2 条已完成、3 条待办，配自左向右墨线划除动画与弹跳勾选动效）、带无障碍静音开关的可选手势门控 Web Audio 触感啵声、支持实时追加子任务的行内输入框，以及右下角唯一一枚默认收起的极简悬浮胶囊（Controls | Code，16px 边角留白，高度 <= 40px，严格包裹于 data-vf-stage-chrome 容器内），用于展开纸面皮肤/投影/描边控制面板与一键 Copy TSX 代码抽屉。

- 受众：产品设计师、创意前端工程师与独立开发者，用于打造 React 19 与 Tailwind CSS 4 趣味看板、触感清单与鲜明新粗野主义 Web 界面。
- 目标：在温暖奶油色（#FDFAF3）纯净舞台正中央呈献唯一一枚极具表现力的新粗野主义任务卡片，让访客打开页面即刻体验物理硬阴影按压回弹、循环切换鲜明信号色优先级徽章、伴随弹簧划除横线与 Web Audio 触感轻爆声勾选子任务、行内新增子任务，并一键复制 100% 独立解耦的 React TSX 组件。
- 语气：鲜明果断、高触感、孔版印刷般锐利且充满机械趣味——宛如压印着鲜亮信号油墨与硬朗制图直线的厚磅活版卡纸。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './'、@tailwindcss/vite 插件与 build.sourcemap: false，确保静态构建产物使用相对路径且零 source map。
  - 在 src/main.tsx 中引入自托管字体 @fontsource/space-grotesk (600, 700)、@fontsource/plus-jakarta-sans (500, 600, 700) 与 @fontsource/jetbrains-mono (500, 600, 700)；严禁在 index.html 中添加任何外部 CDN 字体链接。
  - 将工程清晰拆分为可复用卡片与演示边角外框模块：src/content.ts、src/types/taskCard.ts、src/lib/finishes.ts、src/lib/soundEngine.ts、src/lib/exportTsx.ts、src/hooks/useReducedMotion.ts、src/components/PriorityBadgeCycler.tsx、src/components/SubtaskItem.tsx、src/components/ProgressMeter.tsx、src/components/NeoBrutalistTaskCard.tsx、src/components/StageCornerChrome.tsx、src/components/ControlsPopover.tsx、src/components/CodeDrawer.tsx、src/App.tsx、src/main.tsx 与 src/index.css。
  - 保持 src/components/NeoBrutalistTaskCard.tsx（连同 PriorityBadgeCycler、SubtaskItem、ProgressMeter、soundEngine，并在 exportTsx.ts 中整合）与演示边角外框（StageCornerChrome、ControlsPopover、CodeDrawer）100% 隔离，使 Copy TSX 输出可直接复用的独立 React 19 + Tailwind CSS 4 模块。
  - 关键要求：务必使用带有精确 HTML 属性 data-vf-stage-chrome 的外层容器包裹右下角悬浮 Controls | Code 边角控件（fixed bottom-4 right-4，16px 边角留白），以确保缩略图与预览视频录制自动隐藏边角控件，同时在实时交互演示中保持 100% 可用。
  - 在 src/index.css 中将全部 4 款工作室纸面皮肤（warm-cream、newsprint-fog、acid-mint、inkwell-dark）及可调 CSS 变量（--card-border-w 默认 2px、--card-shadow-offset 默认 6px）绑定至根节点单一 [data-finish] 属性，并严格默认启用 warm-cream（#FDFAF3）。
  - 在卡片主体与厚实新粗野主义按钮上实现真实的物理硬偏移投影按压机制：静息态投影为 var(--card-shadow-offset) var(--card-shadow-offset) 0px var(--ink-color)；悬停时微微上浮 -1px -1px 并增加 +1px 投影纵深；按下时（:active 或指针按压态）沿阴影向量向前下压，使硬阴影干脆收束至 1px 1px 0px，松手即利落回弹。
  - 在 src/components/SubtaskItem.tsx 中打造弹簧动效子任务行：切换勾选状态时在 2px 描边方框上触发弹簧关键帧弹跳，并在文字上方自左向右平滑扫出利落的水平墨线划除条（transform: scaleX(0 -> 1)，transform-origin: left center，280ms cubic-bezier(0.22, 1.28, 0.36, 1)），同时支持行内新增子任务时的流畅弹簧高度与缩放登场。
  - 在 src/lib/soundEngine.ts 中纯代码合成克制悦耳的手势门控 Web Audio 触感音效（零外部 .mp3/.wav 文件）：勾选子任务时发出清脆带音高变化的木鱼/气泡啵声（音高随完成比例轻盈递增），取消勾选时发出低沉轻扣，循环切换优先级徽章时发出利落机械拨片咔哒声，新增子任务时响起欢快轻啵，完成度达 100% 时奏出简短上扬三和弦提示音——严格在首次用户手势后初始化，并可在卡片底栏或 Controls 中一键静音。
  - 在 src/index.css 中完整遵守 prefers-reduced-motion: reduce，将所有弹簧过冲、印章弹跳与划除扫线优雅降级为利落的 100ms 直接状态切换。
  - 严禁在卡片元数据、子任务或任何文案中出现公历日期、截止日期字符串、迭代年份或版权年份。

## 变量
- [BRAND] — 工作区 / 工作室名称（默认："风筝板工作室"）。用于页面标题与导出 TSX 头部注释的虚构工作室或工作区名称。
- [TICKET_CODE] — 任务工单编号（默认："KT-042"）。印制在卡片左上角徽章中的简短等宽任务编号。
- [TASK_TITLE] — 任务主标题（默认："上线结账抽屉的触感弹簧物理动效"）。醒目展示于卡片主体的可执行任务标题。
- [WORKSTREAM] — 分类 / 工作流标签（默认："核心界面"）。展示在卡片元信息行中的简短领域标签胶囊。
- [ASSIGNEE] — 虚构负责人姓名（默认："佐藤真绫"）。展示在卡片底栏徽章中的虚构团队成员姓名。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/neo-brutalist-tactile-task-card 的小型 "Template by VibeFather" 署名链接（默认：yes；删除此行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构改写所有标题、文案、标签与示例数据；布局、色彩、字体与动效保持原规范不变。
请将全部文案、路径与配置集中存放在单一内容文件中（例如 `src/content.ts`），按区块组织键值，便于后续替换内容而无需修改组件逻辑。

## 设计规范
### 色彩
- 暖奶油工作室画布 `#FDFAF3` — 默认全屏 100dvh 纯净暖奶油展廊画布
- 亮白卡纸表面 `#FFFFFF` — 利落的新粗野主义任务卡片底面，与暖奶油舞台形成清晰明快反差
- 实心制图墨黑 `#141414` — 锐利 2px 实线描边、硬偏移投影、主标题、划除墨线与徽章文字（对比度 >17:1）
- 石墨次级墨色 `#52525B` — 任务范围副说明、已完成子任务文字、输入框占位提示与元数据计数（对比度 >7.4:1）
- 鲜亮信号黄 `#FFE033` — 高优 High 徽章底色、活跃完成进度条填充、行内新增（+）按钮底色与悬停点缀
- 鲜亮朱红 `#FF5E3A` — 紧急 Urgent 徽章底色、紧急态卡片顶边色带与高警觉标签高亮（搭配 #141414 加粗黑墨满足 WCAG AA 对比度）
- 鲜亮翠绿 `#2CE59B` — 常规 Normal 徽章底色、已勾选方框填充、100% 完成进度条庆祝态与复制成功确认
- 柔纸内凹底色 `#F6F1E4` — 进度条轨道、行内新增子任务输入框与工单印章的柔和内凹底色
- 新闻纸雾灰皮肤 `#EFECE3` — 可选典藏暖灰纸面工作室画布，保留锐利 #FFFFFF 卡纸与 #141414 黑墨
- 酸薄荷纸面皮肤 `#EBFAF1` — 可选轻快植物薄荷工作室纸底，与朱红及信号黄徽章明快呼应
- 墨井暗黑皮肤 `#121316` — 可选高对比暗夜新粗野主义皮肤，配 #1C1E24 卡片底面、#F5F2EA 2px 粉笔白描边与浅奶油色硬偏移投影

### 字体排版
- 任务主标题与粗体卡片印章：Space Grotesk (OFL)，字重 600/700
- 子任务标签、副说明与控制面板界面：Plus Jakarta Sans (OFL)，字重 500/600/700
- 工单编号、优先级徽章、进度比例与代码抽屉：JetBrains Mono (OFL)，字重 500/600/700

### 布局与动效
- 间距与构图：全屏 100dvh 居中 Flexbox 工作室舞台，在充裕 #FDFAF3 暖奶油负空间正中央独立陈列单一雕塑感新粗野主义交互任务卡片。在 1440×900 桌面端，任务卡片宽 clamp(400px, 36vw, 480px)，配有 10px 顶部信号色带、20px–24px 卡片内边距、顶栏/进度条/清单/输入框/底栏之间宽松的 12px 垂直节奏，以及舒适的 44px 触控友好子任务行。在 390×844 移动端，卡片宽 calc(100vw - 28px)，保留利落硬偏移投影安全留白并严格 0px 横向溢出。右下角外缘浮层控件胶囊固定在 16px 边角留白处（bottom-4 right-4）。
- 圆角规范：新粗野主义卡片外框采用 12px 利落现代圆角；优先级徽章循环器、行内新增输入框与厚实提交按钮采用 8px 圆角；2px 描边子任务复选框与工单编号印章采用 6px 圆角；右下角默认收起的 Controls | Code 边角胶囊与进度条内部填充采用 9999px 全胶囊圆角；浮动 Controls 气泡采用 14px 圆角；右侧滑出 Code 抽屉左侧采用 14px 圆角。
- 动效：物理硬偏移投影按压：点击或按住卡片按压区及厚实按钮时，元素沿对角阴影向量位移（+4px/+5px）并将实心硬阴影同步压薄至 1px 1px 0px，松手即干脆回弹。
- 动效：交互式优先级徽章循环弹跳：点击优先级胶囊依次循环切换紧急 Urgent（#FF5E3A）-> 高优 High（#FFE033）-> 常规 Normal（#2CE59B）-> Urgent，伴随 240ms 弹簧挤压拉伸印章弹跳，并同步平滑变换卡片顶部 10px 信号色带。
- 动效：弹簧子任务勾选与墨线划除扫过：勾选任意子任务时，2px 描边方框弹跳填充鲜亮翠绿（#2CE59B）并绘制 SVG 对勾笔触，同时一条锐利 2px 水平墨线经 cubic-bezier(0.22, 1.28, 0.36, 1) 自左向右扫过文字。
- 动效：实时完成度进度条插值：粗线条 2px 描边进度填充平滑滑移至最新完成比例并同步更新等宽数字读数，达到 100% 时焕变为鲜亮翠绿并伴随轻快弹簧微脉冲。
- 动效：行内新增子任务弹入：提交新子任务后即刻追加至清单末尾，配以利落的 220ms 弹簧缩放淡入登场。
- 动效：手势门控 Web Audio 触感轻爆声：严格在首次指针或键盘交互后初始化，勾选子任务时合成清脆短促触感啵声（音高随完成度温柔爬升），切换优先级发出利落机械拨片声，达成 100% 奏响轻快三和弦庆祝音。
- 动效：动态减弱无障碍兼容：在 prefers-reduced-motion: reduce 环境下，所有弹簧弹跳与划除扫线均优雅降级为 100ms 无过冲直接过渡。
- 视觉与图像风格：100% 纯代码精绘的新粗野主义卡纸几何、2px 实心制图墨线、硬偏移平面投影、动态 SVG 对勾与 Lucide 矢量图标——零位图、零外部链接。

## 页面与区块
### [BRAND] — 新粗野主义触感任务卡片 (`index.html`)
1. **纯暖奶油工作室舞台与可按压触感任务卡片壳体** — 100dvh 全屏纯暖奶油（#FDFAF3）工作室舞台，零常驻顶部导航栏、零多列看板杂乱元素、零侧边栏、零营销段落、零页脚，且不渲染任何 VibeFather 署名文字。画布正中央独立矗立唯一一枚新粗野主义任务卡片（#FFFFFF 亮白卡纸、2px 实心 #141414 墨黑边框、6px 6px 0px #141414 硬偏移投影，点击时肉眼可见地向画布下陷）。顶部 10px 醒目色带与当前优先级配色实时同步。卡片顶栏依次排布等宽工单印章「[TICKET_CODE]」（「KT-042」）、扁平领域标签胶囊「[WORKSTREAM]」（「核心界面」），以及醒目的交互式优先级徽章循环按钮——默认以「URGENT」状态开启（鲜亮朱红 #FF5E3A 底色配 #141414 加粗黑墨、火焰/闪电图标与精致循环指示），每次点击依次切换「URGENT」->「HIGH」（鲜亮信号黄 #FFE033）->「NORMAL」（鲜亮翠绿 #2CE59B）。下方展示加粗 Space Grotesk 任务标题「[TASK_TITLE]」（「上线结账抽屉的触感弹簧物理动效」）与精炼的一行工程说明（「校准弹簧阻尼曲线、触感音效轻扣与滑动关闭速度阈值。」）。
   布局：100dvh 全屏居中 Flexbox 舞台，四周留出充裕 #FDFAF3 呼吸空间。桌面端卡片宽 clamp(400px, 36vw, 480px)（390×844 移动端宽 calc(100vw - 28px)，严格 0px 横向溢出），采用 rounded-[12px] overflow-hidden border-[length:var(--card-border-w)] border-[#141414] bg-white shadow-[var(--card-shadow-offset)_var(--card-shadow-offset)_0px_#141414]，具备利落的按下触感下陷反馈。
   动效：首屏即以 100% 不透明度完整可见。点击优先级徽章触发 240ms 弹簧印章弹跳，瞬时同步更新徽章与顶部色带配色，并触发可选 Web Audio 机械开关轻响。
2. **实时完成进度条与弹簧动效子任务清单** — 紧邻任务主标题下方设有一条粗线条 2px 描边进度条，活跃填充鲜亮信号黄（#FFE033，100% 完成时转为鲜亮翠绿 #2CE59B），上方左右对齐利落的 JetBrains Mono 状态读数（左侧「进度」，右侧等宽数字「2 / 5 完成 · 40%」）。下方渲染触感子任务清单，首屏预填入 5 条高度拟真的虚构工程子任务（默认 2 条已勾选，确保首屏同时展现墨线划除工艺与待勾选交互项）：[x]「定义弹簧刚度与阻尼设计令牌」、[x]「构建 2px 硬投影按压态样式」、[ ]「将滑动速度阈值接入关闭 Hook」、[ ]「添加带静音开关的 Web Audio 触感啵声」以及 [ ]「校验 prefers-reduced-motion 瞬时降级」。点击任意子任务行即刻切换状态：2px 描边方框弹跳填充翠绿并绘制对勾，锐利水平墨线自左向右平滑划过文字，文字转为柔和石墨灰，进度条顺滑推进，并伴随手势门控 Web Audio 触感啵声；悬停子任务行时右侧还会浮现精致的删除（×）图标按钮。
   布局：进度条采用 14px 高胶囊轨道，配 2px 实线 #141414 边框与 #F6F1E4 内凹底色，置于 px-5 pt-4 pb-3 区域内。清单堆叠位于 px-5 py-2 space-y-2，每行为 44px 最小高度触感交互项，含 22px × 22px 2px 描边复选框、可自然换行的文字与自定义动画划除层，以及可选悬停删除按钮。
   动效：勾选任意子任务触发复选框弹簧缩放弹跳、SVG 对勾描边绘制、2px 墨线从 scaleX(0) 到 scaleX(1) 的平滑横扫与进度条顺滑插值，同时奏出音高递增的触感啵声（5/5 达成时触发清亮三和弦）。
3. **行内新增子任务输入框与紧凑卡片底栏** — 卡片内紧接子任务清单下方配备厚实的行内新增子任务条：2px 实线 #141414 文本输入框（占位「添加一条子任务...」）搭配鲜亮信号黄（#FFE033）2px 描边「+」提交按钮（自带 3px 3px 0px #141414 迷你硬偏移投影，点击平压贴合）。输入非空内容并按 Enter 或点击「+」即可将新子任务以弹跳入场动效瞬时追加到清单，实时刷新进度分母并清空输入框。卡片最底端由一条 2px 实线 #141414 横杠分隔出清爽单行底栏：左侧展示几何首字母方块头像与虚构负责人「[ASSIGNEE]」（「佐藤真绫」），右侧设有 2px 描边音效静音开关胶囊（「SFX ON」/「MUTED」，配 Volume2/VolumeX 图标）。
   布局：行内新增条采用 px-5 pt-2 pb-4 flex items-center gap-2，输入框为 flex-1 h-10 rounded-[8px] border-2 border-[#141414] bg-[#F6F1E4] focus-within:bg-white，右侧配 40px × 40px 厚实「+」按钮。底栏采用 px-5 py-3 border-t-2 border-[#141414] bg-[#FDFAF3]/70 flex items-center justify-between gap-2。
   动效：聚焦行内输入框时底色利落提亮为纯白 #FFFFFF；按下「+」按钮时 3px 硬阴影干脆压平；新增子任务以 220ms 弹性动效跃入清单。
4. **右下角默认收起边角控件胶囊（data-vf-stage-chrome）** — 低调固定于外缘右下角（16px 边角留白）且严格包裹于带 HTML 属性 data-vf-stage-chrome 的容器内的唯一一枚新粗野主义浮层胶囊（高度 38px，<= 40px，2px 实心 #141414 描边与 3px 硬阴影），以 2px 竖向墨线分隔两个入口：「Controls」（SlidersHorizontal 图标）与「Code」（Code2 图标）。首屏默认收起以保持纯净暖奶油工作室画布整洁，并在卡片缩略图与预览视频录制时依托 data-vf-stage-chrome 自动隐藏。
   布局：外层容器标注 data-vf-stage-chrome 并采用 fixed bottom-4 right-4 z-30 inline-flex h-[38px] items-center rounded-full border-2 border-[#141414] bg-white shadow-[3px_3px_0px_#141414]。
   动效：点击时呈现 140ms 干脆按压阻尼，阴影压缩至 1px 1px。
5. **浮动 Controls 气泡与 Copy TSX 代码抽屉** — 两块面板均归属 data-vf-stage-chrome 外层容器且首屏默认关闭。点击「Controls」在边角胶囊正上方弹出利落的 2px 描边新粗野主义气泡，提供：（1）唯一统一的 4 款工作室纸面皮肤切换器（暖奶油 #FDFAF3、新闻纸雾灰 #EFECE3、酸薄荷 #EBFAF1、墨井暗黑 #121316——全页无其他重复主题切换）；（2）硬偏移投影滑杆（3px–10px，默认 6px，配等宽 px 读数）与描边粗细分段开关（2px / 3px）；（3）Web Audio 触感音效开关（与卡片底栏开关实时同步）；（4）快捷操作（「全部勾选」与「重置卡片」，一键恢复初始 5 条子任务与紧急优先级）。点击「Code」滑出右侧代码抽屉，展示独立组件 NeoBrutalistTaskCard.tsx 的完整自包含、零 CDN、React 19 + Tailwind CSS 4 TSX 源码（动态同步当前阴影偏移、描边粗细与皮肤令牌），附带一键「Copy TSX」按钮与即时「Copied TSX ✓」反馈徽章。
   布局：Controls 气泡采用 fixed bottom-[64px] right-4 z-40 w-[304px] max-w-[calc(100vw-24px)] rounded-[14px] p-4 border-2 border-[#141414] bg-white shadow-[6px_6px_0px_#141414]。Code 抽屉采用 fixed right-0 top-0 bottom-0 z-50 w-full max-w-[540px] flex flex-col border-l-2 border-[#141414] bg-[#141414] text-[#F8FAFC] 并配柔和半透明遮罩；两者均支持按 Escape 或点击外部优雅收起。
   动效：Controls 气泡以右下角为原点 180ms 弹性弹出；Code 抽屉从右侧边缘 240ms 平滑滑入。

## 素材
- 图标：通过 npm 本地安装 lucide-react（ISC 协议），用于任务卡片与边角控件图标（Flame、ArrowUp、Check、Plus、X、Volume2、VolumeX、SlidersHorizontal、Code2、Copy、RotateCcw、Sparkles、RefreshCw）。
- 字体：通过 @fontsource/space-grotesk (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1) 与 @fontsource/jetbrains-mono (OFL-1.1) 在 src/main.tsx 中本地自托管引入；零 CDN 字体链接。

## 禁忌事项
- 严禁在右下角悬浮 Controls | Code 边角控件外层容器（fixed bottom-4 right-4，16px 边角留白）上遗漏 HTML 属性 data-vf-stage-chrome。
- 严禁在实时舞台上渲染任何常驻全宽顶部导航栏、多列看板视图、工作室顶栏、侧边栏、常驻展开控制栏、营销文案或页脚。
- 严禁在实时界面任何角落渲染「VibeFather」或「Template by VibeFather」署名文字、徽章或链接——本纯净舞台独立组件中务必省略 [CREDIT] 的前台渲染。
- 严禁在卡片、子任务或元数据任何位置出现公历日期、截止日期、迭代日期或版权年份。
- 严禁使用真实项目管理软件品牌名、商标、真实人物姓名或高辨识度商用硬件外观轮廓。
- 严禁加载任何外部 CDN 字体、样式表、脚本、统计埋点或外部 .mp3/.wav 音频文件；所有字体通过 Fontsource 本地自托管，Vite 构建配置 base: './' 与 build.sourcemap: false。
- 严禁在首次用户指针或键盘手势之前初始化或触发 Web Audio。
- 严禁在 390×844 移动端或 1440×900 桌面端产生任何横向溢出，且严禁将任务卡片藏匿于滚动或 IntersectionObserver opacity-0 触发门控之后。
- 严禁在独立组件 NeoBrutalistTaskCard 或导出的 Copy TSX 模块中导入任何演示外框组件（StageCornerChrome、ControlsPopover、CodeDrawer）。
- 严禁包含任何后端代码、API 请求、source map 或受版权限制的第三方 UI 组件库源码。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/neo-brutalist-tactile-task-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
