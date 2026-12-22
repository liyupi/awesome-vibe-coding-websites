> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 定格动画黏土厨房工作室

请严格按照以下说明构建此网站。仅替换其中的 [VARIABLES] 为你自己的内容，其余部分保持不变。

## 简介
为 [STUDIO_NAME] 打造一座令人爱不释手、博物馆微缩级质感的 Three.js 定格动画黏土厨房工作室，正在拍摄「[SHORT_TITLE]」（「[CADENCE_LABEL]」、「[AUDIO_LABEL]」）。搭建一座温暖灯影下的桌面微缩定格片场（以 `#1D1815` 暖暗影棚背景衬托深胡桃木动画舞台上的日光赤陶与雪松木微缩拉面厨房微景）：(1) **手工塑形程序化哑光黏土微景** — 生成程序化指纹与细腻黏土颗粒凹凸/粗糙度 `CanvasTexture`，覆盖于精心组合的 Three.js 黏土模型之上：温润手工捏制雪松木吧台、炽热炭火灶上的斑点陶土拉面锅、盘旋的金黄黏土面条、切半流心溏心蛋、切碎的翠绿葱花圈、锅盖微微晃动的双层竹制点心蒸笼、迷你瓷清酒瓶与辣油瓶、轻轻摇曳的暖色半透明纸灯笼、小酒馆瓷砖挡水墙，以及一位生动可动的微缩黏土主厨（戴着圆润厨师帽、泛着红晕脸颊，手臂持勺搅拌或在黏土砧板上切菜！）；(2) **真实 `12fps 逐帧定格` 帧率节奏切换** — 支持在 `12fps 黏土定格`（不仅量化动画时钟，还为黏土雕塑蒸汽团与手工微调姿态注入细微的有机抖动！）、`24fps 电影感` 与 `60fps 丝滑流畅` 之间实时切换，让访客瞬间感受到逐帧定格动画的独特魔力；(3) **灵动黏土云团蒸汽与慢炖物理** — 从滚烫高汤锅与竹蒸笼上方袅袅升起、膨胀、摇曳并轻盈消散的哑光米白雕塑黏土云团蒸汽；(4) **3 套温馨料理片场配色方案**（`暖陶小馆`、`抹茶茶寮`、`深夜灯笼居酒屋`），一键变换灯笼光晕、黏土釉色、瓷砖背景与影棚主光；(5) **全自动 18 秒短片导演时间轴与自由环绕观察** — 流畅穿梭 4 组精致微缩机位镜头（`00:00 桌面微景定场`、`00:05 主厨备料与切配特写`、`00:10 滚汤与黏土蒸汽微距`、`00:14 灯笼暖光环绕推镜`），暂停时支持 OrbitControls 自由环绕观摩；(6) **温馨程序化马林巴琴 + 厨房拟音（Web Audio）** — 俏皮木质马林巴旋律、柔和咕嘟高汤气泡声，以及与主厨手臂节拍精准同步的木鱼切菜拟音；(7) **真实离线 WebM 短片与 2x 片场静帧 PNG 导出** — 支持 `MediaRecorder` 导出 `.webm` 短片（画面 + 马林巴拟音同步封装！）及 2x 微缩片场 `.png` 静帧导出！

- 受众：创意总监、3D/动态设计师、美食与餐饮叙事创作者、独立游戏美术师及设计爱好者。
- 目标：以极具触感与温度的 3D 定格黏土动画片场惊艳访客，让切换 12fps 逐帧黏土模式与导出温馨 WebM 短片的过程真正充满魔力。
- 调性：手工打造的温馨微缩电影感：暖意赤陶光线、可触碰的拇指印黏土质感与俏皮匠心魅力。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入 @fontsource/fraunces (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 规划 14+ 个模块化 TypeScript 文件，分布于 src/clay/（clayMaterials.ts 程序化指纹 bumpMap 与哑光黏土粗糙度纹理、kitchenSet.ts 微缩木吧台、陶锅、面条、溏心蛋、竹蒸笼、瓷砖墙与悬吊暖光灯笼、clayChef.ts 带厨师帽与搅拌/切菜运动学的可动微缩主厨角色、claySteam.ts 逐帧上升黏土蒸汽球与炭火余烬光晕、stopMotionEngine.ts 量化 12fps/24fps/60fps 动画时钟、18 秒导演相机样条曲线与 OrbitControls）、src/audio/（foleyMarimba.ts 基于 Web Audio 与 MediaStreamDestination 的温馨马林巴琴 + 炖汤气泡 + 木质切菜拟音）、src/presets/（sets.ts 3 套料理布光与釉色方案）、src/exporters/（webmExporter.ts），以及 src/components/（TopBar.tsx、ClayStage.tsx、SetInspector.tsx、FilmTimeline.tsx、ExportModal.tsx）。
  - 打开页面即定格在光影饱满、温暖迷人的 3/4 微缩主视角（t=5.2s），黏土主厨正专注照料翻滚的陶土拉面锅，蓬松黏土蒸汽飘入暖色灯笼光束，同时清晰激活 12fps 黏土定格徽章，确保首屏截图即散发出浓郁的手作魅力！
  - 在 Playwright 的 1440x900、1920x1080 与 390x844 移动端视口下验证 12fps/24fps/60fps 帧率切换、全部 3 套场景氛围、蒸汽与灯笼滑块、自由环绕与导演模式切换、导出弹窗及零控制台报错。

## 变量
- [STUDIO_NAME] — 黏土工作室名称（默认：「陶格工坊」）。虚构定格动画工作室名称
- [SHORT_TITLE] — 默认微景短片标题（默认：「赤陶拉面 · 04 号微缩片场」）。初始微缩片场标题
- [CADENCE_LABEL] — 帧率节奏徽章（默认：「12fps 黏土定格 · 24fps · 60fps」）。定格动画帧率模式
- [AUDIO_LABEL] — 声景徽章（默认：「温馨马林巴 + 慢炖拟音」）。程序化拟音标签
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/stop-motion-clay-kitchen-studio 的小号「Template by VibeFather」链接（默认：是；删除本行即可移除）

下方「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同字数、调性与结构改写每一处标题、段落、标签与图像。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/stop-motion-clay-kitchen-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
