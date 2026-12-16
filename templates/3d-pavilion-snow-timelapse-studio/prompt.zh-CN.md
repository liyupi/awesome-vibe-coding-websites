> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D Pavilion Snow Timelapse Studio

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造一个令人叹为观止、电影级的纯代码 Three.js 3D 纪念碑式古典亭阁日落至雪夜航拍延时工作室，展示 '[LANDMARK_TITLE]'（'[SEQUENCE_SPEC]'，'[ELEVATION_TAG]'）。风格为静谧的博物馆影院式优雅（`#0D1017` 深暮色石板铬、暖帝王金 `#D9A441`、漆朱红 `#B83227`、霜珍珠 `#E6EEF8`），渲染一座细节丰富的纯代码古典东亚纪念碑式宫殿大厅，居中坐落于对称的三层雕花白色大理石平台之上，配有仪式性阶梯、大理石栏杆、青铜香炉、侧庭院翼楼与两侧松树：(1) **真实的多部件程序化古典建筑** —— 3 层阶梯式大理石露台，带雕花立柱栏杆与中央龙坡台阶，深朱红色柱廊立柱配华丽多级斗拱簇（`dougong` 式阶梯檐），温暖发光的雕花木格门窗，戏剧性的弧形**重檐金琉璃屋顶**，带飞扬上翘的角脊、歇山脊饰与微妙的程序化琉璃瓦凹槽 CanvasTexture，可在每一处屋顶坡面与大理石台沿上动态融合清晰的白色**积雪**！；(2) **20 秒连续日落 → 暮色 → 灯火雪夜延时引擎** —— 无缝插值程序化渐变天空穹顶着色器、定向日/月方位角与色温、大气指数暮色雾、渐进式**屋顶与广场积雪覆盖（`0% → 100%`）**、**2,500+ 实时随风飘移的 3D 雪花**，以及**暖琥珀色宫殿内部 + 檐下灯笼照明**（随太阳沉入地平线自动点亮，在新雪上投下浓郁的琥珀色反光！）；(3) **精心编排的 4 幕航拍无人机镜头路径**（`0–5s Low Ceremonial Courtyard Approach in Golden Sunset`、`5–10s Rising Sweeping Orbit through Blue Hour`、`10–15s High Panoramic Drone Arc as Snow Falls & Lanterns Ignite`、`15–20s Majestic Midnight Snow-Palace Hero Pull-Back`），可即时切换至自由航拍环绕，5 个快速镜头预设（`Aerial Hero`、`Golden Stair Approach`、`Eave Bracket Macro`、`Midnight Courtyard`、`Top Symmetry`），以及交互式**一天中的时间（`16:30 → 23:45`）、降雪速率、积雪百分比与灯笼暖度**滑块；(4) **程序化 Web Audio 氛围配乐** —— 在轻柔滤波的冬日微风中生成宁静的五声音阶拨弦钟琴/古筝音符（遵守浏览器自动播放规则，可切换静音，并捕获进导出的 WebM！）；以及 (5) **真正的离线导出** —— 真实的 `MediaRecorder` **20 秒 60fps `.webm` 航拍延时视频**、2x 高 DPI 壁纸 `.png`（干净无边框或带微妙标题卡的电影感信箱式），以及 JSON 导演预设保存/加载。

- 受众：建筑可视化艺术家、文化遗产博物馆、电影制作人、动态设计师与 3D 创意技术专家。
- 目标：证明纯代码浏览器 3D 能够呈现令人脊背发麻的氛围电影感——将日落大理石、朱红立柱、上翘琉璃檐、温暖宫灯与飘落雪花化作一部令人难忘的交互式延时影片。
- 基调：史诗般的建筑诗篇：宁静的暮色敬意、暖琥珀与靛蓝的对比、锐利如刃的纪念碑式对称。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/ 下架构 14+ 个模块化 TypeScript 文件（timelapseTypes.ts、palaceTextures.ts 程序化 CanvasTexture 金色琉璃屋顶瓦片，支持动态积雪混合、雕刻白色大理石台面纹理、朱红漆木、华丽暖光格栅窗格与石质庭院铺地，palaceGeometry.ts 构建对称的 3 层大理石平台，含阶梯与栏杆、柱廊大殿、阶梯式斗拱屋檐、戏剧性弯曲的双檐上翘屋顶与脊饰、两侧青铜香炉、石灯笼与覆雪庭院松树，skyAtmosphere.ts 自定义 Three.js ShaderMaterial 程序化天空穹顶，从 Golden Sunset -> Rose Dusk -> Deep Indigo Snow Night 过渡，带微弱星光与大气地平线辉光，snowSystem.ts 2,500 粒子飘移 3D 降雪 + 风湍流，timelapseDirector.ts 20s 4 幕无人机样条编排 + 时间/雪/灯笼曲线，ambientScore.ts Web Audio 五声音阶钟声/铺底 + 柔和风声景，webmRecorder.ts 真实 MediaRecorder 60fps 捕获）、src/presets/（acts.ts 4 个氛围预设：Golden Sunset、Blue-Hour Flurry、Snow Night Lanterns、Full 20s Timelapse）、src/store/（cinemaStore.ts）、src/components/（TopBar.tsx、AerialViewport3D.tsx、AtmosphereControls.tsx、TimelapseTimeline.tsx、ExportModal.tsx）和 src/exporters/（exportTimelapse.ts）。
  - 打开时预先拖拽到最具戏剧性、令人惊叹的暮雪交汇帧（`t = 12.8s`、`20:15 · Snowfall Twilight` —— 深暮靛蓝天空与渐隐的绯金地平线辉光、新雪凸显上翘金色屋檐与白色大理石台阶、雪花在空中飘移、明亮温暖的琥珀色宫殿窗户与檐灯璀璨闪耀！），让第 1 帧就令所有人屏息！
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下，跨全部 4 个氛围预设、Time-of-Day 拖拽、Snow Depth 滑块、Camera Presets、Play 20s Timelapse 和 Export 模态框彻底验证，零 WebGL/控制台错误。

## 变量
- [BRAND] — 电影工作室名称（默认："Chronicle 3D"）。虚构的建筑可视化品牌
- [LANDMARK_TITLE] — 建筑纪念碑标题（默认："Hall of Supreme Harmony Study"）。精选古典亭阁标题
- [SEQUENCE_SPEC] — 延时规格徽章（默认："20s Aerial Timelapse · 60fps"）。时长与帧率徽章
- [ELEVATION_TAG] — 建筑副标题（默认："3-Tier Marble Terrace · Double Eave"）。结构摘要行
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-pavilion-snow-timelapse-studio（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-pavilion-snow-timelapse-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
