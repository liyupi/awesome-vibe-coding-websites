> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 按钮与控件视觉风格博物馆

请严格按照以下规范构建本网站。用你自己的内容替换方括号中的 [VARIABLES] 变量，其余视觉、交互与工程细节保持不变。

## 简介
构建一座编辑部级质感的**交互式按钮与 UI 控件视觉风格博物馆**（「[MUSEUM_NAME]」），跨越 **16 套个性鲜明、精雕细琢的视觉设计体系**，全景陈列 **5 类核心 UI 控件**（带「[BUTTON_LABEL]」文案的`主按钮`、`拨动开关`、`分段标签栏`、`精密范围滑块`以及展示「[METRIC_TITLE]」/「[METRIC_VALUE]」的`指标卡片`）。博物馆外框采用克制中性的展馆基调（`#F7F6F2` 展馆温石膏、`#FFFFFF` 标本纯白框体、`#111214` 档案炭黑主文字、`#5A5D66` 图录暖灰次级说明、`#D95D39` 策展朱红高亮色、`#0B0D12` 深嵌黑曜石暗色展台）。按 22 个以上模块化 TypeScript 文件组织架构：（1）**双轴视图切换器**——顶部策展栏支持在**按单一控件横向对比 16 种风格**（`按钮` | `开关` | `标签栏` | `滑块` | `卡片`——默认进入`按钮`视图，首屏即可在各自的浅色或深色原生展台上直接点击把玩 16 枚截然不同的 `[BUTTON_LABEL]` 按钮！）与**按风格浏览完整套件**（16 张内容饱满的风格展卡，每张同时包含全部 5 款协调联动的同风格控件）之间瞬时切换；（2）**16 套原生零套路风格引擎**——`液态玻璃`、`工业硬件`、`瑞士编辑部`、`陶土黏土`、`新粗野主义`、`日式和纸`、`液态镀铬`、`OLED 黑曜石`、`复古桌面`、`植物版画`、`荧光终端`、`包豪斯三原色`、`阳极氧化钛`、`孔版印刷油墨`、`极简素瓷`与`生物荧光 HUD`——每一套均具备专属 CSS 质感描绘、悬停与按压物理反馈、考究的字体搭配以及色板展示；（3）**材质拟真 Web Audio 音效合成器**——可一键开关的细腻声学反馈，精准对应各自材质（玻璃轻碰、触点微动开关、机械键帽、黄铜清脆滴答、宣纸轻叩）；（4）**风格检视与 Token 导出抽屉**——点击任意风格的「导出风格」按钮，即可在同一沙盒中联动试玩全部 5 款控件，查看色彩色卡与排版参数，并一键复制 **Tailwind v4 `@theme` CSS**、**Google 规范格式 `DESIGN.md`**、**组件 JSX/CSS** 或 **AI 风格提示词**！

- 目标受众：正在挑选标志性视觉美学的 UI 设计师、前端开发者、设计系统工程师与 Vibe Coder。
- 核心目标：让用户在同一批真实控件上并排感受全部 16 种风格的质感差异，轻松选定并导出高度一致的视觉语言。
- 视觉语气：瑞士博物馆档案级典雅框架，清晰托举 16 种鲜明、富于触感且一眼可辨的设计语言世界。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1), @fontsource/space-grotesk (OFL-1.1)
- 构建：`npm run build` → 输出纯静态文件至 `dist/`。无后端、无服务端代码、无外部 API 调用。
- 工程配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入 @fontsource/instrument-serif (400)、@fontsource/inter (400, 500, 600)、@fontsource/jetbrains-mono (400, 500) 与 @fontsource/space-grotesk (500, 700)。
  - 规划 22 个以上模块化文件，分布于 src/styles/（styleCatalog.ts 定义全部 16 套风格规范，涵盖色板、圆角、阴影、排版、材质音效档位与 Token 生成器；styleExporters.ts 生成 Tailwind v4 @theme、DESIGN.md 与 AI 风格提示词）、src/controls/（StyledButton.tsx、StyledToggle.tsx、StyledTabs.tsx、StyledSlider.tsx、StyledMetricCard.tsx，为全部 16 种风格逐一实现原生定制渲染）、src/audio/（materialAudio.ts 按材质类别合成 Web Audio 触感音效）以及 src/components/（MuseumHeader.tsx、ControlComparisonGrid.tsx、StyleKitGrid.tsx、StyleExportDrawer.tsx、LiveCopyInput.tsx）。
  - 默认落地页直接打开「按钮（16 种风格）」4x4 网格，确保 1440x900 首屏内至少有 8–12 枚截然不同的交互按钮即刻可点击，并配备实时文本输入框，可一键同步修改全部 16 枚按钮上的 `[BUTTON_LABEL]` 文案。
  - 零控制台报错、零公历年份、零真实公司商标名、零 <a href='./'> 链接。

## 变量
- [MUSEUM_NAME] — 博物馆名称（默认：「触感图谱馆」）。虚构的档案级 UI 风格博物馆名称
- [BUTTON_LABEL] — 示例按钮文案（默认：「启动项目」）。统一渲染在全部 16 款风格按钮标本上的文案
- [METRIC_TITLE] — 示例指标卡片标题（默认：「单帧耗时」）。全部 16 款风格指标卡片内展示的数据项名称
- [METRIC_VALUE] — 示例指标卡片数值（默认：「6.4 ms」）。全部 16 款风格指标卡片内展示的实时读数
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/button-control-styles-museum（默认：保留；删除本行即可移除）

下方「页面与区块」中的文案均按默认值撰写。如果你替换了自定义值，请按同等篇幅、语气与结构同步改写每一处标题、段落、标签与画面文案；布局、色彩、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续直接替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/button-control-styles-museum?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
