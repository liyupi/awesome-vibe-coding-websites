> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Twilight Coastal Train Anime Studio

完全按照下面的描述构建这个网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 构建一个明亮、极具感染力的画家式暮色海岸列车动漫工作室，开场于 '[SCENE_NAME]'（'[CINEMA_SPEC]'、'[SOUND_LABEL]'）。在 60fps HTML5 Canvas2D 中渲染一幅非凡的多层画家式动漫构图：(1) **画家式天空与高耸积雨云**——平滑的多停靠点天顶至地平线暮色天空，由 Sky Hour（`16:30 Golden Afternoon → 18:15 Coral Sunset → 19:00 Violet Twilight → 20:30 Starlit Blue Hour`）持续插值，布满丰富的多瓣体积感画家式积云塔，带有温暖金色/桃色阳光照射的边缘、柔和的紫罗兰色阴影云腹、飘动的卷云丝缕、闪烁的暮色星辰，以及优雅弯曲的流星轨迹与发光尘埃尾迹；(2) **闪耀的海洋地平线与海岸前景**——层叠起伏的海洋涌浪，带有数百个舞动的金白色阳光缎带镜面闪光，远处岬角灯塔剪影，阳光照射的混凝土海堤步道，剪影般的电线杆与在海风中轻轻摇曳的悬链电力电缆，茂盛的风吹沙沙作响的海岸草丛，以及标志性的红白条纹铁路道口栏杆，配有交替发光的深红色警示灯；(3) **复古两节车厢海岸列车编排**——清晰细致的复古海绿色与象牙色本地电力列车，带有发光的温暖乘客车窗、受电弓架空火花、阳光照射的金属车顶光泽，以及车轮轨道阴影，按时刻表庄严地滑过道口（或通过 `Send Train` 提示按需触发！），伴随飘动的阳光樱花/微风花瓣与微妙的电影镜头光晕和胶片光晕；(4) **5 个完整的动漫电影预设**（`Seawall Crossing Dusk`、`Blue-Hour Ocean Express`、`Summer Cumulus Sky`、`Blossom Breeze Overpass`、`Starlit Night Local`）；(5) **温暖的程序化动漫配乐（Web Audio）**——柔和的五声音阶温暖 Rhodes/钢琴和弦旋律，轻柔的立体声滤波海浪冲刷声，有节奏的微妙列车咔嗒咔嗒声，以及真实的柔和金属双音铁路道口钟声（`ding-ding`），在栏杆关闭时自动同步；以及 (6) **20 秒故事板时间线与真实导出**——可交互拖拽的时间线，带有定时标记（`Gate Chime`、`Train Pass`、`Shooting Star`、`Sky Dusk Fade`），`16:9 Cinema / 9:16 Vertical` 切换，可编辑的可选字幕/标题卡叠加层（用于动漫音乐视频开场！），以及真正的离线 `MediaRecorder` `.webm` 视频（含钢琴 + 海浪音频）+ 2x 壁纸 `.png` 导出。

- 受众：Lo-fi 音乐视频制作者、独立动画师、视觉叙事者、YouTube 创作者和创意编程者。
- 目标：交付一个令人惊叹、温暖人心的画家式动漫电影工作室，让访客瞬间感受到暮色海岸的微风，自定义天空/列车/字幕，并导出可播放的 WebM 片段。
- 基调：明亮、诗意、怀旧的动漫电影感：发光的珊瑚金色云边、深邃的暮色蓝、温柔的海岸宁静。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/plus-jakarta-sans（400、500、600、700）、@fontsource/cormorant-garamond（500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/anime/ 下架构 14+ 个模块化 TypeScript 文件（skyPalette.ts 连续的 golden-to-starlight 大气插值、cloudPainter.ts 多瓣程序化日照积雨云渲染器，带边缘高光和阴影空腔、oceanRenderer.ts 动画波浪带和阳光缎带闪烁引擎、coastalStage.ts 海堤、远处岬角灯塔、悬链线电力线、闪烁道口栏杆和摇曳植被、trainActor.ts 精细复古两节海岸列车，带发光车窗和受电弓火花、atmospherePass.ts 流星、飘落花瓣、电影感光晕泛光和可选动漫标题卡字幕叠加、animeEngine.ts 60fps canvas 导演）、src/audio/（coastalAudio.ts Web Audio 温暖电钢琴 + 海浪 + 道口钟声 + 轻柔列车节奏，带 MediaStreamDestination）、src/exporters/（webmExporter.ts）、src/presets/（scenes.ts）和 src/components/（TopBar.tsx、CinemaStage.tsx、AtmospherePanel.tsx、StoryboardTimeline.tsx、ExportModal.tsx）。
  - 打开时预先定位到一个令人惊叹的英雄时刻（t=6.4s），复古海岸列车在发光的珊瑚金色积雨云、闪烁的绿松石金色波浪、闪烁的道口灯和一道新鲜流星划过暮色靛蓝天空的背景下穿越画面！
  - 在 Playwright 中验证所有 5 个天空预设、Sky Hour 滑块、Train & Meteor 提示触发器、16:9/9:16 模式、Export 模态框，以及在 1440x900、1920x1080 和 390x844 移动端零控制台错误。

## 变量
- [STUDIO_NAME] — 工作室品牌名称（默认：“SoraReel”）。虚构的动漫电影工作室名称
- [SCENE_NAME] — 默认暮色场景（默认：“Seawall Crossing · Golden Dusk”）。初始氛围场景标题
- [CINEMA_SPEC] — 影院时长徽章（默认：“20s Anime Cut · 60fps”）。帧率与序列徽章
- [SOUND_LABEL] — 音频徽章（默认：“Warm Piano + Ocean Surf”）。程序化配乐标签
- [CREDIT] — 在页脚保留一个小的“Template by VibeFather”链接，指向 https://vibefather.ai/t/twilight-coastal-train-anime-studio（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/twilight-coastal-train-anime-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
