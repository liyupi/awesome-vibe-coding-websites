> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 霓虹赛博朋克东京雨夜飞驰

请严格按照以下说明构建此网站。请将所有 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互请完整保留。

## 简介
打造一款令人血脉偾张又沉醉迷离的 **Three.js 3D 无尽雨夜霓虹东京高架高速驾驶影院**（「[LOOP_NAME]」），沿途掠过闪烁着「[GANTRY_SIGN]」的架空高速龙门架（`[DRIVER_TAG]`），车内电台正调谐至「[RADIO_STATION]」。配色致敬经典的霓虹雨夜东京午夜电影质感（`#05060E` 雨夜虚空黑、`#0E1122` 驾驶舱仪表岩灰、`#00E5FF` 湿滑沥青电光青、`#FF2A85` 车尾灯带与广告牌洋红、`#FFB020` 高架钠灯琥珀橙、`#E9F5FF` 清冽雨丝高光），规划 24+ 个模块化 TypeScript 文件：（1）**无尽湿滑沥青高架高速与霓虹巨构峡谷** — 无缝循环的程序化多车道高架公路，搭配反光湿滑沥青路面、实时显示发光矩阵 `[GANTRY_SIGN]` 的钢制架空龙门架、道路两侧高耸林立且带有程序化霓虹招牌立面的发光摩天楼群、相邻车道飞驰而过的车流尾灯拖影，以及 1,000+ 道倾斜下落的雨丝；（2）**精雕复古未来主义楔形跑车 + 可操控变道/涡轮增压 + 带雨刷器的驾驶舱第一视角** — 低趴楔形双门跑车，配备贯穿式猩红 LED 尾灯带、发光涡轮轮毂与轮胎湿滑水雾；支持在 4 条车道间丝滑变道（`A/D`、`←/→` 或屏幕触控按钮），并可触发 **`涡轮增压（Space）`**（拉宽视野 FOV、增强青色尾焰与速度线！）；无缝切换 4 组摄影机视角：`低机位追尾镜头`（默认电影感主视角！）、**`驾驶舱仪表台第一视角`**（置身车内，配备实时发光数字 km/h 与 RPM 仪表 HUD + **随节奏左右刮扫挡风玻璃雨滴的动态雨刷器**！）、`侧方跟拍滚镜` 与 `直升机航拍`；（3）**3 套霓虹雨夜配色与暴雨调控** — `赛博洋红/青`、`琥珀银翼雨夜` 与 `翡翠幽灵`，配实时 `雨势强度` 与 `巡航车速`（`80–260 km/h`）滑块；（4）**3 频道程序化 Outrun 合成波 FM 电台与玻璃雨声拟音** — 真正的多轨 Web Audio 合成波引擎（`午夜湾岸`、`涩谷雨夜 Lo-Fi`、`涡轮超频`），叠加舒缓的挡风玻璃雨点声与低沉引擎声浪；以及（5）**可分享的 `#gift=` 霓虹龙门架定制链接、2x 复古夜驾海报 PNG 与 20 秒 60fps 电影级 `.webm` 视频导出**！

- 目标受众：合成波与赛博朋克爱好者、3D 图形玩家、主播，以及寻找标志性可玩夜驾氛围的创意程序员。
- 目标：1 秒内用波光粼粼的雨夜霓虹公路倒影、律动合成波贝斯、可玩变道与涡轮加速，以及带雨刷的驾驶舱第一视角牢牢抓住访客。
- 语调：令人沉醉的午夜霓虹疾驰：镜面湿润沥青、电光青与洋红虚化光斑、温暖座舱仪表微光与律动十足的合成波节奏。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 在以下目录中规划 24+ 个模块化 TypeScript 文件：src/drive/（highwayLoop.ts 无缝循环湿滑高架公路分段、发光车道分隔线、带动态 `[GANTRY_SIGN]` Canvas LED 矩阵的钢制龙门架与过往社会车辆；neonSkyline.ts 无尽程序化雨夜巨构建筑群及发光建筑窗格与竖排招牌纹理；wedgeCoupe.ts 精雕复古未来楔形跑车，含发光尾灯带、旋转车轮、涡轮尾焰以及供驾驶舱第一视角使用的内饰仪表台与动态雨刷器；rainFx.ts 1,000+ 道倾斜下落雨丝与湿滑路面反光带；driveEngine.ts Three.js 主控制器，pixelRatio <= 1.5、丝滑变道转向、涡轮 FOV 推拉冲击、4 组机位与 20 秒电影导演模式）、src/audio/（synthwaveRadioAudio.ts 3 个风格迥异的程序化 Web Audio Outrun/Lo-Fi/Turbo 电台频道 + 玻璃雨声滤波噪声 + 涡轮啸叫 + MediaStreamDestination）、src/store/（driveStore.ts 含 #gift= 编解码）、src/exporters/（exportDriveFilm.ts 20 秒 60fps 夜驾 WebM 与 2x 复古海报 PNG 导出），以及 src/components/（DriveHeader.tsx、HighwayViewport.tsx、CockpitWiperOverlay.tsx、RadioAndDriveDock.tsx、GantryCustomizerDrawer.tsx、ExportModal.tsx）。
  - 打开页面即进入「低机位追尾镜头」，以 142 km/h 顺滑巡航于霓虹湿滑高架公路之上，雨丝纷飞、头顶 `[GANTRY_SIGN]` 闪烁，并呈现清晰的 `转向 ←/→ · Space 涡轮 · 驾驶舱视角` 操作提示。
  - 当 WebGL2 不可用时提供精美的 Canvas2D 合成波透视雨夜高速降级画面，保持零控制台报错、零公历年份与零 <a href='./'> 链接。

## 变量
- [LOOP_NAME] — 高速环线名称（默认：「湾岸零号」）。虚构的东京午夜高架环线
- [GANTRY_SIGN] — 架空霓虹高速标牌（默认：「午夜疾驰 · 莲」）。实时渲染于头顶掠过的龙门架发光文字
- [DRIVER_TAG] — 驾驶舱遥测标签（默认：「09 号区段 · 湿滑」）。展示于 HUD 与海报的简短状态标识
- [RADIO_STATION] — 合成波电台名称（默认：「88.9 湾岸电台」）。收音机调频电台标牌
- [CREDIT] — 在页脚保留一个小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-neon-cyberpunk-tokyo-rain-drive（默认：是；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的篇幅、语调与结构重写所有标题、段落、标签与配图描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-neon-cyberpunk-tokyo-rain-drive?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
