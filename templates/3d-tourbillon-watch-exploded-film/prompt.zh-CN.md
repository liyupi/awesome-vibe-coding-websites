> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 陀飞轮腕表爆炸分解影片

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造一个令人惊叹、博物馆级的纯代码 Three.js 3D 机械陀飞轮微距影片与爆炸拆解工作室，展示 '[CALIBER_NAME]'（'[BEAT_RATE]'、'[JEWEL_SPEC]'）。整体构图仿照日内瓦高级制表暗室微距影片控制台（`#0B0C0F` 天鹅绒黑曜石、`#15171D` 拉丝石板控制件、温暖 `#D6A65B` 18k 玫瑰金/黄铜金属光泽、`#3B82F6` 火焰蓝钢螺丝、`#E11D48` 半透明合成红宝石轴承），完全以 Three.js 程序化几何体构建一个真正的 **8 层机械钟表机芯**，并配合合成 PMREM 影棚柔光箱反射，让每一处倒角桥板、轮齿和拉丝斜面都奢华闪耀：(1) **真正的程序化渐开线齿轮与陀飞轮机构**——数学拉伸成型的带齿齿轮，带辐条镂空（`Center Wheel`、`Third Wheel`、`Fourth Wheel`、`Escape Wheel`、`Mainspring Barrel`），一个铰接的**旋转飞行陀飞轮框架**，内含带微调螺丝的摆动**摆轮**与盘绕螺旋**游丝**，以及摇摆的**擒纵叉**，日内瓦波纹桥板（程序化 CanvasTexture 罗纹 + 凹凸贴图！），开槽火焰蓝钢螺丝，倒角红宝石轴承座，镂空剑形指针，倒角蓝宝石水晶镜面与展览底盖——全部以真实耦合的运动学比例旋转！；(2) **自动化 18 秒微距电影导演与 `0%–100%` 爆炸拆解**——流畅的多幕影片编排（`0–4s Macro Cage Close-Up`、`4–9s Orbiting Vertical Exploded Disassembly 0%→100%`、`9–14s Low-Angle Layer Inspection Pass`、`14–18s Silky Reassembly & Hero Reveal`），带交互式**爆炸滑块（`0%–100%`）**、播放/暂停/拖动传输控制、慢动作微距模式（`0.1x / 0.25x / 1x`），以及手动环绕 vs 导演影片相机切换；(3) **交互式 8 层机芯检查器与标注 HUD**——点击或单独显示 8 个机械层中的任意一层（`01 Sapphire Crystal & Bezel`、`02 Hands & Chapter Ring`、`03 Upper Côtes de Genève Bridges`、`04 Flying Tourbillon Cage & Balance`、`05 Escapement & Gear Train`、`06 Mainspring Barrel`、`07 Mainplate & Ruby Bearings`、`08 Exhibition Caseback`），在 3D 中高亮该层并读取精确的机械规格（齿数、齿轮比、材料合金、功能）；(4) **同步程序化 Web Audio 擒纵滴答引擎**——合成真实清脆的金属瑞士杠杆双脉冲机械滴答声（`unlock + impulse + drop` 滤波金属瞬态！），锁定到可选节拍频率（`18,000 vph / 2.5Hz`、`21,600 vph / 3.0Hz`、`28,800 vph / 4.0Hz`、`36,000 vph / 5.0Hz Hi-Beat`），带交互式声学脉冲示波器 + 静音切换；(5) **4 种高级制表饰面**（`18k Rose Gold & Anthracite`、`Brushed Titanium & Blued Steel`、`Champagne Brass & Obsidian`、`Platinum & Ice Sapphire`）；以及 (6) **真正的离线影片与图版导出**——真实 `MediaRecorder` **18 秒 60fps `.webm` 微距电影影片**（带同步机械滴答音频！）、2x 高 DPI 标注钟表海报 `.png`，以及 JSON 配置。

- 受众：奢华腕表爱好者、钟表品牌、3D 创意总监、机械工程教育工作者和工业设计师。
- 目标：交付一个令人难忘、令人瞠目结舌的纯代码 3D 机械陀飞轮微距影片工作台，其金属光泽、啮合齿和爆炸编排可与离线光线追踪广告相媲美。
- 基调：日内瓦高级制表专著电影：静谧黑曜石的虔敬感、明亮拉丝金与蓝宝石反射、锐利无比的机械真实感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/ 下构建 14+ 个模块化 TypeScript 文件（horologyTypes.ts、gearGeometry.ts 程序化 ExtrudeGeometry 渐开线轮廓直齿轮构建器，带辐条镂空、倒角、轴心小齿轮、螺旋游丝 TubeGeometry 与开槽螺丝头、materialsPbr.ts 合成 Three.js PMREM 柔光箱影棚环境贴图 + 程序化 Côtes de Genève 波浪纹、perlage 圆形打磨与太阳放射拉丝金属 CanvasTextures + 半透明红宝石与蓝宝石 MeshPhysicalMaterials、tourbillonCaliber3d.ts 组装全部 8 个可垂直爆炸的机械层，带数学耦合的齿轮旋转与正弦摆轮振荡、filmChoreography.ts 18s 平滑样条相机与爆炸系数导演时间线、escapementAudio.ts 程序化 Web Audio 机械滴答双脉冲合成器，同步到可选择的 vph 节拍率与实时振幅包络、webmExporter.ts MediaRecorder 60fps 捕获）、src/presets/（editions.ts）、src/store/（watchStore.ts）、src/components/（TopBar.tsx、MacroViewport3D.tsx、LayerExplorerRail.tsx、CinemaTimelineBar.tsx、CaliberInspector.tsx、ExportModal.tsx）和 src/exporters/（exportFilm.ts）。
  - 打开时预先定位到一个戏剧性的标志性微距帧（`t = 7.2s`，Explode `58%` 处于拆解中途，动态 3/4 微距角度），使第 1 帧立即展示悬浮分离的层：闪亮的辐条玫瑰金渐开线齿轮、Côtes de Genève 桥板、火焰蓝螺丝、发光的深红红宝石轴承座，以及旋转的镂空陀飞轮框架！
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下彻底验证全部 4 种金属饰面、Explode 0%→100% 拖动、单独查看机芯层、Beat Rate 切换、播放 18s Director Film 和 Export 模态框，确保零 WebGL/控制台错误。

## 变量
- [BRAND] — 制表世家名称（默认：“Calibre Atelier”）。虚构的奢华制表工作室名称
- [CALIBER_NAME] — 主打机芯型号名称（默认：“Calibre V-09 Flying Tourbillon”）。机械机芯型号标题
- [BEAT_RATE] — 擒纵频率徽标（默认：“28,800 vph · 4.0 Hz”）。振荡频率显示
- [JEWEL_SPEC] — 宝石与动力储存说明行（默认：“33 Ruby Jewels · 72h Reserve”）。制表技术说明文字
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-tourbillon-watch-exploded-film（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-tourbillon-watch-exploded-film?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
