> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 九龙霓虹微缩影院

请严格按照以下规范构建本网站。将文中的 [VARIABLES] 替换为你的自定义内容，其余视觉、架构与交互细节保持不变。

## 简介
构建一座电影级、氛围浓郁的 **Three.js 3D 雨夜霓虹九龙街景微缩模型与影像工作室**（「[DISTRICT_NAME]」），内置支持实时自定义文字的悬挑主霓虹灯牌「[HERO_NEON_SIGN]」、缓缓滑行的双层电车线路「[TRAM_ROUTE]」以及影片海报署名「[CINEMA_CREDIT]」。配色取自经典的港式午夜霓虹电影美学（`#06080F` 季风夜幕深空、`#121521` 暗湿石板玻璃 HUD、`#FF2A6D` 霓虹绯红灯管辉光、`#00F0B5` 标志性港风翡翠绿霓虹、`#FFB800` 街边面档暖钨丝与电车车厢琥珀光、`#05D9E8` 湿滑柏油路面的电光青反光）。整体拆分为 24+ 个模块化 TypeScript 文件：（1）**高密度唐楼建筑峡谷与 28+ 块程序化发光霓虹灯牌**——阶梯状多层都市唐楼立面，带有内凹阳台、透出微光的公寓窗格、金属空调外机铁笼、条纹街边遮雨棚、升腾着半透明蒸汽羽流的发光街边面档，以及 28+ 块双面悬挑的竖排/横排金属边框霓虹灯牌，均以高对比度、锐利清晰的 Canvas2D 霓虹灯管纹理实时绘制（包含支持实时编辑并带有逼真灯管电流微闪的中央主灯牌 `[HERO_NEON_SIGN]`）；（2）**镜面湿润街道、滑行双层电车与季风雨幕**——雨水浸透的高反光柏油车道清晰倒映出绯红与翡翠绿霓虹光带，通体亮灯的复古双层电车携带发光目的地电子水牌 `[TRAM_ROUTE]` 沿中央轨道平稳滑行，配合 1,000+ 个实例化（instanced）斜向雨丝粒子与不断扩散的积水涟漪环；（3）**5 个电影级机位与 3 套胶片调色预设**——5 个机位分别为「霓虹深巷」「电车上层视角」「低机位湿润柏油」「微缩底座全览」「雨夜天台航拍」，3 套调色预设为「午夜翡翠绯红」「琥珀台风夜」「电光青雨」；（4）**程序化雨声、远处电车叮当铃与午夜 Lo-Fi 铺底和弦 Web Audio 音效**，并配备「雨势」「雾气」「霓虹闪烁」与「编辑霓虹灯牌」实时交互控件；（5）**20 秒 60fps 午夜霓虹微电影 `.webm` 导出与 2x 高清电影海报 PNG 导出**！

- 受众：影像创作者、3D 场景美术师、赛博/港风电影美学爱好者与视觉叙事者。
- 目标：在首屏第一帧便以漫天悬挑的绯红、翡翠绿与琥珀黄霓虹灯海及湿滑柏油路面上的绚丽倒影，给予观者过目难忘的视觉震撼。
- 语气风格：诗意冷冽的港式雨夜霓虹电影感：丰盈的湿润雨夜倒影、微颤蜂鸣的霓虹灯管、袅袅升腾的街边热气与沉静深邃的午夜氛围。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 调用。
- 工程配置：
  - 配置 `vite.config.ts`，设置 `base: './'` 与 `build: { sourcemap: false }`，并将 `three` 拆分为独立的 vendor chunk。
  - 在 `src/main.tsx` 中本地打包引入 `@fontsource/space-grotesk`（600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 将 24+ 个模块化文件有序组织至以下目录：`src/kowloon/`（`tenementBlocks.ts` 阶梯式高层唐楼与发光窗户纹理、空调外机铁笼及街边食档；`neonSignFactory.ts` 28+ 块 Canvas2D 悬挑发光霓虹灯牌 + 实时可编辑 `[HERO_NEON_SIGN]` + 逼真灯管微闪；`tramAndStreet.ts` 亮灯双层电车 + 湿滑镜面反光柏油路面 + 积水涟漪；`rainAndSteam.ts` 1,000+ 实例化斜向雨滴 + 摊档升腾热气 + 巷道夜雾；`dioramaEngine.ts` Three.js 主引擎控制器，限制 `pixelRatio <= 1.5`，集成 `OrbitControls`、5 个电影机位、3 套调色预设与 20 秒导演自动巡航短片）、`src/audio/`（`nightRainAudio.ts` 滤波粉红噪声持续夜雨、远处金属电车叮当铃、午夜合成器和弦与 `MediaStreamDestination`）、`src/exporters/`（`exportNeonFilm.ts` 20 秒 60fps WebM 影片导出与 2x 海报 PNG 导出）以及 `src/components/`（`CinemaHeader.tsx`、`NeonViewport.tsx`、`DirectorControls.tsx`、`NeonSignDrawer.tsx`）。
  - 页面加载后立即默认进入「霓虹深巷」机位与「午夜翡翠绯红」调色预设，完整框取层叠悬挑的绯红/翡翠绿/琥珀黄霓虹灯牌、滑行中的亮灯电车以及湿滑柏油路面的霓虹倒影。
  - 当环境不支持 WebGL2 时提供精美的插画级 Canvas2D 降级渲染；确保零控制台报错、零公历年份、零 `<a href='./'>` 链接。

## 变量
- [DISTRICT_NAME] — 夜色街区名称（默认：「翡翠十九巷」）。虚构的霓虹夜色街区名称
- [HERO_NEON_SIGN] — 核心主霓虹灯牌（默认：「金龙夜茶 · 深夜茶居」）。渲染在画面中央发光主灯牌上的自定义文字
- [TRAM_ROUTE] — 电车目的地电子水牌（默认：「04 · 海港环线」）。双层电车前额发光的目的地滚动字幕
- [CINEMA_CREDIT] — 影像工作室署名（默认：「霓虹映象工坊」）。印制在导出电影海报上的工作室署名
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/3d-neon-kowloon-diorama-cinema（默认：开启；如需移除请删除此行）

「页面与区块」中的示例文案均按上述默认值编写。如果你替换了自定义变量值，请按相同的篇幅、语气与结构重写每一处标题、段落、标签与画面文字；布局、色彩、字体与动效保持原规范不变。
请将所有文案、素材路径与链接统一集中存放在单一内容文件中（例如 `src/content.ts`），按区块键值组织，以便后续无需改动组件即可直接替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-neon-kowloon-diorama-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
