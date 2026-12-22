> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 传家宝圣诞微缩景观玻璃罩

请严格按照以下说明构建此网站。请将所有 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互请完整保留。

## 简介
构建一座精致典雅、博物馆级质感的 **Three.js 3D 传家宝玻璃钟罩圣诞微缩景观与摇雪工坊**（「[ATELIER_NAME]」），由赠礼人 [SENDER_NAME] 为 [RECIPIENT_NAME] 专属镌刻黄铜铭牌寄语「[PLAQUE_MOTTO]」。视觉氛围宛如幽暗奢华的古董珍玩陈列柜（`#0B090E` 陈列柜午夜黑、`#19141E` 暗丝绒 HUD 面板、`#5C3824` 手工车削胡桃木底座、`#E6BD63` 拉丝传家黄铜环与镌刻铭牌、`#FFF2CE` 暖光微缩小屋/灯塔窗灯、`#E8F5FF` 晶莹折射玻璃钟罩），规划 24+ 个模块化 TypeScript 文件：（1）**高挑折射玻璃钟罩与专属镌刻胡桃木黄铜底座** — 弧度优雅的玻璃钟罩（`MeshPhysicalMaterial` 具备清漆高光、细腻菲涅尔边缘反光与精致底座唇边），稳坐于手工车削木质底座之上，支持 4 种底座木饰面切换（`深胡桃木`、`乌木橡木`、`北欧白桦`、`勃艮第漆木`），正面镶嵌一块光洁弧面黄铜铭牌，动态绘制纹理 `FOR [RECIPIENT_NAME] · [PLAQUE_MOTTO]`；（2）**4 座精雕细琢、可随时切换的冬日微缩世界** — `01 · 阿尔卑斯星光礼拜堂`（陡峭覆雪教堂尖顶、彩色玻璃发光玫瑰窗、挂霜冷杉与暖光街灯）、`02 · 冬港石砌灯塔`（红白相间石质灯塔搭配旋转金色光束锥、覆冰礁石与温馨守塔人小屋）、`03 · 午夜古董玩具铺`（暖光弧形维多利亚凸窗陈列着微缩玩具，门外伫立点亮的街角圣诞树），以及 `04 · 驯鹿极光林间空地`（精雕雄鹿与幼鹿伫立在泛着微光的冰封泉畔，头顶流淌闪烁的翡翠微极光薄雾！）；（3）**物理抓取摇晃流体雪涡与 24K 金粉引擎** — 快速拨动指针或点击 `摇动玻璃罩！`，整个钟罩基于阻尼弹簧物理真实倾摆，同时对严格限定在玻璃圆柱+半球体积内的 **1,500 枚悬浮雪花与金箔碎屑** 施加旋转涡流拖拽，随后缓缓飘落沉降；（4）**八音盒钢片琴与细腻玻璃摇雪铃音 Web Audio** — 与摇晃湍流实时联动的轻柔晶莹雪旋摩擦声 + 3 首怀旧八音盒钢片琴摇篮曲；以及（5）**可分享的定制玻璃罩 `#gift=` 链接、2x 藏家礼盒卡片 PNG 与 20 秒摇雪揭幕 `.webm` 视频导出**！

- 目标受众：收藏爱好者、室内设计迷、节日送礼者，以及所有迷恋玻璃罩内精致微缩世界的人。
- 目标：让访客第一眼就忍不住想摇一摇玻璃罩、依次切换全部 4 座微缩世界、拉近细赏旋转灯塔光束与教堂彩窗，并为挚爱之人亲手镌刻一座专属珍藏。
- 语调：传家珍玩般的奇幻暖意：画廊玻璃镜面反光、温润微缩钨丝暖光、手工车削胡桃木艺与疗愈旋雪氛围。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/cormorant-garamond (600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在以下目录中构建 24+ 个模块化 TypeScript 文件：src/dome/（clocheBuilder.ts 高挑弧顶折射玻璃钟罩、4 种木饰面车削底座与动态弧面黄铜镌刻铭牌；worldChapel.ts 覆雪阿尔卑斯礼拜堂 + 彩绘玻璃窗 + 冷杉；worldLighthouse.ts 冬港灯塔 + 旋转体积光束 + 冰封浪礁；worldToyShop.ts 暖光维多利亚凸窗玩具铺 + 街角圣诞树；worldReindeer.ts 精雕冬日雄鹿与幼鹿 + 冰封山泉 + 微极光薄雾；vortexSnow.ts 严格约束在钟罩内部的 1,500 粒子流体雪涡与 24K 金粉物理；domeEngine.ts Three.js 主控，pixelRatio <= 1.5、OrbitControls、阻尼摇晃倾摆运动学与 3 种影棚灯光氛围）、src/audio/（clocheAudio.ts Web Audio 钢片琴八音盒旋律 + 湍流响应晶莹雪旋声 + MediaStreamDestination）、src/store/（domeStore.ts 含 #gift= 编解码）、src/exporters/（exportDome.ts 20 秒摇雪揭幕 WebM 与 2x 藏家卡片 PNG），以及 src/components/（DomeHeader.tsx、ClocheViewport.tsx、WorldAndShakeDock.tsx、PlaqueDrawer.tsx、ExportModal.tsx）。
  - 打开页面即呈现「阿尔卑斯星光礼拜堂」，细雪与金箔在晶莹玻璃钟罩内轻盈旋转，下方黄铜铭牌熠熠生辉，并清晰展示 `摇动玻璃罩！` 与 4 座微缩世界切换胶囊。
  - 当 WebGL2 不可用时提供精美的 Canvas2D 插画风玻璃罩降级呈现，保持零控制台报错、零公历年份与零 <a href='./'> 链接。

## 变量
- [ATELIER_NAME] — 珍玩工坊品牌（默认：「琉璃钟罩工坊」）。虚构的奢华微缩玻璃罩工坊
- [RECIPIENT_NAME] — 铭牌镌刻收礼人（默认：「诺拉」）。镌刻于底座弧面黄铜铭牌
- [SENDER_NAME] — 礼卡落款赠礼人（默认：「丹尼尔」）。签署于藏家定制礼卡
- [PLAQUE_MOTTO] — 黄铜铭牌镌刻寄语（默认：「冬日微光，长明不熄」）。镌刻在正面黄铜铭牌上的永恒短语
- [CREDIT] — 在页脚保留一个小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-heirloom-christmas-diorama-dome（默认：是；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的篇幅、语调与结构重写所有标题、段落、标签与配图描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-heirloom-christmas-diorama-dome?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
