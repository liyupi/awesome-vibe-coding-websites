> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 科幻战术 3D 竞技场 HUD 模拟

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [TITLE_NAME] 构建一个令人惊叹的纯代码 Three.js 科幻战术 3D 竞技场 HUD 模拟，场景设定在 '[SECTOR_LABEL]'（'[MODE_BADGE]'、'[HUD_TAG]'）。打造一条电影感十足的暗黑粗野主义科幻战斗走廊（`#07090E` 深邃氛围，青色 `#00F0FF` 与琥珀绯红 `#FF3355` 自发光建筑灯带在潮湿的深色钢板地面上反射，倾斜的混凝土肋条，装甲齐腰掩体屏障，以及远处的反应堆核心景观）：(1) **精细的第一人称程序化武器视图模型** —— 多部件雕刻式 Three.js 能量卡宾枪锚定在摄像机装置上，带有细微的呼吸摆动、干脆的弹簧后坐力回弹、发光的自发光热线圈、动态点光源枪口闪光、明亮的束流/弹丸曳光，以及 3 种可选择的武器模式（`Pulse Carbine` 快速青色弹丸、`Rail Lance` 穿透性高能琥珀光束、`Arc Scatter` 三连等离子爆发）；(2) **动画巡逻哨兵无人机与物理破坏** —— 漂浮的装甲六边形哨兵无人机，带有发光光学核心、扫掠扫描锥、受击时的护盾涟漪反馈，以及被击落时令人满足的多碎片爆炸 + 重力弧线火花粒子（自动无缝重生，让动作永不中断！）；(3) **双模式：`20s Cinema Trailer Director` + `Interactive Playable Range`** —— 默认平滑进入一段令人兴奋的 20 秒自动化战术预告片序列（倾斜走廊滑行、清晰的目标锁定、后坐力爆发、半空无人机碎裂、战术换弹节拍），并允许一键切换到 `Interactive Mode`，在该模式下移动鼠标可平滑地在走廊中瞄准准星（没有强制指针锁定的陷阱！），点击可发射实弹以累积连击倍率；(4) **锐利清晰的叙事化战术 HUD** —— 干净利落的 Canvas/SVG 叠加层，显示动态扩张准星 + 红色命中确认 `X` 闪烁、左上角实时旋转雷达小地图追踪实际 3D 无人机坐标、左下角护盾完整性弧、右下角弹匣与武器切换器（`1 / 2 / 3`），以及右上角连击分数与竞技场灯光预设（`Cyan Conduit`、`Amber Lockdown`、`Ultraviolet Vault`）；(5) **程序化科幻音频（Web Audio）** —— 有力的频率扫掠激光/轨道炮爆炸声、清脆的触觉命中确认啁啾声、低音爆炸重击声，以及脉动的暗黑合成波战斗配乐（带静音切换）；以及 (6) **真正的离线游戏片段 WebM 与 2x HUD 截图导出** —— 将组合的 3D 竞技场 + 叙事化 HUD + SFX 干净地录制为可播放的 `.webm` 预告片片段！

- 受众：游戏开发者、WebGL 工程师、科幻 UI/HUD 设计师和互动创作者。
- 目标：展示纯代码 Three.js 实时战斗、光照、武器手感与叙事化 HUD 打磨的巅峰水准，首次加载即如 AAA 游戏预告片，并让用户立即射击或导出 WebM 片段。
- 基调：高肾上腺素的 neo-brutalist 科幻：锐利的叙事化 HUD 几何、潮湿金属上的霓虹反射、 visceral 后坐力。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/chakra-petch（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/chakra-petch（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/arena/ 下构建 14+ 个模块化 TypeScript 文件（corridorBuilder.ts 模块化粗野主义科幻大厅，带程序化湿润金属地板纹理、发光自发光天花板灯带、掩体立柱和 3 种灯光主题；weaponRig.ts 程序化 3 模式第一人称能量武器，带弹簧后坐力、散热口和枪口闪光；droneManager.ts 巡逻的六边形哨兵无人机、命中闪光、碎片残骸和重力火花；tracers.ts 激光束和等离子弹管理器；arenaEngine.ts Three.js 60fps 循环，同时处理自动化 20s Cinema Trailer 编排和非锁定 Interactive Range 瞄准/射击）、src/audio/（combatAudio.ts Web Audio 武器爆炸声、命中确认提示音、无人机碎裂声和带 MediaStreamDestination 的暗色合成器律动）、src/exporters/（clipRecorder.ts 合成 3D 画布 + 战术 HUD 画布，实现真正的 .webm 导出）以及 src/components/（TopBar.tsx、TacticalViewport.tsx、DiegeticHud.tsx、ControlBar.tsx、ExportModal.tsx）。
  - 打开后立即以 Cinema Director 模式在一个令人振奋的动作帧上活跃呈现（无人机在湿润的霓虹走廊深处被照亮，流畅的能量卡宾枪举在右下方前景，清晰的叙事内准星 + 雷达 HUD 处于活动状态，激光曳光火花在半空中），以便初始 QA 截图看起来毫无疑问是 AAA 级！
  - 在 Playwright 中于 1440x900、1920x1080 和 390x844 移动端验证 Cinema 与 Interactive 模式、全部 3 种武器（1/2/3）、全部 3 种竞技场灯光预设、点击射击摧毁无人机、HUD 切换、Export WebM 模态框，以及零控制台错误。

## 变量
- [TITLE_NAME] — Arena 模拟品牌（默认：“VektorOps”）。虚构的战术模拟标题
- [SECTOR_LABEL] — Arena 扇区代码（默认：“CONDUIT 07 · TACTICAL ARENA”）。走廊环境标签
- [MODE_BADGE] — 体验模式（默认：“Cinema Director + Playable Range”）。双模式徽章
- [HUD_TAG] — 战术特性（默认：“3 Energy Weapons · Live Radar”）。战斗 HUD 徽章
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/sci-fi-tactical-3d-arena-hud-sim（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/sci-fi-tactical-3d-arena-hud-sim?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
