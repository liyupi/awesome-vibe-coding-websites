> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 浮世绘冬雪问候

严格按照以下说明构建本网站。请将 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互保持原样。

## 简介
由 [PRESS_NAME] 打造的画廊典藏级 **交互式浮世绘木版画冬雪圣诞问候工坊**，专为 [RECIPIENT_NAME] 题跋落款、寄赠人署名为 [SENDER_NAME]，画题为「[POEM_TITLE]」。整体忠实还原博物馆级传统木版套印工艺美学（`#F3ECE0` 温润手工楮皮和纸装裱卡纸、`#162742` 普鲁士蓝晕染（Bokashi）夜空、`#C43A2B` 矿石朱砂拱桥与落款印章、`#241F1C` 墨线炭黑、`#E8C478` 暖油灯纸琥珀、`#E9F1F7` 胡粉初雪白），匠心呈现一幅富有诗意且深度可交互的程序化 Canvas2D/WebGL 动态版画：（1）**多层木版套印构图**——程序化生成带天然纤维的楮皮和纸与细腻横向樱木木纹浮雕肌理，叠加于 8 层精细墨线勾勒的套色图层之上：渐变晕染夜空与弯月清辉、远方覆雪山脊、霜杉林间的重檐宝塔剪影、悬垂暖光纸灯笼的优美朱红拱桥、积雪微弯的前景松枝与点点冬红浆果，以及如经典木版画横纹般漾开灯笼倒影的静谧靛蓝河面；（2）**流体风场飘雪与可点击水灯祈愿**——指针或指尖轻拂即可向二维风场注入真实速度矢量，吹动 400+ 枚带纵深层次的木版画雪花与梅瓣翩跹偏转；轻点河面任意位置即可放飞一盏暖光**河面许愿水灯**，承载专属心愿字（如 `安宁`、`暖意`、`喜悦`、`安康`，或用户自定义祈愿词！），伴随波光倒影悠然顺流而下并拨响清越的五声音阶筝音；轻点桥畔灯笼或神社铜铃则会荡开静谧的同心光波涟漪；（3）**4 套木版套色印本（分色套印模式）**——一键重新滚墨切换 `普鲁士蓝雪夜`、`拂晓红梅`、`朱砂冬至暮色` 与 `月色银雾` 四款矿物颜料印本，更内置独具匠心的 **`木版分色试印层`** 检视开关，直观拆解 *墨线主版（Sumi Keyblock）*、*靛蓝晕染版（Indigo Bokashi）*、*朱砂印章版（Vermilion Seal）* 与 *完整套印成品* 如何精准套准！（4）**程序化 Web Audio 古筝、尺八与梵钟音景**——真实合成平调子/阴旋五声音阶拨弦古筝琶音、柔和气声尺八竹笛长音、轻柔冬雪微风氛围及深沉古铜梵钟余韵，并配备独立音轨推子；（5）**竖式题跋短册、定制朱砂落款印章、`#gift=` 分享链接与 2x 画廊装裱 PNG / 雪夜 WebM 导出**——自由编辑收礼人、寄赠人、画题、3 行冬日/圣诞诗句及朱红篆刻闲章图案（`仙鹤`、`冬松`、`雪花`、`明月` 或自定义双字母纹章），一键复制 `#gift=` 画卷分享链接、导出 **2x 博物馆卡纸装裱木版画 PNG**，或录制 **15 秒静谧雪夜水灯 WebM 影片**（含古筝原声！）。

- 目标受众：艺术爱好者、设计师、注重格调的节日赠礼人，以及寻求宁静隽永、博物馆级美学替代方案以告别浮夸商业贺卡的创作者。
- 核心目标：在第一帧即以令人屏息的浮世绘冬夜诗意打动观者，继而邀请其拂动冬风、放飞河面许愿水灯，并将亲笔署名的画廊版画馈赠挚爱。
- 整体基调：宁静、诗意、博物馆级版画匠心：天然矿物颜料、楮皮和纸纤维触感、柔和风场物理与沉思般的古筝余韵。

## 技术栈
- 前端框架：Vite 5 + React 18 + TypeScript
- 样式方案：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建产物：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中仅本地打包纯拉丁字符集 @fontsource/cormorant-garamond（500、600、700、600-italic）、@fontsource/dm-sans（400、500、600）与 @fontsource/jetbrains-mono（400、500）——严禁安装庞大 CJK 字体包。
  - 架构 16 个以上模块化 TypeScript 源码文件，分布于 src/woodblock/（washiTexture.ts 程序化楮皮纸纤维与横向樱木木纹离屏 Canvas；palettes.ts 4 套矿物颜料木版色板及试印图层隔离标记；sceneLayers.ts 墨线远山、宝塔、覆雪朱红拱桥、悬垂暖光灯笼、覆雪松枝与冬红浆果；fluidSnow.ts 跟随光标响应的风场飘雪与梅瓣物理引擎；riverLanterns.ts 可点击放飞的河面水灯、水波倒影与轻盈心愿签；printRenderer.ts 统一 60fps Canvas2D 木版合成器 + 2x 博物馆装裱画廊 PNG 与 60fps WebM 导出器）、src/audio/（kotoAudio.ts 程序化五声音阶拨弦古筝、气声竹笛和声垫音、古铜梵钟、雪风氛围及 MediaStreamDestination 捕获）、src/store/（printStore.ts 负责 `#gift=` URL 编解码）以及 src/components/（GalleryHeader.tsx、WoodblockCanvas.tsx、EditionAndProofBar.tsx、GreetingCartouche.tsx、CustomizerDrawer.tsx、ExportModal.tsx）。
  - 首屏即刻呈现装裱于温润楮皮和纸卡纸之上的全幅「普鲁士蓝雪夜」木版画：靛蓝河面上已有 3 盏暖光水灯悠然漂浮，右上方雅致落位象牙色竖式题跋短册与朱砂篆刻印章，细雪正轻柔拂过朱红拱桥。
  - 严格确保零控制台报错、零公历年份、零真实历史画师或博物馆名称，且杜绝 `<a href='./'>` 链接。
  - 在 Playwright 下针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 全面验证：点击河面放飞水灯、拂动风场、切换全部 4 套印本与分色试印层、定制题跋与朱砂印章、`#gift=` 链接分享及 PNG/WebM 导出。

## 变量
- [PRESS_NAME] — 木版画社名称（默认值：「桐木版画社」）。虚构的传统木版印刷工坊名称
- [RECIPIENT_NAME] — 版画受赠人（默认值：「叶初华」）。题写于竖式和纸题跋短册中的收礼人
- [SENDER_NAME] — 版画落款寄赠人（默认值：「景行与清浅」）。签署于木版画跋文处的寄赠人
- [POEM_TITLE] — 冬雪版画题名（默认值：「初雪夜灯记」）。呈现于竖式和纸短册上的诗意画题
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/ukiyo-e-winter-snowfall-greeting（默认：是；删除本行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。若你替换了变量值，请按相同的长度、语气与结构重写每一处标题、段落、标签与配图说明；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），并按区块建立键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ukiyo-e-winter-snowfall-greeting?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
