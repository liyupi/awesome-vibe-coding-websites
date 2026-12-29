> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 复古黄铜滚筒地震仪实验室

请严格按照以下规范构建本网站。将文中的 `[VARIABLES]` 替换为你自己的内容，其余视觉、布局与交互细节保持不变。

## 简介
一座为 [BRAND]（[MODEL_NO]，台站 [STATION_CODE]）打造的博物馆级拟物机械滚筒模拟地震仪工作室：核心搭载实时 Canvas2D 走纸档案纸筒与猩红毛细墨水记录笔，基于物理阻尼模型实时描记 P 波、S 波与面波震颤，配备可旋转滚花黄铜旋钮（增益、阻尼、滚筒转速、震级、震源深度）、点击即触发的微震冲击锤、交互式地壳震源剖面图、实时修订麦加利烈度（MMI）台账、纯代码 Web Audio 机械音效引擎以及离线高 DPI 地震记录纸带 PNG 导出功能。

- 目标受众：设计工程师、拟物触感交互（Tactile UI）爱好者、地球物理教学人员、学生以及钟爱模拟实验室精密仪器的开发者。
- 核心目标：打造一台开箱即玩、物理逻辑自洽的浏览器精密仪器，让每一枚黄铜旋钮、机械拨杆、墨水笔迹、声学反馈与导出的档案记录纸带都具备真实机械手感与科学可信度。
- 整体调性：博物馆级机电精密感、温润触感交互、档案级清晰度与科学权威性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/playfair-display (OFL-1.1)、@fontsource/ibm-plex-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态资源在任意相对子路径下正常加载且不生成 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/playfair-display`（600、700）、`@fontsource/ibm-plex-sans`（400、500、600）与 `@fontsource/ibm-plex-mono`（400、500、600），并映射为 Tailwind 的 `serif`、`sans` 与 `mono` 字体家族。
  - 将阻尼谐振子物理模型与 P 波/S 波/面波波形发生器封装在 `src/seismoEngine.ts`，Web Audio 过程式音效合成封装在 `src/audioEngine.ts`，高 DPI 档案级 PNG 导出封装在 `src/exportStrip.ts`，全部台站文案、断层预设与麦加利烈度表集中存放在 `src/content.ts`。
  - 严格将 Web Audio `AudioContext` 初始化置于首次用户手势之后，默认音量保持柔和舒适，并在顶部面板常驻清晰可见的黄铜静音/开启切换开关。
  - 页面挂载时向滚筒环形缓冲区预置逼真的历史回绕记录曲线与初始标定波包，使首屏加载瞬间即可看到丰富且正在运行的滚筒波形。
  - 完整遵循 `prefers-reduced-motion`：禁用机箱微震抖动并切换为利落步进波形刻度，同时保留全部交互触发与 PNG 导出功能。

## 变量
- `[BRAND]` — 仪器制造厂或地球物理观测机构名称（默认：「奥尔德·万斯地球物理仪器」）。铭刻于铆接拉丝黄铜铭牌及导出 PNG 记录带页眉。
- `[MODEL_NO]` — 仪器型号编号（默认：「MK-IV 型滚筒记录仪」）。显示于品牌铭牌旁侧与仪器校准元数据中。
- `[STATION_CODE]` — 地震观测台站呼号与位置（默认：「AV-04 · 火山口岭观测室」）。印制在实时滚筒记录纸边栏、遥测边框与导出 PNG 图纸上。
- `[DEFAULT_FAULT]` — 控制台默认预载的地质断层震源场景（默认：「浅源走滑断层（M 4.8）」）。高亮显示为控制台默认脉冲预设。
- `[CALIBRATION_NOTE]` — 仪器机械标定铭文（默认：「摆周期 1.0s · 走纸 60 mm/min」）。镌刻于底部黄铜底座及导出的档案地震图页脚。
- `[CREDIT]` — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/analog-seismograph-drum-recorder-lab（默认：开启；删除此行可移除）。

以下「页面与区块」中的示例文案均按默认变量编写。若替换为其他变量值，请同步改写全部标题、段落、标签与图表文案——保持相近字数、调性与结构；布局、配色、字体与动效严格沿用本规范。
请将全部文案、路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/analog-seismograph-drum-recorder-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
