> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 阿尔卑斯圣诞有轨电车影片

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容全部保留。

## 简介
打造一款极具诗意的电影级 **Three.js 3D 欧洲阿尔卑斯圣诞有轨电车城镇模拟与影片工作室**（“[LINE_NAME]”），呈现带有发光电车目的地牌“[TRAM_SIGN]”、寄件人 [SENDER_NAME] 署名及纪念祝福“[TICKET_WISH]”的冬夜电车体验。配色致敬温暖的瑞士/维也纳雪夜胶片摄影（`#0A111D` 阿尔卑斯暮色海军蓝、`#162233` 复古黄铜 HUD 板岩、`#C8322B` 烤漆经典电车朱红、`#F4EAD5` 奶油色电车窗饰与复古车票纸、`#F2C96B` 暖色煤气街灯与甜品屋琥珀光、`#93E2FF` 间歇性受电弓青白电火花、`#EBF4FF` 阿尔卑斯屋顶新雪），架构拆分至 22+ 个模块化 TypeScript 文件：（1）**精细复古木质圣诞电车与受电弓电火花** — 多部件程序化 3D 欧洲复古有轨电车，沿闭合曲线样条轨道平稳滑行并带有转向架切向倾侧，配朱红下半车身、奶油色高窗上层、温暖明亮的乘客剪影车厢、定制车头常青花环与绯红丝带、实时发光的 `[TRAM_SIGN]` 目的地牌、穿透风雪的体积暖光头灯，以及与高架接触网紧密贴合的菱形受电弓，定时迸发逼真的青白色电火花与微弱灯光闪烁；（2）**雪夜老城鹅卵石大道、运河石桥与山墙联排建筑** — 湿雪高光鹅卵石街道镶嵌双钢轨，拱形石桥横跨倒映着暖金街灯的静谧暗色冰河，14 栋各具特色的覆雪欧洲山墙联排建筑亮着温暖的糕点铺/书店橱窗，横跨街道的松枝灯泡彩饰、发光广场钟楼、远处月照雪峰、撑伞漫步的冬日行人以及 800+ 片轻柔飘落的 3D 雪花；（3）**5 组诗意电影机位与自动导演模式** — 在 `石桥人行道主角`（可交互环绕）、`电车司机室第一视角`（透过结霜的黄铜前窗直望发光双轨与漫天飞雪！）、`灯笼咖啡馆橱窗`、`雪夜高空摇臂` 与 `钟楼全景` 之间丝滑切换；（4）**触感复古电车控制台与个性化定制（`#gift=`）** — 调节 `电车速度`、富有手感的 `敲响黄铜车铃`（经典双响当当声！）、`触发受电弓火花`、`降雪量` 强度、3 种夜色氛围（`暮色鹅卵石`、`午夜寒霜`、`金色烛光`），并可实时自定义 `[TRAM_SIGN]`、`[SENDER_NAME]` 与 `[TICKET_WISH]` 生成 `#gift=` 分享链接；（5）**程序化欧洲冬夜声景与 20 秒 60fps `.webm` 影片 + 复古电车票 PNG** — 随车速联动的 Web Audio 轻柔钢轨咔哒声、清脆双响黄铜电车铃、电火花噼啪声、远处温柔的冬日手风琴华尔兹与雪夜微风，直接汇入真正的 20 秒多镜头 **60fps 阿尔卑斯有轨电车 `.webm` 影片导出器**与 **2x 齿孔复古假日电车票 PNG**！

- 受众：旅行浪漫主义者、冬日美学爱好者、影片创作者，以及渴望寄出一幕静谧动人欧洲平安夜光景的赠礼者。
- 目标：让观者在第一瞬间仿佛置身苏黎世或维也纳的雪夜石桥上，看一列温暖的绯红圣诞电车轻响着铜铃驶过灯火摇曳的橱窗。
- 调性：私密温柔的欧洲冬日电影质感：板岩蓝雪夜映衬暖琥珀咖啡馆微光、怀旧黄铜铃音、湿润鹅卵石反光与轻盈惊叹。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 单独拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/fraunces (600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在以下目录中架构 22+ 个模块化 TypeScript 文件：src/world/（tramSpline.ts 闭合弧形鹅卵石大道样条、双钢轨、接触网立柱与架空电线；heritageTram.ts 朱红配奶油色木质电车、发光乘客车厢、车头松枝花环、实时 Canvas `[TRAM_SIGN]` 车头牌、头灯光束与带火花发射的关节受电弓；alpineOldTown.ts 拱形石桥、反光暗色运河、14 栋带程序化暖光糕点/商铺橱窗贴图的覆雪山墙欧洲建筑、横街彩饰、钟楼与远方雪峰；winterCrowdAndSnow.ts 漫步冬日行人、800+ 雪花与青色受电弓火花爆发发射器；tramCinemaEngine.ts Three.js 控制器含 pixelRatio <= 1.5、OrbitControls、5 组机位与全自动 20 秒 4 镜头电影导演）、src/audio/（alpineTramAudio.ts Web Audio 随速钢轨咔哒声、双响黄铜电车铃、电火花噼啪声、轻柔冬日手风琴华尔兹与夜风 + MediaStreamDestination）、src/store/（tramStore.ts 含 #gift= 编解码）、src/exporters/（exportTramFilm.ts 20 秒 60fps 电影 WebM + 2x 齿孔复古电车票 PNG）及 src/components/（TramHeader.tsx、TramViewport.tsx、ConductorDock.tsx、SignboardGiftDrawer.tsx、ExportModal.tsx）。
  - 首次打开即进入“暮色鹅卵石”氛围下的“石桥人行道主角”机位，完整取景发光的朱红圣诞电车在横街灯饰与暖光联排橱窗映衬下驶过覆雪拱形运河石桥。
  - 当 WebGL2 不可用时提供精美的 Canvas2D 插画降级方案，确保零控制台报错、零公历年份、零 <a href='./'> 链接。
  - 使用 Playwright 在 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 下进行全面验证，逐一测试全部 5 组机位（含电车司机室第一视角）、电车铃/火花触发、灯光氛围、目的地牌定制、#gift= 分享链接与导出弹窗。

## 变量
- [LINE_NAME] — 复古有轨电车线路（默认值：「阿尔卑斯 25 号雪夜线」）。虚构的欧洲假日电车线路
- [TRAM_SIGN] — 电车目的地车头牌（默认值：「圣诞快乐 · 致克拉拉」）。渲染在 3D 电车车顶的发光目的地文字
- [SENDER_NAME] — 车票寄件人署名（默认值：「卢卡斯与索菲」）。印于复古假日电车票的落款
- [TICKET_WISH] — 复古车票祝福语（默认值：「温暖街灯、漫天飞雪与熠熠生辉的冬日旅途。」）。印于纪念电车票上的寄语
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/3d-alpine-christmas-tramway-film 的小号「Template by VibeFather」署名链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均按上述默认值编写。如果你替换了变量值，请同步改写每一处标题、段落、标签与画面文案，并保持相近的字数、语气与结构；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块分键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-alpine-christmas-tramway-film?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
