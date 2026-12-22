> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 科幻战术 3D 竞技场 HUD 模拟

请严格按照以下说明构建本网站。将文中的 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [TITLE_NAME] 打造一款令人惊叹的纯代码 Three.js 科幻战术 3D 竞技场 HUD 模拟系统，舞台设于「[SECTOR_LABEL]」（「[MODE_BADGE]」，「[HUD_TAG]」）。构筑电影级深色粗野主义科幻作战走廊（`#07090E` 深邃暗调氛围，青色 `#00F0FF` 与琥珀绯红 `#FF3355` 自发光建筑灯带倒映在湿润深色钢板地面上，配有斜切混凝土肋梁、齐腰装甲掩体以及远端反应堆核心远景）：（1）**高精度第一人称程序化武器视图模型**——锚定在摄像机骨架上的多部件雕塑感 Three.js 能量卡宾枪，具备细腻呼吸晃动、干脆利落的弹簧后坐力回弹、自发光散热线圈、动态点光源枪口火光、明亮光束/能量弹曳光，以及 3 种风格迥异的可切换武器模式（`脉冲卡宾` 高速青色光弹、`磁轨长枪` 高能穿透琥珀光束、`电弧散射` 三连等离子齐射）；（2）**动画巡逻哨兵无人机与物理碎裂效果**——悬浮式装甲六边形哨兵无人机，带有发光光学核心、扫描光锥、受击护盾波纹反馈，以及摧毁时极具爽感的碎片四散爆炸与受重力抛物线坠落的火花粒子（无缝自动重生，让战斗永不冷场！）；（3）**双模式：`20 秒电影预告片导演模式` + `可交互靶场实战模式`**——默认流畅启动令人血脉偾张的 20 秒自动化战术预告序列（走廊倾斜滑行、干脆目标锁定、连发后坐力点射、半空无人机爆裂、战术换弹节拍），同时支持一键切换至`可交互实战模式`，鼠标移动即可在走廊内顺滑瞄准准星（严禁强制浏览器指针锁定陷阱！），点击即可实时开火并累积连击倍率；（4）**锋锐沉浸式叙事战术 HUD**——清爽锐利的 Canvas/SVG 叠加层，呈现动态扩张准星 + 红色命中确认 `X` 闪烁、左上角追踪真实 3D 无人机坐标的实时旋转雷达小地图、左下角护盾完整度弧形槽、右下角弹匣计数与武器切换器（`1 / 2 / 3`），以及右上角连击得分与竞技场灯光预设（`青光导管`、`琥珀封锁`、`紫外金库`）；（5）**程序化科幻音效（Web Audio）**——冲击力十足的扫频激光/磁轨轰鸣、清脆触觉命中提示音、重低音爆炸闷响，以及脉动感暗黑合成波战斗配乐（附静音开关）；（6）**真实离线实机片段 WebM 与 2 倍高清 HUD 截图导出**——将 3D 竞技场画面、叙事 HUD 与音效无缝合成并录制为可播放的 `.webm` 预告短片！

- 目标受众：游戏开发者、WebGL 图形工程师、科幻 UI/HUD 设计师以及交互式内容创作者。
- 目标：展现纯代码 Three.js 实时战斗、光影反射、武器手感与叙事 HUD 的巅峰打磨，首屏加载即呈现 AAA 级游戏预告观感，并支持立即开火体验或导出 WebM 短片。
- 调性：高肾上腺素的新粗野主义科幻风：锋锐几何叙事 HUD、湿润金属上的霓虹倒影、极具实感的武器后坐力。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/chakra-petch (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入 @fontsource/chakra-petch（500、600、700）、@fontsource/inter（400、500、600）与 @fontsource/jetbrains-mono（400、500、600）。
  - 架构 14 个以上模块化 TypeScript 文件，分布于 src/arena/（corridorBuilder.ts 模块化粗野主义科幻走廊，含程序化湿润金属地面纹理、发光顶部灯带、掩体立柱与 3 套灯光主题；weaponRig.ts 程序化三模式第一人称能量武器，含弹簧后坐力、散热口与枪口火光；droneManager.ts 巡逻六边形哨兵无人机、受击闪烁、碎裂残骸与重力火花；tracers.ts 激光束与等离子光弹管理器；arenaEngine.ts Three.js 60fps 主循环，统筹 20 秒自动化电影预告编排与免锁定的交互靶场瞄准射击）、src/audio/（combatAudio.ts 基于 Web Audio 与 MediaStreamDestination 的武器开火、命中提示、无人机爆裂及暗黑合成器律动）、src/exporters/（clipRecorder.ts 合成 3D 画布与战术 HUD 画布以实现真实 .webm 导出）以及 src/components/（TopBar.tsx、TacticalViewport.tsx、DiegeticHud.tsx、ControlBar.tsx、ExportModal.tsx）。
  - 首屏打开即刻处于活跃的电影导演模式，并精准定格在高能动作帧（湿润霓虹走廊深处无人机清晰受光、流线型能量卡宾枪举起于右下方前景、锋锐叙事准星与雷达 HUD 激活、半空飞溅激光曳光火花），确保初始 QA 截图一眼具备 AAA 级大作质感！
  - 在 Playwright 中针对 1440x900、1920x1080 及 390x844 移动端视口，验证电影模式与交互模式切换、全部 3 种武器（1/2/3）、全部 3 套竞技场灯光预设、点击射击摧毁无人机、HUD 显隐开关、WebM 导出弹窗，且全程零控制台报错。

## 变量
- [TITLE_NAME] — 竞技场模拟品牌名（默认：「矢量行动」）。虚构战术模拟标题
- [SECTOR_LABEL] — 竞技场区域代号（默认：「07 号导管 · 战术竞技场」）。走廊环境标识
- [MODE_BADGE] — 体验模式徽章（默认：「电影导演 + 可交互靶场」）。双模式标签
- [HUD_TAG] — 战术特性标签（默认：「3 款能量武器 · 实时雷达」）。战斗 HUD 徽章
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/sci-fi-tactical-3d-arena-hud-sim（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应改写每一处标题、段落、标签与画面内容——保持相同的篇幅、语气与结构。布局、色彩、字体与动效则保持与说明一致。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/sci-fi-tactical-3d-arena-hud-sim?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
