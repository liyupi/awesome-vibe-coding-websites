> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 开放世界城市驾驶游戏

严格按照以下说明构建此网站。用你自己的值替换 [VARIABLES]；其余内容保持不变。

## 简介
构建 [BRAND]，一款以虚构街区 [DISTRICT] 为舞台的完整单页 3D 浏览器游戏。玩家在黄昏时分漫步于一座低多边形小城，可随时借用任意一辆薄荷绿条纹共享车，将 [ERRAND] 送到三家店铺门口，或驾驶参与六道关卡的圈速挑战 [RACE_NAME]。整个街区一次性加载完毕，进入页面即可直视全貌。在两分半钟的游玩过程中，光影会从丁香紫黄昏缓缓过渡至深蓝夜幕。默认副标题：[TAGLINE]。

- 目标受众：希望拥有一款精致的静态 Three.js 驾驶小品的独立开发者、前端工程师与设计师，支持键盘与屏幕触控手柄操作，在桌面端与手机端都能以邻里巡航速度清晰畅玩。
- 目标：交付一个可反复游玩的完整傍晚体验：悬浮在鲜活街网上的标题卡片、自由步行、上下共享车、街机手感驾驶、八辆环境车流、上北下南小地图、门廊配送差事、圈速计时赛、黄昏到入夜的光影过渡、暂停与帮助弹窗，以及本地最佳成绩记录。替换两套不同名称时，必须保持道路、操控手感与任务几何坐标完全一致。
- 语气风格：温暖、本土且富有趣味。简洁自然的中文表达、具象的地名以及邻里汽车俱乐部的礼貌风度。玩家是受人欢迎的会员，借用俱乐部车辆，将包裹或鲜花送到邻里门口。

## 技术栈
- 框架：Vite 6 + TypeScript 5
- 样式：Vanilla CSS
- 依赖库：three (MIT)、lucide (ISC)、@fontsource-variable/fraunces (OFL)、@fontsource-variable/outfit (OFL)、@fontsource/ibm-plex-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 Vite 的 vanilla TypeScript 模板脚手架初始化。脚本配置：dev=vite、build=tsc && vite build、preview=vite preview。package name 使用 BRAND 的 slug 形式，而非固定模板 ID。将 vite 的 base 设为 './'，build.outDir 设为 dist，build.emptyOutDir 设为 true，build.sourcemap 设为 false。tsconfig 配置：strict 为 true，noEmit 为 true。
  - 仅安装 three、lucide、@fontsource-variable/fraunces、@fontsource-variable/outfit 与 @fontsource/ibm-plex-mono 作为运行时依赖，仅安装 Vite 与 TypeScript 作为开发依赖。不要添加 React、物理引擎、游戏框架、后期处理库或补间动画库。
  - 从上述字体包中导入 Fraunces variable 字重 600 与 700、Outfit variable 字重 400、500 与 600，以及 IBM Plex Mono 字重 500。仅从 Lucide 导入 Play、Pause、Volume2、VolumeX、CircleHelp、Car、Flag、Package 与 X 图标。绘制画布路牌前先等待 document.fonts.ready。
  - 使用模块 src/content.ts、main.ts、world.ts、drive.ts、traffic.ts、missions.ts、lighting.ts、minimap.ts、ui.ts、audio.ts 与 styles.css。将所有专有名称、按钮标签、帮助文案、轻提示与路牌文本集中保存在 content.ts 中，模拟逻辑仅从该模块读取。
  - 世界坐标系：+x 为东，+y 为上，+z 为北。网格朝向偏航角 yaw 为 Math.atan2(forwardX, forwardZ) 并赋给 rotation.y，yaw 为 0 时朝向 +z。验证窑炉大道（Kiln）共享车朝北停放；若朝南则翻转 yaw 符号，不要镜像整张地图。
  - 所有面向玩家的文案均基于 BRAND、DISTRICT、ERRAND、RACE_NAME 与 TAGLINE 构建。当任意变量偏离默认值时，在 content.ts 中同步重写路牌、店名、雨棚道具与公告板语句，同时保持所有坐标、速度、颜色与关卡位置不变。当 DISTRICT 为「兰花街区」且 ERRAND 为「花箱」时，严格采用世界区块中给出的备选命名表。
  - 仅在 localStorage 中持久化门廊配送最高分、最佳圈速秒数与静音状态，键名由 BRAND 的 slug 拼接 -evening 组成。不得包含日历日期，不得从网络解析任何数据。
  - 单一 index.html，设置 lang=zh-CN（或与目标语言匹配），viewport 包含 viewport-fit=cover，内置全视口 canvas 与 HTML 浮层。文档标题为 BRAND + 破折号 + DISTRICT。body 设为 overflow hidden。不使用路由。

## 变量
- [BRAND] — 俱乐部名称（默认值：「琥珀街俱乐部」）。用于标题卡片、俱乐部招牌与存档键名的虚构俱乐部或市集名称。
- [DISTRICT] — 街区名称（默认值：「芦苇码头」）。虚构邻里街区名，用于眉标、闲逛目标提示与页面标题。
- [ERRAND] — 配送货物（默认值：「烘焙礼盒」）。门廊配送任务中的货物名称。
- [RACE_NAME] — 圈速赛名称（默认值：「灯笼圈速赛」）。六关卡计时赛的简短名称。
- [TAGLINE] — 标题导语（默认值：「在街灯接管夜晚之前，走遍这片街区。」）。标题卡片上位于俱乐部名称下方的一句话。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/open-world-city-driving-game 的小号「Template by VibeFather」链接（默认：开启；删除此行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与画面设定——保持相同的长度、语气与结构。布局、配色、字体与动效保持如下规范。
将所有文案、资源路径与链接集中存放在同一个内容文件中（例如 `src/content.ts`），按区块键值组织，以便后续替换内容时无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/open-world-city-driving-game?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
