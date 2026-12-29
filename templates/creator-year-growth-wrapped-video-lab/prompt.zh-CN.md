> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 创作者年度增长回顾视频工坊

请严格按照下方规范构建此网站。将文中的 [VARIABLES] 替换为你的自定义值，其余设计、结构与交互保持一致。

## 简介
[BRAND] 是一款面向 [CREATOR_NAME]（[CREATOR_HANDLE]）及「[CHANNEL_LABEL]」的浏览器原生创作者年度增长回顾动态视频工坊。创作者可在页面中自定义新增关注数、总阅读与观看量、总点赞与收藏数、年度三大破圈代表作及社群里程碑，实时播放、精准拖拽并离线渲染由确定性 60fps 引擎驱动的 9:16 竖屏或 16:9 横屏动态数据短片——内置滚动数字里程表、发光上升折线图、彩带粒子爆发、程序化 Web Audio 合成器节拍、`#wrapped=` 无后端链接分享、一键 60fps WebM 视频录制与 2x 高清 PNG 封面导出。

- 目标受众：希望将 52 周受众增长周期转化为广电级社交动态数据短片的独立创作者、通讯专栏作者、视频频道主理人、播客制作人与独立内容出版者。
- 核心目标：首屏即呈现鲜活饱满、富有电影质感的动态视频画布，让创作者实时定制每一项数据与破圈作品，自由切换 16:9 横屏与 9:16 竖屏画幅，通过无状态 `#wrapped=` URL Hash 分享，并在浏览器本地 100% 离线导出无水印 60fps WebM 视频与 2x PNG 封面海报。
- 语气与质感：电影级动态视觉实验室邂逅发光庆典仪式感——高对比黑曜放映台配以电光品红、荧光青蓝与曜金光效，利落带感、数据真实可信，摒弃空泛营销套话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/syne (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。零后端、零服务端代码、零外部 API。
- 项目配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态资源在任意子路径下正确解析且不生成 Source Map。
  - 在 `src/main.tsx` 中通过 `@fontsource` 本地引入 Syne（600、700、800）、Plus Jakarta Sans（400、500、600、700）与 JetBrains Mono（400、500、600、700）；严禁请求外部字体 CDN。
  - 将全部默认创作者档案、受众增长数据、年度三大破圈代表作、社群里程碑、预设画像、配色主题与界面文案集中维护于单一 `src/content.ts` 文件中。
  - 在 `src/lib/reelEngine.ts` 中实现纯确定性 Canvas 2D 动效引擎 `renderAt(ctx, width, height, timeSec, state)`，所有视觉元素（极光光照、滚动里程表数字轮、发光上升折线、破圈作品展卡、固定种子彩带粒子轨迹）均严格由 `timeSec`（范围 `[0, 15]`）计算得出，确保 `t = 0` 即渲染构图饱满、亮度充沛的首屏主视觉帧（严禁黑屏或渐入空白帧）。
  - 在 `src/lib/shareHash.ts` 中实现 URL Hash 状态编解码器（`#wrapped=<base64url>`），配以安全的 `try/catch` 解析逻辑，异常 Hash 静默回退至默认状态且零控制台报错。
  - 在 `src/lib/audio.ts` 中实现程序化 Web Audio API 合成器节拍、章节切换推升音、交互点击音与终章庆典和弦，仅在用户首次手势后解锁，支持全局静音切换及可选 `MediaStreamDestination` 输出用于 WebM 混音。
  - 在 `src/lib/exporter.ts` 中实现一键离线 60fps `MediaRecorder` WebM 录制（同时支持 1920x1080 16:9 与 1080x1920 9:16 画布，MIME 优雅降级：`video/webm;codecs=vp9,opus` -> `video/webm;codecs=vp9` -> `video/webm`）以及 2x 高清 PNG 封面导出（16:9 为 2560x1440，9:16 为 1440x2560），全程纯本地 Canvas 2D 绘制以避免跨域画布污染。

## 变量
- [BRAND] — 视频工坊品牌名（默认：「脉动回响」）。显示在顶栏、视频角标与页脚中的虚构创作者年度增长回顾视频工作室名称。
- [CREATOR_NAME] — 默认创作者姓名（默认：「林知夏」）。贯穿动态数据短片与导出 PNG 封面的虚构创作者或出版人名称。
- [CREATOR_HANDLE] — 默认创作者账号（默认：「@zhixia.studio」）。展示在视频 HUD、开场主视觉卡与可分享社交封面中的创作者标识。
- [CHANNEL_LABEL] — 频道或内容形态（默认：「独立视频与设计通讯」）。不含任何真实商业平台商标的通用媒介形态描述。
- [CREATOR_TIER] — 创作者年度徽章称号（默认：「年度破圈叙事者」）。在终章彩带庆典与 PNG 封面中授予的荣誉印章称号。
- [HERO_MOTTO] — 年度回顾标语（默认：「52 周只输出高浓度信号」）。展示在开场首屏主视觉中的简短常青标语（不含公历年份）。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/creator-year-growth-wrapped-video-lab（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值撰写。若你修改了变量值，请将所有标题、正文、标签与数据同步改写为对应内容，保持相近字数、语气与结构；布局、配色、字体与动效保持不变。
请将全部文案、路径与链接统一存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/creator-year-growth-wrapped-video-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
