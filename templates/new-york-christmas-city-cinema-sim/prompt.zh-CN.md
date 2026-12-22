> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 纽约圣诞城市影院模拟

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
打造一座令人叹为观止的电影级 **Three.js 3D 纽约圣诞城市飞雪模拟与假日影片工作室**（'[PLAZA_NAME]'），点亮展示来自 [SENDER_NAME] 的霓虹灯牌「[MARQUEE_LINE]」与珍藏寄语「[CARD_NOTE]」。配色致敬经典曼哈顿假日电影（`#060B16` 冬夜蓝调暮色、`#111B2E` 装饰艺术磨砂玻璃 HUD、`#F5C469` 暖石灰岩与旗舰云杉灯串金、`#E03E36` 红宝石挂饰与车尾灯辉光、`#F5B700` 黄色出租车倒影琥珀、`#9DD6FF` 泛光冰场冰面蓝、`#F2F6FC` 漫天飞雪白），横跨 22 个以上模块化 TypeScript 文件架构：(1) **旗舰假日广场与下沉式溜冰场**——阶梯花岗岩观景长廊、高耸的 30 层立体 3D 圣诞云杉树（配 1,200+ 实例化闪烁暖金/红宝石/祖母绿彩灯、层叠丝带花环、旋转多面玻璃水晶顶星）、镀金庭院雕塑视觉焦点、节日常青柱廊拱门，以及高反射下沉式溜冰场，场内 14 位平滑动画溜冰剪影沿 8 字样条曲线滑行并拖出晶亮冰刀火花；(2) **流光装饰艺术大道与鲜活车流**——高耸的退台式石灰岩摩天大楼（程序化生成灯火通明窗格与百货节日橱窗立面贴图）、动态渲染 `[MARQUEE_LINE]` 文本的发光灯牌、积雪微湿的大道柏油路面承载 10 辆动画黄色出租车与 1 辆假日双层巴士（配明亮车灯锥、红色刹车灯与流光地面倒影），叠加袅袅升腾的白色街面通风口蒸汽与 900+ 随风飞舞的 3D 雪花；(3) **5 组电影级机位与自动导演短片**——在「广场主景环绕（`Plaza Hero Orbit`，支持鼠标拖拽环视）」、「出租车行车视角（`Cab Dashcam POV`，沿雪夜大道呼啸穿过巨型圣诞树！）」、「冰场贴地低飞（`Ice Rink Low Glide`）」、「中城航拍摇臂（`Midtown Drone Crane`）」与「节日橱窗推轨（`Holiday Window Dolly`）」之间丝滑插值切换，并支持一键开启 `Cinema Auto-Director` 自动导演分镜时间线；(4) **氛围与鲜活城市控制台**——切换 3 种光影心境（`Blue Hour Dusk` 蓝调黄昏、`Midnight Blizzard` 午夜暴雪、`Golden Frost` 金辉霜夜），调节「降雪强度（`Snowfall Intensity`）」、「车流与滑冰节奏（`Traffic & Skater Tempo`）」、「树灯闪烁模式（`Tree Sparkle Mode`：`Classic Warm` 经典暖金、`Ruby & Gold` 红宝鎏金、`Northern Crystal` 北境冰晶）」，并通过实时定制抽屉与 `#gift=` 分享链接个性化 `[MARQUEE_LINE]` / `[CARD_NOTE]`；(5) **程序化曼哈顿冬夜爵士四重奏与 20 秒 60fps `.webm` 城市短片导出**——丰润的 Web Audio 爵士四重奏（行进低音提琴、刷扫军鼓、暖色调 Rhodes 冬日和弦、偶现弱音铜管华彩、远处雪橇铃声与细腻街景环境声）洁净路由至真实的 20 秒多机位 **60fps 假日城市影院 `.webm` 导出器**（自动编排 4 个镜头并可选影院宽银幕黑边！）外加 **2 倍高清中城假日明信片 PNG**！

- 目标受众：寻求一款令人难忘、可自由定制并能直接导出成片的 3D 城市圣诞模拟体验的创作者、品牌方、假日贺卡寄送者与都市电影爱好者。
- 核心目标：带来瞬间「天啊，这竟然是在 WebGL 里实时跑的？！」的惊艳时刻——标志性巨型亮灯圣诞树、溜冰场、黄色出租车与漫天飞雪在实时 3D 中鲜活运转，一键轻松导出成片。
- 语调风格：经典冬夜大都市浪漫——深邃蓝调暮色映衬温暖金黄橱窗辉光、湿润路面上的出租车倒影、清冽飞雪与天鹅绒般的假日爵士乐。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/cormorant-garamond (600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 按 22+ 个模块化 TypeScript 文件组织架构：src/world/（citySkyline.ts 退台式装饰艺术摩天楼群 + 程序化亮窗与假日橱窗 Canvas 贴图 + 动态发光灯牌；flagshipTree.ts 多层云杉树 + 1,200+ 实例化闪烁 LED + 旋转水晶顶星 + 柱廊拱门；skatingRink.ts 高反射冰面广场 + 14 位样条动画溜冰者与冰迹火花；avenueTraffic.ts 湿滑反光大道 + 动画黄色出租车 + 带车灯锥与尾灯的假日巴士；atmosphereFx.ts 900+ 随风飘舞 3D 雪花 + 升腾街口蒸汽 + 金色散景光斑精灵；nycCinemaEngine.ts Three.js 核心引擎，限制 pixelRatio <= 1.5、集成 OrbitControls、5 组电影机位、自动 20 秒 4 镜头导演卷轴与柔和影院构图）、src/audio/（manhattanJazzAudio.ts 程序化 Web Audio 冬夜爵士四重奏 + 铃声 + 城市冬风 + MediaStreamDestination）、src/store/（cinemaStore.ts，支持 #gift= 编解码）、src/exporters/（exportCityFilm.ts 20 秒 60fps 音画同步 WebM + 2x 中城明信片 PNG），以及 src/components/（CinemaHeader.tsx、CityViewport.tsx、DirectorConsole.tsx、MarqueeGiftDrawer.tsx、FilmExportModal.tsx）。
  - 首次打开即进入「蓝调黄昏（Blue Hour Dusk）」下的「广场主景环绕（Plaza Hero Orbit）」，完整取景高耸亮灯云杉、溜冰者滑行的发光冰场、沿雪夜大道驰过的晶亮黄的与动态 `[MARQUEE_LINE]` 霓虹灯牌。
  - 当 WebGL2 不可用时提供精美的手绘风 Canvas2D 降级场景；零控制台报错、零日历年份、零 `<a href='./'>` 链接。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 全面验证：覆盖全部 5 个机位、3 种光影心境、灯牌定制、`#gift=` 分享状态以及 PNG/WebM 导出弹窗。

## 变量
- [PLAZA_NAME] — 都市广场名称（默认：「中城冬日广场」）。原创虚构冬日大道广场标题
- [MARQUEE_LINE] — 发光灯牌文案（默认：「圣诞快乐 · 玛雅」）。实时渲染在 3D 大道上的霓虹灯牌祝福语
- [SENDER_NAME] — 短片寄件人署名（默认：「艾琳娜 & 诺亚」）。署名于假日明信片与短片片尾演职员表
- [CARD_NOTE] — 假日明信片寄语（默认：「愿漫天飞雪、暖意灯火与永恒魔力，点亮你的整个冬日。」）。展示于导出的明信片与礼赠开启画面
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/new-york-christmas-city-cinema-sim（默认：保留；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同长度、语调与结构重写所有标题、段落、标签与配图说明。布局、配色、字体与动效保持原样。
将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/new-york-christmas-city-cinema-sim?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
