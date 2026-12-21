> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 霓虹赛博朋克东京雨夜驾驶

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一款令人血脉偾张、令人着迷的 **Three.js 3D 无尽雨夜霓虹东京高架高速公路驾驶影院**（'[LOOP_NAME]'），头顶高速公路龙门架闪烁着 '[GANTRY_SIGN]'（`[DRIVER_TAG]`），并调频至 '[RADIO_STATION]'。配色唤起标志性的湿霓虹东京午夜影院氛围（`#05060E` 雨夜虚空、`#0E1122` 驾驶舱仪表石板灰、`#00E5FF` 湿沥青电光青、`#FF2A85` 高速公路尾灯条与广告牌品红、`#FFB020` 钠灯高架琥珀、`#E9F5FF` 清透雨滴高光），架构 24+ 个模块化 TypeScript 文件：(1) **无尽湿沥青高架高速公路与霓虹巨型结构峡谷** —— 无缝循环的程序化多车道高架公路，配有反光雨滑柏油路面、头顶钢制公路龙门架显示实时发光的矩阵 `[GANTRY_SIGN]`、两侧密集照亮的摩天楼峡谷与程序化霓虹招牌立面、相邻车道掠过的车流灯轨，以及 1,000+ 条倾斜下落的雨滴条纹；(2) **雕塑感复古未来楔形轿跑 + 可操控转向/涡轮 + 带雨刷的驾驶舱视角** —— 细节丰富的低趴楔形运动轿跑，配有发光的深红全宽 LED 尾灯条、发光涡轮轮毂和湿轮胎水雾；在 4 条车道间平滑转向（`A/D`、`←/→` 或屏幕控件），并触发 **`Turbo Boost (Space)`**（扩大 FOV，强化青色排气火焰与速度线！）；在 4 个摄像机之间无缝切换：`Low Chase Cam`（默认电影感主视角！）、**`Cockpit Dashboard POV`**（轿跑内部，配有发光的实时数字 km/h 与 RPM HUD + **有节奏的动画雨刷**在玻璃上扫过雨水！）、`Side Rolling-Shot` 和 `Helicopter Aerial`；(3) **3 种霓虹雨夜配色与暴雨控制** —— `Cyber Magenta/Cyan`、`Amber Blade Rain` 和 `Emerald Ghost` + 实时 `Rain Intensity` 与 `Cruise Speed`（`80–260 km/h`）滑块；(4) **3 声道程序化 Outrun 合成器浪潮 FM 电台与玻璃雨声拟音** —— 真正的多轨 Web Audio 合成器浪潮合成器（`Midnight Wangan`、`Shibuya Rain Lo-Fi`、`Turbo Overdrive`）叠加在舒缓的挡风玻璃雨点声与微妙的引擎低鸣之上；以及 (5) **可分享的 `#gift=` 霓虹龙门架链接、2x 复古夜驾海报 PNG 与 20s 60fps 影院级 `.webm` 导出**！

- 受众：合成器浪潮与赛博朋克粉丝、3D 图形爱好者、主播，以及寻求标志性可玩夜驾氛围的创意程序员。
- 目标：用闪烁的雨滑霓虹公路倒影、脉动的合成器浪潮低音、可玩的变道穿梭/涡轮，以及雨刷驾驶舱视角，在 1 秒内抓住访客。
- 基调：令人着迷的霓虹夜行疾驰：光泽湿沥青、电光青与品红散景、温暖座舱仪表辉光，以及有节奏的合成器浪潮驾驶。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/drive/ 中架构 24+ 个模块化 TypeScript 文件（highwayLoop.ts 无缝无尽湿沥青高架快速路区块、发光车道分隔线、带动态 `[GANTRY_SIGN]` canvas LED 矩阵和过往车流的高架钢制龙门架、neonSkyline.ts 无尽程序化雨夜巨型建筑，带发光建筑窗户和垂直广告牌纹理、wedgeCoupe.ts 雕塑感复古未来主义跑车，带发光尾灯条、旋转车轮、涡轮火焰和内饰座舱仪表盘 + 用于座舱视角的动画挡风玻璃雨刷、rainFx.ts 1,000+ 条倾斜下落雨丝和湿路面反射条纹、driveEngine.ts Three.js 控制器，pixelRatio <= 1.5、平滑车道转向、Turbo FOV 冲击、4 个相机和 20s 电影导演模式）、src/audio/（synthwaveRadioAudio.ts 3 个独特的程序化 Web Audio Outrun/Lo-Fi/Turbo 频道 + 玻璃雨声噪声滤波器 + 涡轮呼啸声 + MediaStreamDestination）、src/store/（driveStore.ts 带 #gift= 编码/解码）、src/exporters/（exportDriveFilm.ts 20s 60fps Night-Drive WebM + 2x Retro Poster PNG）和 src/components/（DriveHeader.tsx、HighwayViewport.tsx、CockpitWiperOverlay.tsx、RadioAndDriveDock.tsx、GantryCustomizerDrawer.tsx、ExportModal.tsx）。
  - 立即以 'Low Chase Cam' 打开，以 142 km/h 在闪烁的湿霓虹快速路上平滑巡航，伴有落雨、发光的头顶 `[GANTRY_SIGN]` 和清晰的 `Steer ←/→ · Space Turbo · Cockpit POV` 控制。
  - 当 WebGL2 不可用时，包含一个丰富的 Canvas2D 合成波透视雨高速公路回退方案，零控制台错误、零日历年份、零 <a href='./'> 链接。

## 变量
- [LOOP_NAME] — 高速公路标题（默认：“Wangan Zero”）。虚构的东京午夜高速公路环线
- [GANTRY_SIGN] — 高架霓虹公路标志（默认：“MIDNIGHT DRIVE · REN”）。在掠过的头顶龙门架上渲染的发光文字
- [DRIVER_TAG] — 驾驶舱遥测标签（默认：“SECTOR 09 · WET”）。HUD 和海报上的简短状态标签
- [RADIO_STATION] — 合成波 FM 标签（默认：“88.9 WANGAN FM”）。收音机调谐电台名称
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-neon-cyberpunk-tokyo-rain-drive（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-neon-cyberpunk-tokyo-rain-drive?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
