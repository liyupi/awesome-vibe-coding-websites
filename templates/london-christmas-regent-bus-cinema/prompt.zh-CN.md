> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 伦敦圣诞摄政街巴士影院

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容全部保留。

## 简介
打造一款令人惊叹的电影级 **Three.js 3D 伦敦圣诞大道与双层巴士模拟工作室**（“[ROUTE_TITLE]”），呈现带有发光 LED 车头牌“[BUS_DESTINATION]”、寄件人 [SENDER_NAME] 署名及纪念寄语“[TICKET_NOTE]”的伦敦节日巴士体验。配色致敬质感华丽的伦敦西区假日电影（`#070B14` 泰晤士暮色海军蓝、`#131B2B` 复古板岩 HUD、`#D21F2B` 标志性伦敦绯红双层巴士与电话亭、`#F7D174` 璀璨横跨的金色天使之翼灯棚、`#FFF3D1` 温暖橱窗与上层车厢灯光、`#8CC8FF` 湿润柏油雨雪镜面高光），架构拆分至 24+ 个模块化 TypeScript 文件：（1）**弧形乔治亚石灰岩大道与 7 座宏伟金色天使之翼灯棚** — 宏大的弧形新古典主义立面，配程序化点亮的百货公司圣诞橱窗、拱形上层窗扇、覆霜屋顶檐口、标志性发光红色英式电话亭、黑色铸铁街灯，以及 7 座由数百颗实例化暖色 LED 灯泡构成、横跨整条雪夜大道的对称**发光金色天使之翼与星光凌空灯棚**；（2）**主角动态红色圣诞双层巴士与烤漆黑色出租车** — 精细雕塑的两层红色伦敦巴士沿湿润反光的弧形柏油路面平稳滑行，拥有温暖明亮的上下层车厢内饰、乘客剪影、保险杠常青花环、动态 Canvas2D 发光 LED 车头牌（`[BUS_DESTINATION]`）、明亮体积前照灯、双红色尾灯，并有 6 辆动态伦敦黑色出租车在 900+ 片飘落 3D 雪花中投下波光粼粼的路面倒影；（3）**5 组电影级机位与全自动 20 秒导演短片** — 在 `天使灯棚主角环绕`、`上层前排第一视角`（端坐二层最前排玻璃窗后，直接从高耸的金色天使灯棚正下方滑行穿过！）、`人行道巴士跟拍`、`红色电话亭街景` 与 `西区高空摇臂` 之间丝滑切换；（4）**实时售票员与氛围控制台** — 切换 3 种伦敦冬夜氛围（`暮色雨雪`、`冰霜午夜`、`金色节礼日黄昏`），调节 `巴士速度`、`降雪量`、`灯棚闪烁`，按下 `按响巴士车铃`（还原经典双响叮当声！），并实时自定义 `[BUS_DESTINATION]` / `[SENDER_NAME]` / `[TICKET_NOTE]` 生成 `#gift=` 分享链接；以及（5）**程序化大本钟报时与伦敦冬日爵士配乐 + 20 秒 60fps `.webm` 影片与复古红色巴士车票 PNG 导出**！

- 受众：旅行爱好者、假日影片创作者、奢侈品牌，以及希望送出极具辨识度的伦敦圣诞视觉珍藏的赠礼者。
- 目标：第一帧即带来直击心灵的震撼体验——舒展的金色天使之翼悬垂于红色双层巴士之上，穿行于灯火璀璨的雪夜伦敦街头，并奉上令人难忘的上层前排第一视角乘车之旅。
- 调性：经典英伦冬日电影质感：璀璨金色天使灯棚、烤漆伦敦绯红、湿润柏油夜色倒影与温暖威斯敏斯特钟声。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 单独拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/cormorant-garamond (600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在以下目录中架构 24+ 个模块化 TypeScript 文件：src/london/（avenueSpline.ts 舒展弧形湿润反光乔治亚大道与人行道，georgianFacades.ts 带程序化温暖百货节日橱窗与红色电话亭的新古典石灰岩建筑，angelCanopies.ts 7 座璀璨舒展的金色天使之翼凌空 LED 灯拱，doubleDeckerBus.ts 精细红色双层圣诞巴士含发光内饰、动态 `[BUS_DESTINATION]` LED 车头牌、保险杠花环与前灯 + 动态伦敦黑色出租车，londonWeather.ts 900+ 飘落 3D 雪花与湿润地面散景倒影，londonEngine.ts Three.js 控制器含 pixelRatio <= 1.5、OrbitControls、含上层前排第一视角在内的 5 组电影机位与全自动 20 秒多镜头导演短片）、src/audio/（londonWinterAudio.ts 程序化 Web Audio 威斯敏斯特大本钟报时、温暖爵士铜管/钢琴、双响售票员车铃与轻柔街雪声 + MediaStreamDestination）、src/store/（londonStore.ts 含 #gift= 编解码）、src/exporters/（exportLondonFilm.ts 20 秒 60fps 电影 WebM + 2x 复古伦敦巴士车票 PNG）及 src/components/（LondonHeader.tsx、LondonViewport.tsx、RouteDirectorDock.tsx、DestinationGiftDrawer.tsx、ExportModal.tsx）。
  - 首次打开即进入“暮色雨雪”氛围下的“天使灯棚主角环绕”机位，完整呈现横跨于红色圣诞双层巴士上方的发光金色天使之翼灯拱、波光粼粼的湿润路面倒影以及点亮的 `[BUS_DESTINATION]` LED 屏。
  - 当 WebGL2 不可用时提供精美的 Canvas2D 插画降级方案，确保零控制台报错、零公历年份、零 <a href='./'> 链接。
  - 使用 Playwright 在 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 下进行全面验证，逐一检查全部 5 组机位（尤其是上层前排第一视角）、灯光氛围、巴士车铃、自定义 LED 车头牌、#gift= 分享链接以及导出弹窗。

## 变量
- [ROUTE_TITLE] — 伦敦假日线路（默认值：「西区 25 号圣诞专线」）。虚构的伦敦冬日巴士线路
- [BUS_DESTINATION] — 发光 LED 车头牌（默认值：「圣诞快乐 · 致夏洛特」）。显示在 3D 红色双层巴士上的发光目的地文字
- [SENDER_NAME] — 车票寄件人署名（默认值：「奥利弗与艾玛」）。印于复古伦敦假日巴士车票的落款
- [TICKET_NOTE] — 假日车票寄语（默认值：「金色天使灯影、落雪长街与熠熠生辉的冬夜。」）。印于纪念红色巴士车票上的祝福语
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/london-christmas-regent-bus-cinema 的小号「Template by VibeFather」署名链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均按上述默认值编写。如果你替换了变量值，请同步改写每一处标题、段落、标签与画面文案，并保持相近的字数、语气与结构；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块分键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/london-christmas-regent-bus-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
