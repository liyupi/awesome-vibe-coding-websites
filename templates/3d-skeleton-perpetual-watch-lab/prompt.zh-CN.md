> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 镂空万年历陀飞轮腕表实验室

请严格按照下方规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余设计、布局与交互细节全部保持一致。

## 简介
为高级制表世家 '[MAISON_NAME]' 打造博物馆级 **Three.js 3D 高级制表镂空万年历陀飞轮腕表与爆炸拆解机芯实验室**，呈现表款 '[WATCH_MODEL]'（机芯编号 '[CALIBER_CODE]'），表背镌刻铭文 '[ENGRAVING_TEXT]'。整体配色营造日内瓦顶级制表工坊的深邃奢华氛围（`#0A0B0E` 黑曜绒幕影棚背景、`#15171E` 深色拉丝玄岩 HUD 浮层、`#D4A76A` 温润 18K 玫瑰金与黄铜轮系、`#C81D4E` 人造红宝石轴承、`#2D5DA1` 烤蓝精钢螺钉与指针、`#F3EFE6` 利落象牙白衬线标签）。代码架构拆分 24+ 个模块化 TypeScript 文件：（1）**精密 3D 机械腕表与真实啮合齿轮系**——精雕圆形表壳配拉丝表侧、阶梯表圈、坑纹表冠、弧形表耳、穹顶蓝宝石表镜、饰有日内瓦波纹的镂空夹板、**12+ 枚按数学锁死齿比旋转的程序化渐开线黄铜/精钢齿轮**、实时运转的 **60 秒飞行陀飞轮框架**（内置 4Hz 往复摆轮与螺旋游丝）、人造红宝石轴眼、烤蓝宝玑指针、月相盘，以及可清晰观赏 `[ENGRAVING_TEXT]` 铭文的透底蓝宝石表背；（2）**丝滑 Z 轴爆炸剖视（`0%–100%`）**——沿中轴线平稳分离表镜、指针、刻度圈、上夹板、齿轮系、陀飞轮组件、主夹板与表背，并支持开关部件标注针；（3）**4 种贵金属表壳材质与 5 组微距制表机位**——`18K 玫瑰金`、`拉丝钛金属`、`铂金烤蓝`、`黑曜陶瓷`；机位含 `表盘主景`、`陀飞轮微距`、`轴测爆炸`、`透底机芯`、`表冠侧影`；（4）**实时动力储存、时间倍率（`1x / 60x / 600x`）与 28,800 vph 擒纵 Web Audio 声效**——点击 `旋转上链` 可转动表冠，伴随清脆棘轮上链声回充 72h 动力储存指示表；（5）**15s 机芯影院 `.webm` 视频与 2x 微距棚拍 PNG 导出**。

- 受众：奢侈品品牌、3D 工业设计师、高级腕表藏家，以及以精密 WebGL 机械建模为基准标杆的创意开发者。
- 目标：在首帧即呈现令人惊叹的金属 PBR 镜面高光与真实咬合运转的陀飞轮齿轮几何结构。
- 语气：瑞士高级制表工艺美学：黑曜绒幕质感、璀璨玫瑰金黄铜齿轮、深红宝石轴承与手术级机械精密感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 调用。
- 工程配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包引入 @fontsource/cormorant-garamond (600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 组织 24+ 个模块化文件，划分如下：src/horology/（gearGeometry.ts 真实渐开线齿形挤出齿轮与轮辐生成器、tourbillonCage.ts 旋转陀飞轮框架 + 往复摆轮 + 游丝 + 红宝石轴承、watchCase.ts 表壳/表圈/表耳/表冠/蓝宝石表镜/表带/表背铭文、studioEnv.ts 程序化 PMREM 高反差制表柔光箱环境贴图以呈现璀璨金属 PBR 反光、caliberEngine.ts 负责 pixelRatio <= 1.5 的 Three.js 主控器、OrbitControls、0-100% 爆炸 Z 轴分层与 5 组微距机位）、src/audio/（escapementAudio.ts 基于 Web Audio 合成 28,800 vph 擒纵滴答声与表冠上链棘轮声）、src/exporters/（exportHorology.ts 15s WebM 成片与 2x 微距 PNG 导出）以及 src/components/（HorologyHeader.tsx、CaliberViewport.tsx、AssemblyDock.tsx、SpecDrawer.tsx）。
  - 使用程序化 PMREM 棚拍柔光箱环境贴图，确保每一道玫瑰金与精钢倒角在加载即熠熠生辉；默认以略微倾斜的 3/4 微距透视进入「表盘主景」机位，完整展现旋转陀飞轮与啮合黄铜齿轮系。
  - 当 WebGL2 不可用时提供精绘 Canvas2D 降级视图；全程零控制台报错、零公历年份、零 <a href='./'> 链接。

## 变量
- [MAISON_NAME] — 制表世家名（默认：「梵蒙制表坊」）。虚构的高级制表世家品牌名称
- [CALIBER_CODE] — 机芯编号（默认：「CAL. VM-904」）。镌刻于机芯夹板上的参考型号编号
- [WATCH_MODEL] — 腕表系列名（默认：「镂空陀飞轮典藏」）。展示在顶栏与技术规格卡中的表款系列名称
- [ENGRAVING_TEXT] — 表背镌刻铭文（默认：「日内瓦印记 · 34 颗宝石轴承」）。镌刻在透底摆陀与夹板上的铭文内容
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-skeleton-perpetual-watch-lab（默认：保留；删除此行即可移除）

下方「页面与区块」中的示例文案按默认值编写。如果你替换了变量值，请同步改写所有标题、段落、标签与画面文案，并保持相近字数、语气与结构；布局、色彩、字体与动效规范保持不变。
请将所有页面文案、素材路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-skeleton-perpetual-watch-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
