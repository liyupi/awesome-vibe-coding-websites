> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 触感物理交互 UI 实验场

请严格按照下方规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余设计、布局与交互细节全部保持一致。

## 简介
打造一个极具触感反馈的工业极简风 **弹簧物理与触觉交互 UI 实验场**（'[LAB_NAME]'），集中呈现 **16 个由统一实时弹簧-质量-阻尼物理引擎驱动的交互组件**。整体配色致敬瑞士精密硬件与迪特·拉姆斯式温润工业美学（`#EFECE6` 哑光暖调原铝工作室底色、`#FAF9F6` 素白陶瓷组件卡片、`#141518` 阳极深墨主文字、`#E85D04` 国际安全橙高亮点缀、`#1E2026` 阳极深灰硬件凹槽、`#10B981` 实时遥测翠绿指示灯）。代码架构拆分 22+ 个模块化 TypeScript 文件：（1）**共享弹簧-质量-阻尼引擎与实时调参顶栏**——简洁利落的吸顶工业控制工作台，内置 `[LAB_NAME]`、4 档一键手感预设（`干脆`、`弹跳`、`沉稳`、`丝滑`）、实时 `刚度` / `阻尼` / `质量` 滑块、精致迷你 SVG **实时脉冲响应曲线**（`x(t)` 超调可视化图）以及机械音效开关；（2）**4 列展陈网格中的 16 个可把玩物理组件**——`01 磁吸响应按钮`（'[MAGNET_CTA]' 随指针平滑吸附并具备弹性回弹）、`02 可抛甩弹簧卡片堆`（拖拽并向任意方向甩出卡片，携带旋转惯性循环切换）、`03 惯性棘轮滚轮选择器`（纵向拨动滚轮具备动量滑行与清脆棘轮刻度音效）、`04 配重机械拨杆开关`（带厚重弹簧咔哒归位感的工业闸刀开关）、`05 重力流体进度条`（拖动滑块时液面弯月面随波动物理真实晃动）、`06 拉丝金属 3D 倾角胸牌`（镌刻 '[BADGE_OWNER]' / '[BADGE_ROLE]' 的阳极氧化铝通行证，具备实时镜面高光反射与 3D 弹簧倾斜）、`07 弹性橡皮筋滑块`（超出端点时呈现拉扯阻力与弹性回缩）、`08 磁吸轨道程序坞`、`09 声学波形拖拽条`、`10 旋转保险箱密码盘`、`11 弹簧蓄力手风琴`、`12 机械键帽密码键盘`、`13 弹性气泡按压矩阵`、`14 全息箔光票券`、`15 钟摆拉绳开关` 与 `16 惯性吸附轮播`；（3）**组件参数检查弹窗**——点击任意卡片上的 `代码` 图标即可一键复制当前调校后的弹簧参数（`stiffness / damping / mass`）、React Hook 代码片段及 AI 生成提示词。

- 受众：痴迷于细腻触感 UI 手感的交互设计师、创意技术专家与前端工程师。
- 目标：让访客沉浸式把玩 16 个即时响应的物理组件数分钟，并在直观操作中掌握弹簧物理参数的调校规律。
- 语气：博朗（Braun）式触感硬件温度：哑光陶瓷展台、安全橙点缀、听得见的机械精密感，绝无冗余修饰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 调用。
- 工程配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入 @fontsource/space-grotesk (500, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 组织 22+ 个模块化文件，划分如下：src/physics/（springSolver.ts 限幅固定步长 RK4/半隐式弹簧 Hook 与 impulseCurve.ts 实时 SVG 响应曲线）、src/audio/（hapticAudio.ts 基于 Web Audio 合成机械开关、棘轮刻度、键帽闷响与气泡弹破声）、src/widgets/（16 个独立物理组件文件）、src/data/（widgetMeta.ts 代码片段与 AI 提示词数据）以及 src/components/（PhysicsBenchBar.tsx、WidgetTile.tsx、CodeCopyModal.tsx）。
  - 对物理时间步长做上限钳位 `dt <= 0.032`，确保每个组件首屏加载即处于干净利落的静止基准态，且 1440x900 首屏内完整框显前 8 个核心组件。
  - 零控制台报错、零公历年份、零真实商业商标，且不得出现任何 <a href='./'> 链接。

## 变量
- [LAB_NAME] — 实验场品牌名（默认：「动感工坊」）。虚构的交互物理工作室名称
- [BADGE_OWNER] — 3D 金属胸牌姓名（默认：「陈默」）。镌刻在 3D 拉丝金属工牌上的虚构工程师姓名
- [BADGE_ROLE] — 3D 金属胸牌头衔（默认：「交互实验室 · 018」）。镌刻在 3D 金属通行证上的副标题
- [MAGNET_CTA] — 磁吸按钮文案（默认：「拉动并释放」）。标志性磁吸主按钮上的交互文案
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/tactile-physics-ui-playground（默认：保留；删除此行即可移除）

下方「页面与区块」中的示例文案按默认值编写。如果你替换了变量值，请同步改写所有标题、段落、标签与画面文案，并保持相近字数、语气与结构；布局、色彩、字体与动效规范保持不变。
请将所有页面文案、素材路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/tactile-physics-ui-playground?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
