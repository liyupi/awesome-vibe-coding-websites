> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 陀飞轮腕表爆炸分解影片

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [BRAND] 打造一座令人惊叹的博物馆级纯代码 Three.js 3D 机械陀飞轮微距影像与爆炸分解工作台，展示「[CALIBER_NAME]」（「[BEAT_RATE]」、「[JEWEL_SPEC]」）。整体视觉如同日内瓦高级制表暗房微距影像控制台（`#0B0C0F` 丝绒黑曜石、`#15171D` 拉丝岩灰面板、温润的 `#D6A65B` 18K 玫瑰金/黄铜金属光泽、`#3B82F6` 烤蓝钢螺钉、`#E11D48` 半透明人造红宝石轴承），完全使用 Three.js 程序化几何与合成 PMREM 影棚柔光箱环境反射构建真实的 **8 层机械制表机芯**，让每一处倒角夹板、齿轮齿廓与拉丝斜棱都绽放奢华质感：
(1) **真实程序化渐开线齿轮与陀飞轮机构** — 经数学公式挤出的带辐条镂空齿廓齿轮（`中心轮 Center Wheel`、`三轮 Third Wheel`、`四轮 Fourth Wheel`、`擒纵轮 Escape Wheel`、`发条盒 Mainspring Barrel`），精密联动的 **旋转飞行陀飞轮框架**（内置带微调砝码螺钉的往复摆动 **摆轮 Balance Wheel**、螺旋卷绕 **游丝 Hairspring** 与往复拨动 **擒纵叉 Pallet Fork**），日内瓦波纹（Côtes de Genève）夹板（程序化 CanvasTexture 纹理与凹凸贴图！），一字槽烤蓝钢螺钉、倒角红宝石轴承套筒、镂空剑形指针、斜切蓝宝石表镜与透底表背——全部齿轮均按真实传动比实时耦合运转！
(2) **18 秒自动微距导演影片与 `0%–100%` 爆炸分解** — 流畅的多幕影片运镜编排（`0–4s 陀飞轮框架微距特写`、`4–9s 环绕垂直爆炸分解 0%→100%`、`9–14s 低角度逐层巡检掠影`、`14–18s 丝滑复位合拢与主视觉定格`），配备交互式 **爆炸滑块（`0%–100%`）**、播放/暂停/拖拽时间轴、微距慢动作模式（`0.1x / 0.25x / 1x`），以及「导演运镜」与「自由微距环绕」切换；
(3) **交互式 8 层机芯检视器与 3D 标注 HUD** — 点击或独显全部 8 层机械组件中的任意一层（`01 蓝宝石表镜与表圈`、`02 指针与刻度圈`、`03 上层日内瓦纹夹板`、`04 飞行陀飞轮框架与摆轮`、`05 擒纵机构与轮系`、`06 发条盒组件`、`07 主夹板与红宝石轴承`、`08 透底表背`），在 3D 舞台中高亮呈现并查阅精确机械参数（齿数、传动比、合金材质、核心功用）；
(4) **同步程序化 Web Audio 擒纵滴答声引擎** — 合成清脆逼真的瑞士杠杆式双冲量金属机械滴答声（`释放 unlock + 传冲 impulse + 落锁 drop` 滤波金属瞬态！），严格锁定可选振频档位（`18,000 vph / 2.5Hz`、`21,600 vph / 3.0Hz`、`28,800 vph / 4.0Hz`、`36,000 vph / 5.0Hz 高频`），附实时声学脉冲示波器与静音开关；
(5) **4 套高级制表饰面方案**（`18K 玫瑰金与曜石炭灰`、`拉丝钛金属与烤蓝钢`、`香槟黄铜与黑曜石`、`铂金与冰蓝宝石`）；
(6) **真实离线影片与图版导出** — 基于真实 `MediaRecorder` 导出 **18 秒 60fps `.webm` 微距影片**（内嵌同步机械滴答音轨！）、2 倍高分标注制表图版 `.png` 以及 JSON 配置文件。

- 目标受众：高级腕表藏家与爱好者、制表品牌、3D 创意总监、机械工程教育者与工业设计师。
- 核心目标：打造一座令人过目难忘的纯代码 3D 机械陀飞轮微距影片工作台，其金属光泽、齿轮啮合精度与爆炸分解运镜媲美离线光线追踪商业大片。
- 语气风格：日内瓦高级制表专著影像感——静谧的黑曜石敬畏氛围、流光溢彩的拉丝金与蓝宝石反光、锋利严谨的机械真实感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中本地打包纯拉丁子集 `@fontsource/cormorant-garamond` (500, 600, 700)、`@fontsource/plus-jakarta-sans` (400, 500, 600) 和 `@fontsource/jetbrains-mono` (400, 500)。
  - 架构 14 个以上模块化 TypeScript 文件，分布在：`src/engine/`（`horologyTypes.ts`；`gearGeometry.ts` 程序化 `ExtrudeGeometry` 渐开线直齿轮生成器，含辐条镂空、倒角、轴齿、`TubeGeometry` 螺旋游丝与一字槽螺钉头；`materialsPbr.ts` 合成 Three.js PMREM 柔光箱影棚环境贴图、程序化日内瓦波纹、鱼鳞纹（perlage）与太阳纹拉丝金属 `CanvasTexture` 以及半透明红宝石与蓝宝石 `MeshPhysicalMaterial`；`tourbillonCaliber3d.ts` 组装全部 8 层可垂直爆炸分解的机械组件，实现数学耦合齿轮旋转与正弦摆轮振荡；`filmChoreography.ts` 18 秒平滑样条机位与爆炸系数导演时间轴；`escapementAudio.ts` 随所选 vph 振频与实时振幅包络同步的程序化 Web Audio 双冲量机械滴答合成器；`webmExporter.ts` 60fps `MediaRecorder` 录制器）、`src/presets/`（`editions.ts`）、`src/store/`（`watchStore.ts`）、`src/components/`（`TopBar.tsx`、`MacroViewport3D.tsx`、`LayerExplorerRail.tsx`、`CinemaTimelineBar.tsx`、`CaliberInspector.tsx`、`ExportModal.tsx`）以及 `src/exporters/`（`exportFilm.ts`）。
  - 首帧默认预定位至极具戏剧张力的标志性微距画面（`t = 7.2s`，爆炸进度 `58%`，动态 3/4 微距视角半分解状态），打开即刻展现凌空悬停的镂空玫瑰金渐开线齿轮、日内瓦纹夹板、烤蓝钢螺钉、晶莹深红宝石套筒与旋转中的镂空陀飞轮框架！
  - 使用 Playwright 在 `1440x900`、`1920x1080`、`390x844` 移动端及 `prefers-reduced-motion` 条件下全面验证：全部 4 种金属饰面、爆炸滑块 `0%→100%` 拖拽、单层独显、振频切换、18 秒导演影片播放及导出弹窗，确保零 WebGL 与控制台报错。

## 变量
- [BRAND] — 制表工坊名称（默认值：「曜轮制表工坊」）。虚构高级制表工作室名称
- [CALIBER_NAME] — 旗舰机芯型号（默认值：「V-09 飞行陀飞轮机芯」）。机械机芯型号标题
- [BEAT_RATE] — 擒纵振频徽章（默认值：「28,800 vph · 4.0 Hz」）。摆轮振荡频率展示
- [JEWEL_SPEC] — 宝石轴承与动储说明（默认值：「33 颗红宝石轴承 · 72 小时动储」）。制表技术参数副标
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/3d-tourbillon-watch-exploded-film 的小号「Template by VibeFather」署名链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请据此重写每一条标题、段落、标签与图片说明——保持同等篇幅、语气与结构。布局、色彩、字体与动效保持不变。
请将所有文案、图片路径和链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-tourbillon-watch-exploded-film?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
