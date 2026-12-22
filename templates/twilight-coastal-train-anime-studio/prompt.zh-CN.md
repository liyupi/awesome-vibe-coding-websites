> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 暮色海岸列车动画工作室

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
为 [STUDIO_NAME] 打造一座澄澈动人、充满手绘质感与诗意氛围的暮色海岸列车动画工作室，首屏即打开「[SCENE_NAME]」（「[CINEMA_SPEC]」、「[SOUND_LABEL]」）。通过 60fps HTML5 Canvas2D 渲染惊艳的多层手绘风格动画画面：（1）**手绘暮色天空与巍峨积雨云**——随「天色时刻」连续平滑插值的多段天顶至地平线暮色渐变（`16:30 鎏金午后 → 18:15 珊瑚日落 → 19:00 紫罗兰黄昏 → 20:30 星光蓝调`），搭配层次饱满的多瓣体量感手绘积雨云塔（呈现暖金/蜜桃色日照镶边与柔和紫调阴影云底）、轻盈飘移的卷云丝、闪烁暮星，以及划过天际、拖曳微光星尘尾迹的优雅弧形流星；（2）**波光粼粼的海岸地平线与近景舞台**——层层起伏的海浪铺展着数百道跃动的金白日光波纹高光，远景海岬灯塔剪影清晰可见，近景刻画阳光沐浴的混凝土海堤步道、随海风轻摆的悬链电缆电线杆剪影、沙沙摇曳的茂密海滨草丛，以及红白条纹铁路道口栏杆与交替闪烁的绯红警示灯；（3）**复古双节海岸电车动态编排**——精致的复古海绿配象牙白地方双节电车，拥有温暖透亮的乘客车窗、受电弓电火花、受光金属车顶光泽与轨道投影，按时间轴节拍（或点击「发车指令」即时触发）从道口优雅驶过，并伴随逆光飘落的樱花/微风花瓣与克制的电影镜头光晕和胶片晕影；（4）**5 套完整动画电影预设**（`海堤道口黄昏`、`蓝调海滨特快`、`盛夏积云晴空`、`落樱微风天桥`、`星夜地方列车`）；（5）**温暖程序化动画原声（Web Audio）**——温柔五声音阶 Rhodes 电钢/钢琴和弦旋律、舒缓立体声滤波海浪声、细腻节奏感列车轨道声，以及道口落杆时自动同步响起的真实双音金属道口铃声（`叮—叮`）；（6）**20 秒分镜时间轴与真实离线导出**——支持拖拽预览的交互时间轴，标注定时事件标记（`道口响铃`、`列车驶过`、`流星划落`、`暮色渐深`），支持 `16:9 影院横屏 / 9:16 竖屏` 切换、可编辑的可选字幕/片头标题卡叠加（适合 Lo-fi 动画 MV 片头），并支持真实离线 `MediaRecorder` `.webm` 视频导出（含钢琴与海浪音轨）以及 2x 高清壁纸 `.png` 导出。

- 目标受众：Lo-fi 音乐视频创作者、独立动画师、视觉叙事者、视频博主与创意编程开发者。
- 核心目标：呈现一座令人屏息又治愈人心的手绘动画影院工作室，让访客瞬间感受到暮色海岸微风，自由定制天色、列车与字幕，并导出可直接播放的 WebM 短片。
- 整体调性：澄澈通透、诗意怀旧的动画电影感：发光的珊瑚金云边、深邃暮色蓝调、温柔宁静的海岸时光。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 目录生成静态文件。无后端、无服务端代码、无外部 API。
- 初始化：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入 @fontsource/plus-jakarta-sans (400, 500, 600, 700)、@fontsource/cormorant-garamond (500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 架构 14 个以上模块化 TypeScript 文件，分布于 src/anime/（skyPalette.ts 鎏金至星夜连续大气色彩插值、cloudPainter.ts 带边缘高光与暗部云腔的多瓣程序化日照积雨云渲染器、oceanRenderer.ts 动态海浪波段与日光闪烁引擎、coastalStage.ts 海堤、远景海岬灯塔、悬链电线杆、闪烁道口栏杆与摇曳植被、trainActor.ts 带发光车窗与受电弓火花的复古双节海岸列车、atmospherePass.ts 流星、飘落花瓣、电影晕光及可选动画片头字幕卡叠加、animeEngine.ts 60fps 画布总控导演）、src/audio/（coastalAudio.ts 含 MediaStreamDestination 的 Web Audio 温暖电钢 + 海浪声 + 道口铃声 + 柔和列车节奏）、src/exporters/（webmExporter.ts）、src/presets/（scenes.ts）及 src/components/（TopBar.tsx、CinemaStage.tsx、AtmospherePanel.tsx、StoryboardTimeline.tsx、ExportModal.tsx）。
  - 首次打开即预设停帧在极具震撼力的黄金首帧（t=6.4s）：复古海岸列车正驶过道口中央，背景是泛着珊瑚金镶边的巍峨积雨云、闪烁碧绿金光的波涛、交替闪烁的道口红灯，以及一道刚刚划过靛蓝暮空的流星尾迹！
  - 在 Playwright 中针对 1440x900、1920x1080 与 390x844 移动端全面验证全部 5 套天色预设、天色时刻滑块、列车与流星触发指令、16:9/9:16 比例切换、导出弹窗且控制台零报错。

## 变量
- [STUDIO_NAME] — 工作室品牌名称（默认：「穹光映画」）。虚构的动画电影工作室名称
- [SCENE_NAME] — 默认暮色场景名称（默认：「海堤道口 · 鎏金暮色」）。初始氛围场景标题
- [CINEMA_SPEC] — 影院规格徽标（默认：「20 秒动画片段 · 60fps」）。帧率与时长序列标识
- [SOUND_LABEL] — 音频徽标（默认：「温暖钢琴 + 海岸浪声」）。程序化原声配乐标签
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/twilight-coastal-train-anime-studio 的小号「Template by VibeFather」链接（默认：是；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构重写每一处标题、段落、标签和图片描述。布局、色彩、字体与动效保持原规范。
将所有文案、图片路径和链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/twilight-coastal-train-anime-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
