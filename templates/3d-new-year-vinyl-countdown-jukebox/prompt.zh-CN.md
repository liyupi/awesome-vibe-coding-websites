> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 新年黑胶倒计时点唱机

请严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的值；其余设计、布局与交互保持不变。

## 简介
打造一款温暖、富有触感的中世纪现代风 Three.js 3D 新年黑胶派对点唱机与定制唱片封套赠礼工作室（'[BRAND]'），整体视觉围绕暖亚麻纸（`#F5EFE4`）、烘焙奶油羊皮纸（`#EAE0CF`）、油润胡桃木（`#4A2B18`）、拉丝香槟黄铜（`#C89B49`）、温润琥珀光晕（`#E6B85C`）与酒红封蜡天鹅绒（`#8E2B2A`）展开，为 '[RECIPIENT_NAME]' 制作一张由 '[SENDER_NAME]' 题献的典藏级定制唱片（'[SLEEVE_TITLE]' — '[DEDICATION]'）。采用清晰的模块化 TypeScript 项目架构，将全部可编辑默认值、曲目内页说明、黑胶压制版本与界面文案集中存放在 `src/content.ts` 中：(1) **温暖中世纪胡桃木与拉丝黄铜 3D 黑胶唱机舞台及斜倚唱片封套** —— 置于从午后暖阳过渡到烛光氛围的暖亚麻试听室中，摆放于温润浅橡木边柜之上：渲染雕塑感油润胡桃木唱机底座（程序化 Canvas2D 胡桃木纹反照率与凹凸贴图、柔和倒角、黄铜避震脚钉、内嵌拉丝香槟黄铜操控面板、泛着温润琥珀光的电子管灯罩、触感转速/音量旋钮及微亮模拟 VU 电平光条）、精加工配重拉丝黄铜转盘（带精细频闪测速圆点）、持续旋转的香槟大理石纹黑胶唱片（程序化大理石流纹 + 同心微纹各向异性径向高光着色器 + 实时重绘的 Canvas2D 中心纸质碟标，展示 `[BRAND]`、`[SLEEVE_TITLE]`、`MIDNIGHT EDITION · FIRST ISSUE`、`33⅓ RPM` 与 `FOR [RECIPIENT_NAME]` —— 严禁任何公历年份或具体日期），以及带万向节底座、配重锤、抬臂拨杆与红宝石唱针头的拉丝黄铜 S 形机械唱臂；在唱机一侧的胡桃木画架上，斜倚陈列着一张高清晰度 3D 方形**定制黑胶唱片封套**（通过实时高 DPI Canvas2D 贴图渲染），确保首屏第一帧便同时将旋转的大理石纹黑胶唱盘与插画纸质封套完整呈现在视觉核心；(2) **交互式点击落针黄铜唱臂、音轨定位与发光实时均衡器光环** —— 访客可直接点击 3D 黄铜唱臂、轻触旋转中的黑胶唱盘或点击 **`落针播放`**（Drop Needle），令唱臂从黄铜臂托平稳旋入并轻落红宝石唱针至当前所选曲目的纹路轨带（触发清脆机械拨杆咔嗒声、轻柔入轨低频落针声、温润黑胶底噪噼啪声并启动对应音乐演奏）；点击唱盘上的 4 道音轨区间或底部 4 首曲目按钮，唱臂会平滑向内滑移至对应纹路半径；围绕黄铜转盘外缘悬浮的多层同心 **3D 发光实时均衡器光环**（温润香槟金发光着色器光环，并将柔和琥珀光晕漫射至胡桃木底座）会实时响应 Web Audio `AnalyserNode` 的 FFT 频段跃动（静音或暂停时平滑回落为轻柔的谐波琥珀呼吸光，让画面始终灵动有温度）；(3) **四首原创程序化 Web Audio 合成午夜乐曲（零外部音频文件）** —— 在 `src/audio/vinylSynth.ts` 中编写真正的多声部音乐级 Web Audio 合成引擎，100% 用代码实时生成四首风格迥异、编曲丰满的午夜曲目及唱机拟音（机械开关咔嗒、唱针落轨微震、可调强度的温暖黑胶底噪与细微爆豆声、温润午夜钟声）：**`01 · 丝绒爵士`（Velvet Jazz）**（92 BPM，温暖电钢琴 maj7/min9 和声、拨弦立式贝斯行走低音、轻扫军鼓与吊镲气音、抒情弱音铜管旋律）、**`02 · 午夜合成波`（Midnight Synthwave）**（108 BPM，闪烁模拟复音琶音、厚润失谐铜管铺底和弦、脉动复古贝斯线、温暖门控军鼓）、**`03 · 香槟 Lo-Fi`（Champagne Lo-Fi）**（82 BPM，磁带微颤电钢和弦、轻摇摆低通底鼓与边击律动、晶莹钢片琴/拇指琴点缀、惬意黑胶暖感），以及 **`04 · 烛光华尔兹`（Candlelight Waltz）**（104 BPM，柔和 3/4 拍原声竖琴琶音、清透八音盒钟琴主旋律、温厚大提琴长音低音）；音频严格在首次用户交互后才解锁启动，并在顶栏常驻清晰可见的静音/开启切换按钮；(4) **动态常青午夜倒计时与 `午夜旋转` 庆典编排** —— 展示等宽数字对齐的实时动态午夜倒计时（`DD : HH : MM : SS`），通过 `new Date()` 动态计算距下一个本地午夜新年的剩余时间，绝不出现任何公历年份或具体日期；点击 **`午夜旋转`**（Midnight Spin）将启动 5 秒温润钟声倒数，随后自动平稳落针、令金色均衡器光环璀璨绽放、在试听边柜上方缓缓飘落香槟金与酒红纸箔碎屑，并滑入暖纸质感的**黑胶题献典藏卡**；(5) **可折叠唱片封套与压制工坊抽屉、`#gift=` 分享链接、2x 方形唱片封面 PNG 与 60fps WebM 导出** —— 右侧可折叠暖纸拉丝黄铜抽屉（初始加载时严格默认收起）允许用户实时编辑 `[SLEEVE_TITLE]`、`[RECIPIENT_NAME]`、`[SENDER_NAME]`、`[DEDICATION]`，在 4 款 3D 黑胶压制材质（`香槟大理石` / `酒红天鹅绒` / `琥珀玳瑁纹` / `象牙珍珠白`）与 4 套原创程序化中世纪现代封套艺术版式（`日光沙龙` / `丝绒缎带` / `星光音纹` / `植物烫金`）之间即时切换，调节黑胶暖噪与光环亮度，一键复制紧凑 base64url 编码的 `#gift=` 分享链接（`复制 #gift= 赠礼链接` + `预览拆封效果`），离线导出高清 2x（`2048×2048`）哑光棉纸方形黑胶封面 PNG（含细腻唱片环压印纹理、烫金标题、手写寄语、Side A/B 四首曲目表与 'New Year Press · Midnight Edition · First Issue' 版权尾注 —— 零公历年份与日期），以及直接通过浏览器 `MediaRecorder` 离线录制 6 秒 60fps 旋转黑胶唱盘 `.webm` 视频片段。

- 目标受众：音乐爱好者、黑胶收藏家、新年派对主理人、追求心意仪式感的送礼者，以及想为挚友定制专属可交互音乐礼物的创意设计师。
- 核心目标：呈现一座博物馆级中世纪现代风 3D 黑胶点唱机与唱片封套赠礼工坊，让访客亲手落下黄铜唱臂播放四首程序化 Web Audio 午夜乐曲并欣赏实时均衡器光环，自由定制并通过 `#gift=` 分享专属唱片，离线导出 2x 方形唱片封面 PNG 与 60fps WebM 动画片段。
- 整体气质：温暖的中世纪模拟奢华感 —— 沐浴暖光的奶油棉纸、油润胡桃木器物工艺、拉丝香槟黄铜、温润电子管琥珀光晕、惬意黑胶底噪与真挚亲密的新年心意。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/caveat (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态产物至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'`、`build: { sourcemap: false, target: 'es2020' }`，并通过 `manualChunks` 将 `three` 独立拆分为单独 vendor chunk。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（500、600、700）、`@fontsource/caveat`（500、600、700）、`@fontsource/dm-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600），确保所有字体本地打包进 `dist/`，零外链字体请求。
  - 将全部可编辑文案、变量默认值、4 首曲目内页说明、4 款黑胶压制配色、4 套中世纪封套艺术主题、镜头预设名称与界面标签统一集中于单一清晰的 `src/content.ts` 文件中。
  - 按职责清晰拆分源码模块：`src/content.ts`、`src/scene/`（`engine.ts`、`listeningRoom.ts`、`turntablePlinth.ts`、`vinylDisc.ts`、`tonearmRig.ts`、`equalizerRings.ts`、`sleeveStand.ts`、`confettiMotes.ts`、`proceduralTextures.ts`、`cameraRig.ts`）、`src/audio/vinylSynth.ts`、`src/utils/`（`countdown.ts`、`giftHash.ts`、`sleeveCanvas.ts`、`pngExport.ts`、`videoExport.ts`）以及 `src/components/`（`TopBar.tsx`、`JukeboxDock.tsx`、`DedicationCard.tsx`、`SleeveAtelierDrawer.tsx`、`GiftArrivalRibbon.tsx`、`ToastNotice.tsx`）。
  - 初始化 `WebGLRenderer` 时采用 `{ antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }`，严禁设置 `failIfMajorPerformanceCaveat: true`，将 `pixelRatio` 限制为 `Math.min(window.devicePixelRatio, 1.5)`，使用 `ACESFilmicToneMapping`（`toneMappingExposure: 1.12`），并通过程序化 Canvas/RoomEnvironment 构建明亮温暖的中世纪工作室 PMREM 环境反射贴图，确保油润胡桃木、拉丝香槟黄铜、大理石纹黑胶与亚麻纸封套即便在无头软件 WebGL 渲染下也层次通透、光泽细腻。

## 变量
- [BRAND] — 展示于页眉、黑胶中心纸质碟标与 2x 封面版权尾注的虚构中世纪黑胶压制工坊或试听室名称（默认值：「声屿黑胶工坊」）。原创中世纪现代音频工坊或独立唱片社名称（2–4 个词，严禁真实商业品牌）。
- [SLEEVE_TITLE] — 印制于 3D 唱片封套、黑胶中心碟标与 2x PNG 封面的定制烫金专辑标题（默认值：「午夜丝绒时分」）。常青典雅的新年黑胶标题（简洁有力，零公历年份或具体日期数字）。
- [RECIPIENT_NAME] — 印制于黑胶中心碟标、赠礼拆封丝带与题献卡上的收礼人姓名（默认值：「林知微与挚友们」）。接收这张定制新年黑胶唱片的对象或好友圈。
- [SENDER_NAME] — 落款于黑胶题献卡、`#gift=` 赠礼横幅与封套寄语底部的送礼人手写签名（默认值：「顾屿与工作室」）。展示于手写寄语下方及赠礼到达横幅。
- [DEDICATION] — 镌刻于定制唱片赠礼内页与导出封面中的温暖个人题献语（默认值：「愿每当你需要温暖铜管、慢气泡香槟与明亮开端时，就转动这张唱片。」）。真挚常青的一句话祝福，严禁硬编码公历年份或具体日期。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/3d-new-year-vinyl-countdown-jukebox（默认：开启；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值撰写。若你的变量值不同，请按同等篇幅、语气与结构重写每一处标题、文案、标签与视觉内容；整体布局、色彩、排版与动效规范保持不变。
请将全部文案、资源路径与链接统一维护在一个内容文件（例如 `src/content.ts`）中并按区块键值组织，便于后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-new-year-vinyl-countdown-jukebox?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
