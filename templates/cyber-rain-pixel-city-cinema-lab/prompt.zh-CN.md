> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 赛博雨夜像素城市影院实验室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 构建一个极具氛围感、原汁原味的 16 位赛博雨夜像素城市影院实验室，开场呈现 '[SCENE_TITLE]'（'[PIXEL_SPEC]'、'[AUDIO_TAG]'）。将所有场景画面原生渲染到一个清晰的低分辨率离屏像素帧缓冲中（16:9 用 `384×216`，9:16 用 `216×384`），并以 `imageSmoothingEnabled = false` 位块传输到主舞台，让每一个像素块都锐利如刀：(1) **多层视差霓虹大都会** —— 深远处雾霭中的天际线剪影、中景的高脚塔楼与亮着灯的公寓窗户群、发光的动态垂直与水平像素风霓虹招牌（原创几何徽记、拉面碗图标、箭头人字纹、脉动的像素字体——绝无真实品牌！）、暖光闪烁的街面市集摊位与升腾的像素蒸汽团，以及一座戏剧性的拱形高架混凝土天桥；(2) **鲜活的动态元素** —— 周期性驶过的 5 节车厢发光高架单轨列车平滑滑过天桥，在湿润栏杆上投下柔和的青色/琥珀色光晕，多层深度的斜向倾泻像素雨丝，在雨棚和水洼上带有 3 帧动画的溅落涟漪，湿润低街区路面上闪烁的柱状位移垂直霓虹水洼倒影，撑着发光青色/品红色雨伞的微小像素行人，以及偶尔出现的远处闪电或悬停信标无人机；(3) **5 个完整的像素城市街区**（`Neon Viaduct Rain`、`Harbor Tram Midnight`、`Rooftop Ramen Fog`、`Overpass Storm Express`、`Amber Arcade Alley`），各具独特的像素调色板（`Cyan-Magenta Nocturne`、`Jade-Amber Drizzle`、`Crimson-Indigo Storm`、`Phosphor CRT`、`Pastel Dawn Vapor`）；(4) **原汁原味的程序化 8 位芯片音乐 + 雨声 Web Audio** —— 三角波贝斯线、方波氛围琶音和弦、柔和的位压缩军鼓脉冲、粉红噪声雨声底噪，以及远处低通滤波的单轨列车轰鸣，配有独立的 Music / Rain 混音滑块与静音；(5) **18 秒无缝循环影院时间线与导演控制** —— 可调节 Rain Density、Wind Slant、Monorail Cadence、Neon Flicker、Camera Drift Pan、CRT Scanline 与 Vignette 叠加层，并可即时触发 Monorail Pass 或 Distant Thunder 闪光；以及 (6) **真正的离线 WebM 循环与清晰像素 PNG 导出** —— `MediaRecorder` `.webm` 视频（画面 + 8 位雨声音频！）外加无损 1x/4x 最近邻 PNG 壁纸与精灵调色板导出。

- 受众：独立游戏开发者、lo-fi / synthwave YouTube 创作者、Twitch 主播、像素艺术家，以及复古未来主义设计师。
- 目标：交付一个瞬间令人着迷、原汁原味的 16 位赛博朋克雨夜影院生成器，让访客忍不住按下 Play、打开 8 位雨声合成器，并导出无缝 WebM 背景循环。
- 基调：忧郁的 16 位夜之怀旧：锐利如刀的像素工艺、霓虹浸透的湿润沥青、抚慰人心的雨声氛围。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/silkscreen (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/silkscreen（400、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/pixel/（pixelBuffer.ts 整数网格像素绘制、抖动与位图字体辅助函数、cityBuilder.ts 确定性种子 5 区多层建筑/高架桥/摊位/招牌生成器、rainEngine.ts 多平面斜雨、雨棚滴水与水坑涟漪环、reflectionPass.ts 湿沥青柱状波纹霓虹镜面通道、transitActors.ts 高架单轨列车、雨伞行人、升腾蒸汽团与远处信标无人机、crtPost.ts 可选清晰扫描线与磷光发光叠加、cinemaRenderer.ts 60fps 循环合成器）、src/audio/（chiptuneRain.ts Web Audio 8-bit 低保真音序器 + 滤波立体声雨声 + 带 MediaStreamDestination 的列车轰鸣）、src/exporters/（webmLoop.ts）、src/presets/（districts.ts）和 src/components/（TopBar.tsx、PixelStage.tsx、DirectorPanel.tsx、LoopTimeline.tsx、ExportModal.tsx）中架构 14+ 个模块化 TypeScript 文件。
  - 打开后立即生动呈现：高架单轨列车在第 0 帧（例如 t=4.2s）穿越高架桥中段，置身于倾泻的霓虹雨中，伴随发光的倒影和雨伞行人，使初始截图充满电影级像素艺术的丰富感！
  - 在 Playwright 中于 1440x900、1920x1080 和 390x844 移动端验证清晰像素渲染、全部 5 个区域、16:9/9:16 切换、CRT 切换、Trigger Train 按钮、Export 模态框以及零控制台错误。

## 变量
- [STUDIO_NAME] — 工作室名称（默认："BitNoir"）。虚构的像素电影工作室名称
- [SCENE_TITLE] — 默认城市场景（默认："Sector 9 · Neon Viaduct Rain"）。初始像素街区标题
- [PIXEL_SPEC] — 分辨率徽标（默认："384×216 · 16-Bit Crisp"）。内部像素帧缓冲标签
- [AUDIO_TAG] — 音景标签（默认："8-Bit Lo-Fi + Rain"）。音频引擎标签
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/cyber-rain-pixel-city-cinema-lab（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/cyber-rain-pixel-city-cinema-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
