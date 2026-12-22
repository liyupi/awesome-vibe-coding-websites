> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 互动课程幻灯片

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余所有规范均保持不变。

## 简介
为 [BRAND] 构建一款真正可用的互动课程幻灯片 Web 应用：由 [INSTRUCTOR] 面向 [AUDIENCE] 讲授的课程「[LESSON_TITLE]」（[COURSE_LABEL]）。不设营销着陆页。应用打开即直达课件本身，产品体验就是主视觉：可折叠大纲侧边栏、16:9 幻灯片舞台与纤巧控制栏。十二页幻灯片涵盖七种不同交互类型（封面页、图解概念页、单选题测验、排序检查、填空检查、实时代码沙盒、课程回顾），全部由一份强类型内容文件驱动。学习者可即时获得测验反馈与累计得分，在沙盒 iframe 中运行真实 JavaScript，在任意一页上手写批注，并通过 `#/slide/7` 这样的链接直达任意页。

- 受众：希望课件能随堂检测理解并实时运行代码的教师、课程创作者与工作坊讲师，以及在笔记本或手机上同步跟学的学习者。
- 目标：访客打开数秒内即见到精致的课程幻灯片，随手点选一道测验、运行代码页或在黑板上涂画，并直观明白只需修改内容文件就能拿来教授自己的课程。
- 语气：温润的课堂编辑风。像一位好老师在讲话：平实、具体、鼓励人心、带一点冷幽默。短句为主，用具体数字说话，杜绝职场腔与感叹号。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、codemirror (MIT)、@codemirror/view (MIT)、@codemirror/state (MIT)、@codemirror/language (MIT)、@codemirror/lang-javascript (MIT)、@lezer/highlight (MIT)、lucide-react (ISC)、@fontsource-variable/fraunces (OFL-1.1)、@fontsource/atkinson-hyperlegible (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置说明：
  - `vite.config.ts`：设置 `base: './'`、`build.sourcemap: false` 与 `@vitejs/plugin-react`。除非用户明确要求，不要更换技术栈。
  - `tailwind.config`：将「设计规范」中的全部颜色注册为命名主题色（`paper`、`panel`、`line`、`ink`、`muted`、`board`、`boardDeep`、`console`、`chalk`、`chalkDim`、`marker`、`mint`、`clay`、`sky`、`ledge`），并配置 `fontFamily` 的 `display`、`sans`、`mono`。关键帧动画定义在 `src/index.css`。
  - 将所有文案集中存放在 `src/content/lesson.ts`：顶部为变量，随后是界面标签、大纲分组与幻灯片数组。若变量值与默认值不同，须围绕新主题与受众重写每一页的教学内容、初始代码、测验答案与解析，但保持 12 页结构、类型与顺序不变。初始代码必须始终是可运行并能打印结果的纯 JavaScript。
  - 在 `lesson.ts` 中定义 `type Slide = TitleSlide | ConceptSlide | QuizSlide | ReorderSlide | FillSlide | CodeSlide | RecapSlide`，以 `kind` 字段区分。每种类型在 `src/slides/` 中拥有独立组件。`ConceptSlide` 包含 `variant` 字段：`'photo'`、`'stepper'`、`'bars'` 或 `'board'`。分步器接收 `steps: { values: number[]; sortedUpTo: number; active: number | null; shifts: number; caption: string }[]`，从而可绘制任意针对数列操作的教学演示。
  - 仅使用哈希路由：`#/slide/N` 作为唯一真相来源，通过 `hashchange` 监听读取。翻页时设置 `location.hash`，确保浏览器前进与后退正常。空哈希或越界页码通过 `location.replace` 纠正为 `#/slide/1` 或最近的有效页。
  - 将单个 JSON 对象 `{ answers, code, marks, sidebarCollapsed }` 持久化到 `localStorage`，键名由 [BRAND] 与 [LESSON_TITLE] 的 slug 拼接而成。每次读写均用 `try/catch` 包裹，确保在存储不可用时仍正常运行。
  - 舞台缩放：在 768px 及以上视口宽度下，每页幻灯片基于固定 `1280x720` 画布排版，通过 `ResizeObserver` 测量可用空间并以 `transform: scale(min(availableWidth/1280, availableHeight/720))` 等比缩放居中。768px 以下不做缩放，改用「移动端布局」所述的流式布局。画布上最小字号为 20px，确保缩放后依然清晰易读。
  - 代码运行器：点击「运行」时移除先前的 iframe，创建带 `sandbox="allow-scripts"`（绝不添加 `allow-same-origin`）与 `srcdoc` 的隐藏 iframe。`srcdoc` 内含 `default-src 'none'; script-src 'unsafe-inline'` 的 meta CSP、一段宿主桥接脚本，以及位于已知起始行、独立 `<script>` 标签中的学习者代码（将代码中所有 `</script` 转义为 `<\/script`）。桥接脚本将 `console.log`、`info`、`warn`、`error` 替换为 `parent.postMessage` 调用，按需用 `JSON.stringify` 格式化输出，通过 `window.onerror`（返回 `true` 防止泄漏至页面控制台）捕获报错并上报错误信息与扣除桥接行偏移后的行号，最后发送 `done` 消息。父页面仅接收 `event.source` 等于该 iframe `contentWindow` 的消息。若 3000 ms 后未收到 `done`，移除 iframe 并显示第 7 页所述的超时提示。
  - CodeMirror：使用 `codemirror` 的 `basicSetup` 与 `@codemirror/lang-javascript` 的 `javascript()`，配合仅使用设计规范调色板的原创 `EditorView.theme` 与 `@lezer/highlight` `HighlightStyle`：关键字用 `marker`，字符串用 `mint`，数字用 `clay`，注释用 `chalkDim`，函数名用字重 600 的 `chalk`，当前行背景 `rgba(243,240,227,0.05)`，选区 `rgba(245,207,58,0.25)`，行号槽文字 `chalkDim`。绑定 `Mod-Enter` 快捷键执行运行。选用现代 `@codemirror/view` 版本，确保在缩放父容器中正确响应光标定位。
  - 全局键盘监听：当事件目标为 `input`、`textarea` 或 `.cm-editor` 时忽略快捷键；当目标为 `button` 时忽略空格键。

## 变量
- [BRAND] — 学校或课程机构名（默认：「烛街编程学堂」）。显示于大纲顶部、浏览器标题与总结页，并作为方形品牌小标的首字来源。
- [LESSON_TITLE] — 课程标题（默认：「排序是如何工作的」）。12 页幻灯片所讲授的主题；修改后须同步重写全部幻灯片教学内容。
- [COURSE_LABEL] — 课程与单元编号（默认：「编程入门 · 第四单元 · 第 2 课」）。显示于第 1 页主标题上方与大纲品牌名下方。
- [INSTRUCTOR] — 讲师姓名（默认：「伊内丝·哈洛兰」）。显示于第 1 页头像旁、大纲底部与第 12 页回顾页。
- [AUDIENCE] — 授课对象（默认：「周二晚间入门班学员」）。显示于第 1 页并决定整套课程文案的阅读难度。
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/interactive-lesson-slides（默认：保留；删除此行即可移除）

「页面与区块」中的文案按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相近长度、语气与结构；布局、色彩、字体与动效保持如下规范不变。
请将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

## 设计规范
### 色彩
- 讲义纸白 Paper `#F6F0E2` — 舞台四周的应用底色
- 卡片暖白 Panel `#FFFBF1` — 侧边栏、控制栏、测验选项卡与浮层
- 纸线浅棕 Line `#DDD2BA` — 纸面上的细分隔线与面板边框
- 墨深绿 Ink `#25302A` — 纸面与面板上的主文字
- 灰苔绿 Muted `#5E695D` — 纸面上的辅助文字
- 黑板绿 Board `#1F4A3C` — 粉笔绿幻灯片舞台主底色
- 深板绿 Board Deep `#173A2F` — 黑板上的代码编辑器背景与内嵌面板
- 终端墨绿 Console `#122B23` — 控制台输出面板
- 粉笔白 Chalk `#F3F0E3` — 黑板上的标题、文字与图解线条
- 淡粉笔灰 Chalk Dim `#B9C9B8` — 黑板上的辅助文字与代码注释
- 粉笔黄 Marker `#F5CF3A` — 唯一强调色：当前页、主按钮、活动柱条、下划线；其上文字为 Ink
- 薄荷绿 Mint `#8FD3A8` — 仅用于正确反馈（必配对勾图标）及代码字符串高亮
- 陶土红 Clay `#E58E73` — 仅用于错误反馈与报错（必配叉号图标）及代码数字高亮
- 天空蓝 Sky `#9CCBE0` — 仅用于手写批注色板，绝不用于界面控件
- 木槽棕 Ledge `#C8B48F` — 幻灯片底部的 6px 粉笔槽条

### 字体排版
- 展示字体：幻灯片大标题、大数字、大纲课程名；行高 1.02，字距 -0.01em：Fraunces Variable (OFL)，字重 500/600
- 正文字体：界面、正文、测验选项，专为课堂易读性精选；行高 1.45：Atkinson Hyperlegible (OFL)，字重 400/700
- 等宽字体：编辑器、控制台、页码、眉标、键盘按键；眉标采用全大写与 0.08em 字距：JetBrains Mono Variable (OFL)，字重 400/600

### 布局与动效
- 间距：4px 基础单位。应用外壳：大纲侧边栏展开 280px、收起 60px；控制栏高 56px；舞台四周留白 24px。在 `1280x720` 幻灯片画布内：外边距 64px，主区块间距 32px，组内间距 16px。画布字号：常规标题 56px，封面大标题 88px，题目 38px，正文 24px，选项 22px，眉标 18px，代码 18px。
- 圆角：幻灯片表面顶部两角 14px，底部与木槽衔接处直角；卡片、输入框与选项行 10px；按钮 8px；标签胶囊与批注工具条为全圆角胶囊；幻灯片照片 6px 并带 10px Panel 白边。
- 动效：翻页使用 180ms ease-out 淡入并沿翻页方向轻移 12px。应用外壳其余部分保持静止。
- 动效：进度条宽度在 240ms 内缓动过渡。大纲中的当前页指示条瞬间切换，无过渡动画。
- 动效：测验反馈时，已选选项播放一次 320ms 的 Mint 或 Clay 向外光环脉冲，解析面板在 160ms 内淡入。
- 动效：封面标题下的 Marker SVG 下划线通过 `stroke-dashoffset` 在 600ms 内绘制一次；分步器柱条采用 220ms `transform` 位移过渡；第 9 页对比柱条首次出现时在 400ms 内生长一次。
- 动效：在 `prefers-reduced-motion: reduce` 下关闭上述所有动效（含分步器自动播放），所有状态变更即时生效。
- 图像风格：同一组纪实风格温暖课堂摄影，低角度窗光、橡木课桌、布面精装书与绿色黑板，用于第 1、2、12 页及讲师头像。照片如实拍冲印相片贴在黑板上，配 10px Panel 边框、轻微倾角与两条 CSS 绘制的半透明纸胶带。所有图解均为原创内联 SVG，带粗糙粉笔笔触（在 Chalk 描边上应用 `scale=2` 的 `feTurbulence` 加 `feDisplacementMap` 滤镜）。黑板背景带微弱粉笔擦痕：两层 4% 透明度的 Chalk 大径向渐变叠加一层 5% 透明度的内联 SVG `feTurbulence` 噪点。不使用任何人物卡通插画。

## 页面与区块
### [LESSON_TITLE] | [BRAND] (`index.html`)
1. **应用外壳** — 采用哈希路由 `#/slide/1` 至 `#/slide/12` 的单页应用。始终直接进入课件视图，不设开屏、加载动画或营销落地页。哈希为空时默认显示第 1 页。浏览器标题为 `[LESSON_TITLE] | [BRAND]`。Favicon 为内联 SVG：Board 绿色方块配一条 Marker 下划线。
   布局：铺满视口无整页滚动（`height: 100dvh`）。两栏 CSS Grid：左为大纲侧边栏，右为主栏。主栏分两行：舞台区（`1fr`，Paper 底色，24px 内边距，幻灯片居中）与控制栏（56px）。幻灯片下方承托一条与幻灯片等宽的 6px Ledge 粉笔槽，底部带柔和投影（`0 18px 40px rgba(37,48,42,0.18)`）。
   动效：见设计规范。侧边栏折叠展开时宽度在 180ms 内平滑过渡。
2. **大纲侧边栏** — 顶部：32px 方形品牌标（Board 背景，Fraunces 字体 Chalk 色显示 [BRAND] 首字，下配 3px Marker 线），随后是 15px 粗体 [BRAND]、13px Muted 色 [COURSE_LABEL]，以及 Fraunces 24px 的 [LESSON_TITLE]。得分行：标签「随堂测验」与实时统计答对数的胶囊「0/5」，下方为 5 段状态条（每段呈空、Mint 或 Clay）。大纲分组（等宽大写标签）：热身（1 排序是如何工作的、2 为什么顺序很重要、3 测验：书架翻倍）；核心思路（4 插入排序，一步一步来、5 测验：排好算法步骤、6 测验：需要右移几本？）；动手实践（7 实时代码：给书架排序、8 测验：最省力的情况）；延伸思考（9 最好与最坏的书架、10 测验：最费劲的书架、11 动手圈一圈）；课程收尾（12 课程回顾）。底部：36px 圆形讲师头像、[INSTRUCTOR]、可点击的「按 ? 查看快捷键」按钮，以及带 Lucide `PanelLeftClose` 图标的收起按钮。若署名区块提供 [CREDIT] 链接，以 12px Muted 置于底部最下方。
   布局：宽 280px，Panel 背景，右侧 1px Line 边框，纵向 flex 布局，大纲列表独立滚动。每行高 40px：等宽页码、15px 单行省略标题、右对齐状态图标。标题前配 16px Muted 类型图标：封面 `Presentation`、概念 `Shapes`、测验 `CircleHelp`、代码 `Code`、回顾 `Flag`。右侧状态图标：未作答留空、答对显示 Mint `Check`、答错显示 Clay `X`、代码运行后显示 `Play`，该页有批注时额外显示小号 Muted `Pen`。当前页行采用 Paper 底色并配左侧 3px Marker 竖条。收起后变为 60px 窄轨，仅显示页码与状态圆点及展开按钮。收起状态持久化到 `localStorage`。
   动效：宽度过渡 180ms，行悬停以 120ms 切换为 Paper 底色。
3. **控制栏** — 从左至右依次为：上一页与下一页按钮（`ChevronLeft`、`ChevronRight`）；进度条；等宽页码「7 / 12」；批注按钮（`Pencil` 图标，标签「批注」）；复制链接按钮（`Link2` 图标，标签「复制链接」）；快捷键按钮（`Keyboard` 图标）；演示模式按钮（`Maximize` 图标，隐藏侧边栏并在 `try/catch` 内调用 `requestFullscreen`，按 `Esc` 退出）。复制链接优先调用 Clipboard API 复制 `location.href` 并以隐藏 textarea + `execCommand` 降级，随后 1.6 秒内标签切换为「已复制第 7 页链接」配 `Check` 图标，并通过 `aria-live` 播报。
   布局：高 56px，Panel 底色，顶部 1px Line 边框，左右内边距 16px，单行排布、间距 12px。进度条占满剩余宽度：高 6px，Line 轨道、Marker 填充，带 12 格刻度，点击任意位置可跳至对应页。第 1 页禁用上一页，第 12 页禁用下一页。激活批注模式时按钮呈 Marker 背景配 Ink 文字。按钮高 36px、圆角 8px，带 2px Ink 焦点环。
   动效：进度条填充 240ms；复制确认文字原地切换不位移。
4. **手写批注层与工具条** — 每一页都支持批注模式。工具依次为：画笔（画布宽 4px、不透明）、荧光笔（画布宽 22px、透明度 0.4、方形笔帽）、橡皮擦（触碰整条笔迹即擦除）、四种色板（Marker `#F5CF3A`、Chalk `#F3F0E3`、Clay `#E58E73`、Sky `#9CCBE0`）、撤销（`Undo2`）、清空本页（`Trash2`）与完成（`X`）。笔迹按页存储为相对幻灯片表面 0–1 归一化的坐标点，在 `pointerup` 时保存，切回本页或刷新后自动还原。每页撤销栈保留最多 30 步快照。第 11 页初始带有来自内容文件的讲师预设批注，可与其他笔迹一样被擦除。
   布局：画布绝对定位覆盖于幻灯片表面，按 `devicePixelRatio` 清晰渲染并在窗口尺寸变化时重绘。非批注模式下 `pointer-events: none`，让笔迹可见且不阻挡幻灯片交互；批注模式下 `pointer-events: auto`、`touch-action: none`、十字光标，并使底层幻灯片控件暂不可交互。采用 Pointer Events 配合 `setPointerCapture` 与 `getCoalescedEvents`，通过中点二次贝塞尔曲线平滑笔触。工具条为居中悬浮于舞台底部上方 16px 处的 Panel 胶囊，带 1px Line 边框与柔影，内含 36px 按钮；当前工具为 Marker 底色，当前色板带 2px Ink 外环。
   动效：工具条以 120ms 淡入。
5. **键盘快捷键浮层** — 标题：「键盘快捷键」。条目：`Left / Right` 或 `Page Up / Page Down`：上一页 / 下一页；`Space`：下一页；`Home / End`：第一页 / 最后一页；`O`：展开/收起大纲；`D`：开关批注模式；`P`、`H`、`E`：画笔、荧光笔、橡皮擦；`Z` 或 `Cmd/Ctrl+Z`：撤销笔迹；`1` 至 `4`：选择测验选项；`C`：复制链接；`F`：全屏演示；`?`：打开此列表；`Esc`：关闭。
   布局：宽 640px 弹窗，Panel 背景、14px 圆角，置于 `rgba(37,48,42,0.45)` 遮罩之上。两栏网格展示条目，按键以等宽胶囊呈现（Paper 底色、1px Line 边框、6px 圆角）。右上角配关闭按钮；打开时焦点移入弹窗，关闭时还原焦点。
   动效：120ms 淡入淡出。
6. **移动端布局（768px 以下）** — 用 52px 顶栏替代侧边栏：左侧菜单按钮（`Menu` 图标）、中间截断显示的 [LESSON_TITLE]、右侧得分胶囊。点击菜单打开 304px 左侧抽屉与遮罩，点击遮罩、按 `Esc` 或选页均可关闭。底部控制栏保留上一页、下一页、页码、批注与复制链接，顶部贴附 3px 细进度条，隐藏演示与快捷键按钮。触控热区不小于 44px。
   布局：不再等比缩放画布。Board 绿板在顶底栏之间通宽铺开并内部纵向滚动，无整页滚动且 390px 下零横向溢出。每页变为 20px 内边距单栏流式排版：标题 32px、题目 26px、正文 17px、选项 17px、代码 14px。照片通宽且取消旋转。分步器 SVG 自适应宽度，控件折至下方。代码页改为上编辑器（高 300px）下控制台（最小高 180px）。批注画布覆盖整页可滚动高度，开启批注时锁定页面滚动，工具条在控制栏上方折为两行。
   动效：抽屉以 180ms 滑入；减弱动效模式下瞬间开关。
7. **第 1 页：封面 (`#/slide/1`)** — 等宽眉标：[COURSE_LABEL]。主标题：[LESSON_TITLE]，末词下方手绘一条 Marker SVG 下划线。副标题：「先亲手把八本书排整齐，再教电脑照着做。」讲师信息行：56px 圆形头像、[INSTRUCTOR]、以及「[AUDIENCE] · 3 号教室 · 45 分钟」。主按钮：「开始上课」配 `ArrowRight`，跳转 `#/slide/2`；次文字按钮：「直接看实时代码」，跳转 `#/slide/7`。右侧放置课桌摄影图，左下角叠一枚 Panel 胶囊「12 页课件 · 5 道测验 · 1 个实时代码」。幻灯片右下底部排布八根高度依次为 5, 2, 8, 3, 7, 1, 6, 4 的粉笔 SVG 柱条。
   布局：左右分栏：左栏 660px 垂直居中排布眉标、88px 大标题、26px 副标题、讲师行与按钮。右栏上方为旋转 -1.5deg、带 Panel 白边与双胶带的 500x375 摄影图；下方宽 460px、高 110px 处排布八根粉笔柱条，其中第三根填充 Marker 色。首屏必须饱满有层次，绝不能是平铺底色加纯字。
   动效：首次展示时下划线绘制一次；沿用标准翻页过渡。
8. **第 2 页：为什么顺序很重要，图文概念页 (`#/slide/2`)** — 眉标：「热身」。标题：「乱糟糟的书架，每次找书都很慢。」正文：「在一排没整理过的书里找一本，只能一本本翻过去。先把书排好，你就能从正中间翻开，看清楚要留哪一半，直接省掉另一半。」两组大数字：「1,000」配标签「1,000 本乱序书最多要翻的次数」，以及 Marker 色的「10」配标签「排好顺序后最多只需翻的次数」。脚注：「把 1,000 连续对半切十次，就只剩一本书。」
   布局：左 56% 排布眉标、标题、正文与两枚 Fraunces 84px 并排大数字，中间以 30% 透明度 1px Chalk 竖线隔开。右 44% 为旋转 1deg、带 Panel 白边与胶带的 4:3 书架照片。
   动效：仅标准翻页过渡。
9. **测验交互机制（第 3、6、10 页）** — 点击选项或按数字键 1 至 4 立即提交并锁定全部选项。选中项显示 Mint 配 `Check` 或 Clay 配 `X`；若答错，正确项同时获得 Mint 描边。下方出现解析面板，包含一句判定与详细解析、「再试一次」按钮（解锁选项并清除结果）及「下一页」主按钮。侧边栏总分与分段条即时更新。每条作答记录保存所选项、是否正确与尝试次数。
   布局：画布左 5/12 放等宽眉标「测验 1 / 5」与 Fraunces 38px 题干。右 7/12 纵向堆叠四条 72px 高 Panel 选项行（Ink 文字），每行左配 36px 圆形 1px Line 边框的等宽字母 A–D 与选项文本。悬停和聚焦时显示 2px Marker 边框。作答前四个选项外观完全一致，不用彩色瓷砖或几何图形区分。解析面板置于选项下方，为 Board Deep 内嵌框配 Chalk 文字与 10px 圆角。
   动效：选中项触发一次 320ms 外扩光环脉冲，解析面板 160ms 淡入。
10. **第 3 页：测验，书架翻倍 (`#/slide/3`)** — 眉标「测验 1 / 5」。题干：「一个排好序的书架从 1,000 本涨到 2,000 本。用对半查找法，最多会多翻几次？」A：「大约多 1 次」（正确）。B：「大约多 10 次」。C：「大约多 1,000 次」。D：「翻倍」。答对判定：「答对了。」答错判定：「差一点。」统一解析：「翻一次就把 2,000 本砍成 1,000 本，后面的步数和原来一模一样。」
    布局：采用标准测验布局。
    动效：采用标准测验动效。
11. **第 4 页：插入排序分步演示，图解概念页 (`#/slide/4`)** — 标题：「拿起下一本书，滑进它该待的位置。」包含 8 个步骤的分步演示器，配解说与累计移动次数：(1) 数值 5 2 8 3 7 1 6 4，「第一本书独自就构成了一段排好的书架。」，0 次移动；(2) 2 5 8 3 7 1 6 4，「拿起 2。5 比它大，往右让一位。」，1；(3) 2 5 8 3 7 1 6 4，「拿起 8。前面没有比它大的，原地不动。」，1；(4) 2 3 5 8 7 1 6 4，「拿起 3。5 和 8 依次右移。」，3；(5) 2 3 5 7 8 1 6 4，「拿起 7。只有 8 往右挪。」，4；(6) 1 2 3 5 7 8 6 4，「拿起 1。全员让路，这一本就挪了五次。」，9；(7) 1 2 3 5 6 7 8 4，「拿起 6。7 和 8 往右挪。」，11；(8) 1 2 3 4 5 6 7 8，「拿起 4。四本书让位，整排书架排齐了。」，15。控件包含：上一步、下一步、播放/暂停（每步 1200ms，减弱动效下禁用）、步骤圆点与等宽计数器「已移动：15 次」。
    布局：顶部 44px 标题；下方 1152px 宽、340px 高 SVG 图解，在粉笔基线上排布 8 根柱条（宽 96px，高按数值成比例，上方标注等宽数字）。已排好柱条填充 85% Chalk 配 Ink 数字，当前活动柱条填充 Marker，未排序柱条为无填充粗粉笔描边。图解下方左为 24px 解说、右为控制按钮与计数器。分步器使用自身按钮操作，不劫持左右方向键（方向键始终用于翻页）。
    动效：每根柱条以自身数值为 key，通过 220ms `transform` 平滑移位。自动播放至末步停止。
12. **第 5 页：排序步骤检查 (`#/slide/5`)** — 眉标「测验 2 / 5」。题干：「把插入排序的步骤按正确顺序排好。」初始乱序条目：「从右往左与已排好的书逐一比较」「把书放进空位，继续下一轮」「把第一本书当作只有一本的有序区」「把每本更大的书往右挪一格」「拿起下一本未排序的书」。正确顺序：把第一本书当作有序区 → 拿起下一本 → 从右往左比较 → 更大者右移一格 → 放进空位并重复。按钮：「检查顺序」。提交后按位置逐行标注 Mint `Check` 或 Clay `X`。答对判定：「整套算法就是这么回事。」答错判定：「很接近了，标红的几步位置不对。」解析：「必须先比过大小才能挪书，把书落进空位永远在最后一步。」「再试一次」保留当前顺序仅清除对错标记。
    布局：左 4/12 为眉标与题干；右 8/12 纵向排布五条 64px Panel 行，每行含 `GripVertical` 拖拽手柄、等宽序号、步骤文案及适配键盘与触控的上移/下移箭头按钮。仅在手柄上通过 Pointer Events 拖拽（仅手柄设置 `touch-action: none`）。拖动行浮起配阴影与 2px Marker 边框，其余行让出空位。
    动效：行位变化使用 160ms `transform`，减弱动效下瞬间切换；点击检查时脉冲 320ms。
13. **第 6 页：测验，需要右移几本？ (`#/slide/6`)** — 眉标「测验 3 / 5」。题干：「已排好的是 2 3 5 8，下一本书是 4。会有几本书往右移？」题干下方配一幅小型粉笔 SVG（四根有序柱条加一根标为 4 的 Marker 柱条）。A：「1」。B：「2」（正确）。C：「3」。D：「4」。解析：「只有比 4 大的书会挪动，也就是 5 和 8。2 和 3 原地不动。」
    布局：采用标准测验布局，左栏题干下方嵌入 360x120 SVG。
    动效：采用标准测验动效。
14. **第 7 页：实时代码沙盒 (`#/slide/7`)** — 标题：「现在，教电脑来做。」任务说明：「点击运行，观察每一轮的变化。然后只改一个字符，让书架从大到小排列。」编辑器文件标签：「sandbox.js」。初始代码严格如下：

// Sort the shelf, smallest book first.
function insertionSort(books) {
  for (let i = 1; i < books.length; i++) {
    const current = books[i];
    let gap = i;
    while (gap > 0 && books[gap - 1] > current) {
      books[gap] = books[gap - 1]; // shift right
      gap--;
    }
    books[gap] = current; // drop into the gap
    console.log("pass " + i + ":", books.join(" "));
  }
  return books;
}

const shelf = [5, 2, 8, 3, 7, 1, 6, 4];
console.log("start: ", shelf.join(" "));
console.log("sorted:", insertionSort(shelf).join(" "));

按钮：「运行」（`Play` 图标，Marker 底色，提示 `Cmd/Ctrl+Enter`）与「重置」（`RotateCcw` 图标，幽灵按钮；恢复初始代码并清空控制台）。控制台标题：「Console」，右侧状态依次可为「尚未运行」「运行耗时 3 ms」或「第 6 行出错」。空控制台提示：「点击运行，查看每一轮排序结果。」日志行用 Chalk 等宽字体渲染，错误行用 Clay 色配 `X` 图标并显示错误信息与行号。超时提示：「运行超过 3 秒已中止，请检查是否存在死循环。」代码编辑内容持久化到 `localStorage`。运行后大纲中本页获得 `Play` 状态图标。
    布局：顶部 96px 区域放 40px 标题与 22px 任务说明；下方以 16px 间距并排两块填满剩余高度的面板。左 60% 为 Board Deep 编辑器（含 44px 工具栏，左为文件名、右为运行与重置），内置 18px JetBrains Mono 的 CodeMirror 且内部滚动。右 40% 为 Console 底色输出面板（44px 标题栏 + 18px 滚动日志）。两者均为 10px 圆角与 15% 透明度 1px Chalk 边框。在画布缩放状态下点击编辑器必须能准确落位光标。
    动效：状态文字即时切换，新增控制台日志不带动画。
15. **第 8 页：填空检查 (`#/slide/8`)** — 眉标「测验 4 / 5」。含两个行内填空输入框的句子：「面对一排原本就排好的书，插入排序只需把每本书与前一本比较一次，因此 8 本书总共只需 [ ] 次比较和 [ ] 次移动。」正确答案：`7`（同时接受 `'seven'` 与 `'七'`）和 `0`（同时接受 `'zero'`、`'none'` 与 `'零'`），自动去首尾空格且不区分大小写。按钮：「检查答案」，按 Enter 亦可触发。每个输入框旁显示 Mint `Check` 或 Clay `X`。答对判定：「完全正确。最好情况几乎不费吹灰之力。」答错判定：「还差一点。先在纸上比划前两本书。」解析：「从第二本起，每本书只比一次就发现前一本更小，直接留在原地。」「再试一次」仅清空答错的输入框。
    布局：居中 960px 单栏。眉标下方为 Fraunces 38px、行高 1.4 的题干，行内嵌入 96px 宽等宽输入框（透明底、3px Marker 底边框、Chalk 居中文字）。下方为检查按钮及与测验页一致的解析内嵌框。
    动效：点击检查后每个输入框触发一次 320ms 脉冲，解析 160ms 淡入。
16. **第 9 页：最好与最坏的书架，条形对比概念页 (`#/slide/9`)** — 眉标：「延伸思考」。标题：「同样八本书，工作量天差地别。」三组水平条形图与数值：「原本有序」0 次移动；「刚才的书架」15 次移动；「完全倒序」28 次移动。右侧强调框：Fraunces 72px Marker 色的「499,500」，配说明「排好 1,000 本完全倒序的书所需的移动次数」，收尾句：「这就是为什么插入排序适合短列表或基本有序的数据，而处理长列表就需要更快的算法。那是下一课的内容。」
    布局：左 66% 为眉标、标题与三行 SVG 横条：每条上方为 22px 标签，条高 40px、粗粉笔描边、85% Chalk 填充、宽度按 28 等比缩放，末尾标注等宽数值；0 值以 4px 细刻度呈现。右 34% 为 Board Deep 内嵌面板，承载大数字与收尾句。
    动效：首次进入本页时，横条在 400ms 内从零宽度生长一次。
17. **第 10 页：测验，最费劲的书架 (`#/slide/10`)** — 眉标「测验 5 / 5」。题干：「下面哪一排书会让插入排序做最多次移动？」等宽选项：A：「1 2 3 4 5 6」；B：「2 1 4 3 6 5」；C：「6 5 4 3 2 1」（正确）；D：「1 2 3 6 5 4」。解析：「完全倒序时，每本书都要越过它前面的全部书本，六本书总共要移动 15 次。」
    布局：采用标准测验布局，选项文字采用 JetBrains Mono。
    动效：采用标准测验动效。
18. **第 11 页：动手圈一圈，黑板互动页 (`#/slide/11`)** — 眉标：「轮到你上黑板了」。标题：「圈出所有必须右移的书。」正文：「已排好的是 2 4 7 9，下一本书是 5。我已经标出了它的落点。按 D 键，把剩下的标出来。」署名「[INSTRUCTOR]」。图解：五根柱条 2、4、7、9、5，其中 5 为 Marker 色。内容文件预置讲师批注（Marker 色画笔）：一圈松弛手绘椭圆圈住 5，以及一条弧形箭头从 5 指向 4 与 7 之间的空位。配备「开始画图」按钮（`Pencil` 图标），点击开启批注模式并选中画笔。
    布局：左 34% 排布眉标、48px 标题、正文与按钮。右 66% 为大片留白黑板，在粉笔基线上排布宽 110px 的 SVG 柱条，为手写批注留足空间。
    动效：仅标准翻页过渡；预置批注无入场动画。
19. **第 12 页：课程回顾 (`#/slide/12`)** — 标题：「你现在已经掌握了」。得分模块：Fraunces 96px 实时得分（如「4 / 5」）、一行「3 题一次答对」，以及五个可点击跳转对应页的测验胶囊（测验 1 至测验 5，显示未答/正确/错误状态）。尚未作答时显示「0 / 5」与「还有五道随堂测验等你挑战。」按钮：「重做未掌握题目」（跳至首个答错或未答题；满分 5/5 时隐藏）与「重置我的进度」文字按钮（经行内二次确认后清空答案、代码与批注）。要点总结：「插入排序每次把一本书并入有序区，让有序部分一点点长大。」「初始顺序决定工作量：八本书有序时 0 次移动，完全倒序要 28 次。」「数据有序，才让快速查找成为可能。」课后作业卡：顶部为双手整理卡片的摄影图，随后是「周二上课前：用这套方法手排十张卡片，再从完全倒序排一遍，记下两次移动次数带到课堂。」下节预告：「下一课：第 3 课，归并排序。周二晚 6:30。」答疑时间配小头像：「[INSTRUCTOR]，周四 17:30–18:15，3 号教室，烛街 14 号，[BRAND]。」
    布局：顶部通栏标题，下方三栏排布、间距 32px。左 30% 为得分模块与按钮；中 34% 为带等宽编号与 20% 透明度 1px Chalk 分隔线的要点列表；右 36% 为 Panel 浅色卡片配 Ink 文字，顶部 16:9 裁切摄影图，下方依次排布作业、下节预告与答疑时间。
    动效：仅标准翻页过渡，得分不做数字滚动动画。

## 素材
- 图片：下载 https://media.vibefather.ai/assets/979b73ac-0de6-4168-9126-974bb813156d/lesson-desk.webp 至 `public/images/lesson-desk.webp`。Alt：「绿色黑板前的橡木课桌上叠放着素面布装书与粉笔」。用于第 1 页。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：下载 https://media.vibefather.ai/assets/979b73ac-0de6-4168-9126-974bb813156d/instructor.webp 至 `public/images/instructor.webp`。Alt：「站在绿色黑板前的课程讲师背影」。用于第 1 页、大纲底部与第 12 页。虚构人物，作为使用者自身照片的占位示例。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：下载 https://media.vibefather.ai/assets/979b73ac-0de6-4168-9126-974bb813156d/uneven-shelf.webp 至 `public/images/uneven-shelf.webp`。Alt：「木质书架上高低错落、毫无顺序的素面书籍」。用于第 2 页。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：下载 https://media.vibefather.ai/assets/979b73ac-0de6-4168-9126-974bb813156d/arranging-cards.webp 至 `public/images/arranging-cards.webp`。Alt：「橡木书桌上一双手正将空白索引卡排成一行」。用于第 12 页课后作业卡。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图像：代码绘制为原创内联 SVG 或 CSS：所有柱条与图解、标题下划线、纸胶带、粉笔肌理、品牌方形小标与 favicon，不使用额外图片文件。
- 图标：通过 npm 安装 `lucide-react` (ISC)：`PanelLeftClose`、`PanelLeftOpen`、`Presentation`、`Shapes`、`CircleHelp`、`Code`、`Flag`、`Check`、`X`、`Play`、`Pause`、`Pen`、`Pencil`、`Highlighter`、`Eraser`、`Undo2`、`Trash2`、`Link2`、`Keyboard`、`Maximize`、`ChevronLeft`、`ChevronRight`、`ArrowRight`、`RotateCcw`、`GripVertical`、`ChevronUp`、`ChevronDown`、`Menu`。
- 字体：通过 Fontsource npm 包自托管并在 `src/main.tsx` 中导入：`@fontsource-variable/fraunces`、`@fontsource/atkinson-hyperlegible` (400, 700)、`@fontsource-variable/jetbrains-mono`，均为 OFL-1.1。
- 素材清单：在项目根目录创建 `ASSETS.md`，列出每个第三方文件的路径、来源 URL、作者与许可证。上述四张摄影图署名「Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template」，同时登记字体包（OFL-1.1）与 `lucide-react`（ISC）。

## 禁忌事项
- 无后端：严禁服务端代码、API 路由、数据库、认证、第三方 API 或对外提交的表单。测验答案、代码与批注均留存在 `localStorage`。
- 严禁使用 CDN `<script>` 或 `<link>` 标签、统计分析或运行时网络请求。所有图片必须下载到项目本地，严禁盗链。
- 通过 Fontsource 自托管全部字体。严禁从 `fonts.googleapis.com`、`fonts.gstatic.com`、Adobe Fonts 或其他 CDN 加载，严禁使用商业课堂或手写字体。
- 通过单条命令构建静态文件到 `dist/` 并使用相对资源路径（`base: './'`）。不得包含 source map 或 `src/`，确保 `dist/` 小于 20 MB。
- 站内导航统一使用 `./index.html` 上的哈希路由，严禁使用裸目录路径。
- 在 1440x900 与 390x844 下零控制台报错。学习者代码报错必须被捕获并展示在幻灯片控制台内，绝不可泄漏到页面控制台。
- 代码沙盒 iframe 严禁配置 `allow-same-origin`、网络访问或访问父页面的权限。
- 严格遵循 `prefers-reduced-motion`：移除过渡、脉冲、绘制入场与分步器自动播放。
- 严禁添加着陆页、营销首屏、定价区、注册流程或启动屏。应用打开即直达课件。
- 严禁出现任何现有演示工具、幻灯片框架或答题平台的 Logo、产品名、默认主题或样板布局。
- 严禁做成综艺抢答风测验：不要颜色+形状配对、彩色答题瓷砖、大厅或领奖台界面、倒计时、排行榜、吉祥物或音效。作答前所有选项外观必须一致。
- 严禁抄袭真实教材、网课、学校大纲或已出版讲义中的文案、图解或习题。全部教学内容均为原创虚构。
- 严禁使用真实学校、校徽、考试机构标识或真实教师信息。讲师与机构均须虚构。
- 严禁使用能识别出特定代码编辑器或在线演练场的主题、图标与品牌元素。必须使用本提示词定义的原创语法高亮主题。
- 严禁使用学习类 App 的吉祥物、角色插画或标志性绘图。所有图解均使用本模板专属的 SVG 或 CSS 绘制。
- 严禁使用 lorem ipsum。除 Marker 外不得增加新的强调色：Mint 与 Clay 仅限反馈与语法高亮，Sky 仅限批注。
- 不做 SEO 堆砌：带 [BRAND] 的简洁标题与 favicon 即可。除可选的 [CREDIT] 链接外，站内任何位置不得提及 VibeFather。全部文案保持自然流畅的原创中文表达。

---
— Prompt by VibeFather · https://vibefather.ai/t/interactive-lesson-slides · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
