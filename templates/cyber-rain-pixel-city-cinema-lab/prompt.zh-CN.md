> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 赛博雨夜像素都市影院实验室

请严格按照以下说明构建本网站。将文中的 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [STUDIO_NAME] 打造一款氛围感爆棚、原汁原味的 16-Bit 赛博雨夜像素都市影院实验室，首屏开启「[SCENE_TITLE]」（「[PIXEL_SPEC]」，「[AUDIO_TAG]」）。将**全部**场景画面原生渲染至锐利的低分辨率离屏像素帧缓冲区（16:9 为 `384×216`，9:16 为 `216×384`），并通过 `imageSmoothingEnabled = false` 整数倍缩放贴图至主舞台，确保每一颗像素块都锋锐利落：（1）**多层视差霓虹大都会**——深邃薄雾天际线剪影、灯光簇拥的公寓高脚塔楼中景、发光闪烁的纵横向像素霓虹招牌（原创几何徽标、拉面碗图标、箭头霓虹、律动像素字标——零真实品牌！）、冒着像素蒸汽的温暖街边夜市摊档，以及极具戏剧张力的拱形高架混凝土轻轨桥；（2）**鲜活的动态场景元素**——定时驶过高架桥的 5 节发光单轨列车（在湿润护栏上洒下柔和青色/琥珀光晕）、多景深斜向倾泻的像素雨丝及雨棚与水洼上的 3 帧飞溅涟漪动画、在湿润底层街道上随列像素偏移闪烁的垂直霓虹倒影、撑着发光青色/品红雨伞缓行的微小像素行人，以及偶发的远处闪电或悬停信标无人机；（3）**5 座完整像素都市街区**（`霓虹高架雨夜`、`港湾电车午夜`、`天台拉面薄雾`、`立交暴风快线`、`琥珀街机小巷`），搭配风格迥异的专属像素调色板（`青粉夜曲`、`翡翠琥珀微雨`、`绯红靛蓝暴雨`、`荧光绿 CRT`、`粉彩黎明蒸汽`）；（4）**地道程序化 8-Bit 芯片音乐 + 雨声 Web Audio**——三角波低音线、方波氛围琶音和弦、轻柔降采样军鼓脉冲、粉红噪声雨幕底噪以及低通滤波的远方单轨轰鸣，配备独立的音乐 / 雨声混音滑块与静音开关；（5）**18 秒无缝循环影院时间轴与导演控制台**——自由调节降雨密度、风向斜度、单轨发车频率、霓虹闪烁频次、镜头漂移平移、CRT 扫描线与暗角滤镜，并可随时一键触发即时单轨列车驶过或远方惊雷闪光；（6）**真实离线 WebM 循环视频与锐利像素 PNG 导出**——支持 `MediaRecorder` 导出 `.webm` 视频（画面 + 8-Bit 雨声合成音同步收录！），同时支持无损 1 倍/4 倍临近采样 PNG 壁纸与像素调色板导出。

- 目标受众：独立游戏开发者、Lo-Fi / 合成波视频创作者、直播主播、像素画师与复古未来主义设计师。
- 目标：交付一款瞬间令人沉醉的地道 16-Bit 赛博朋克雨夜影院生成器，让访客忍不住立刻按下播放、开启 8-Bit 雨夜合成器并导出无缝循环 WebM 背景视频。
- 调性：幽邃迷人的 16-Bit 暗夜怀旧：锋锐像素工艺、霓虹浸透的潮湿沥青、令人松弛的绵绵雨声氛围。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/silkscreen (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入 @fontsource/silkscreen（400、700）、@fontsource/inter（400、500、600）与 @fontsource/jetbrains-mono（400、500）。
  - 架构 14 个以上模块化 TypeScript 文件，分布于 src/pixel/（pixelBuffer.ts 整数网格像素绘制、抖动算法与点阵字体辅助工具；cityBuilder.ts 基于固定种子的 5 街区多层建筑/高架桥/摊档/招牌生成器；rainEngine.ts 多平面斜向雨丝、雨棚滴水与水洼涟漪环引擎；reflectionPass.ts 潮湿沥青按列涟漪扰动的霓虹镜像通道；transitActors.ts 高架单轨列车车厢、打伞行人、升腾蒸汽团与远方信标无人机；crtPost.ts 可选锐利扫描线与荧光辉光后处理；cinemaRenderer.ts 60fps 循环合成渲染器）、src/audio/（chiptuneRain.ts 基于 Web Audio 与 MediaStreamDestination 的 8-Bit Lo-Fi 音序器 + 滤波立体声雨声 + 列车低鸣）、src/exporters/（webmLoop.ts）、src/presets/（districts.ts）以及 src/components/（TopBar.tsx、PixelStage.tsx、DirectorPanel.tsx、LoopTimeline.tsx、ExportModal.tsx）。
  - 首屏打开即刻进入鲜活运转状态，第 0 帧（例如 t=4.2s）即呈现高架单轨列车正驶过桥身中段、霓虹大雨倾盆而下、水面光影流转、打伞行人穿行其中的高密电影感像素画面！
  - 在 Playwright 中针对 1440x900、1920x1080 及 390x844 移动端视口，验证锐利像素渲染、全部 5 座街区、16:9/9:16 比例切换、CRT 滤镜开关、触发列车按钮、导出弹窗，且全程零控制台报错。

## 变量
- [STUDIO_NAME] — 工作室名称（默认：「夜像素影棚」）。虚构像素影院工作室名
- [SCENE_TITLE] — 默认城市场景（默认：「九区 · 霓虹高架雨夜」）。初始像素街区标题
- [PIXEL_SPEC] — 分辨率规格徽章（默认：「384×216 · 16-Bit 锐利像素」）。内部像素帧缓冲标识
- [AUDIO_TAG] — 声景标签（默认：「8-Bit Lo-Fi + 立体雨声」）。音频引擎标识
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/cyber-rain-pixel-city-cinema-lab（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应改写每一处标题、段落、标签与画面内容——保持相同的篇幅、语气与结构。布局、色彩、字体与动效则保持与说明一致。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/cyber-rain-pixel-city-cinema-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
