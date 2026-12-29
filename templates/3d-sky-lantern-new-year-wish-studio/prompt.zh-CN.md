> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 孔明灯新年祈愿放飞工坊

请严格按照下方规范从零构建此网站。用你的自定义内容替换所有 [VARIABLES]，其余视觉、架构与动效规范保持完全一致。

## 简介
打造一座充满诗意、博物馆级质感的 Three.js 3D 发光孔明灯新年祈愿放飞工坊（「[BRAND]」），取景于静谧月色下的「[VALLEY_NAME]」山水河谷。访客可亲手定制一盏寄给「[RECIPIENT_NAME]」、落款「[SENDER_NAME]」、透亮书写着新年心愿「[WISH_TEXT]」的半透明桑皮纸天灯，点亮放飞至数百盏漂浮星灯构成的璀璨河谷天幕中。整体色调融汇暖黑曜石夜靛、手作桑皮纸象牙白、摇曳琥珀烛火、香槟鎏金细边与节庆朱砂印泥（严禁廉价卡通特效），以 18 个以上高内聚 TypeScript 模块组织代码，全部文案集中管理于 `src/content.ts`：

1. **月色水墨山水河谷与临水木栈桥** — 多重程序化 3D 远山层峦隐入银靛薄雾，一轮清月高悬于多尺度微闪星穹之上，宽阔镜面河谷采用自定义 GLSL 动态波纹反射着色器，柔和映出金色天灯倒影与月波微光；前景为石木临水栈桥，配以新中式亭檐剪影、微亮石灯笼与沿芦苇轻舞的金色萤火；
2. **高质感主景 3D 透光桑皮纸天灯与实时毛笔手绘** — 精雕四面收口有机形态孔明灯体，配深色藤竹底圈、细金属十字骨架、发光燃料余烬块及自定义 GLSL 摇曳水滴烛焰，经由次表面透光纤维着色器从内部温柔照亮灯壁；实时离屏 Canvas2D 纹理将访客输入的祈愿文字、收寄署名、朱砂吉印（`福` / `安` / `喜` / `和` 对应 `Fortune`、`Peace`、`Joy`、`Harmony`）以及在桑皮纸手绘板上亲笔勾勒的墨韵/金墨笔迹直接透映到发光灯面上，支持 4 款灯纸质感（`暖桑素纸`、`朱砂绢红`、`月华青瓷`、`鎏金箔纸`）；
3. **点燃放飞浮力物理、300+ 漂浮灯河与交互式微风** — 首屏加载时主景天灯轻悬于栈桥上方并温暖发亮，背后已有 300 余盏实例化天灯沿月色河谷冉冉升腾；点击 `点燃并放飞` 触发琥珀焰光涌动与真实热浮力抬升，天灯顺着卷曲噪声微风优雅汇入星灯长河，且访客放飞的每一盏心愿灯都会持续留存于夜空中；支持交互式微风方向/风力调节、继续制作新天灯与 4 组诗意镜头（`栈桥主景`、`跟随天灯`、`山谷全景`、`水镜低空`）；
4. **永恒动态零点倒计时与一键「预演零点」千灯齐飞** — 仅基于浏览器 `new Date()` 动态推算至下一次本地新年零点的 `DD : HH : MM : SS` 倒计时，绝不显示任何公历年份或具体日期；点击 `预演零点` 开启宁静庄重的 10 秒钟声倒数，随后同步点亮并放飞 60 余盏金红天灯汇成壮观光河沿月色溪谷齐飞；
5. **程序化 Web Audio 风铃烛火声景、`#wish=` 哈希链接分享与本地 60fps WebM + 2x PNG 纪念海报导出** — 零外部音频文件，纯 Web Audio API 实时合成五声竹玻风铃、细腻温暖烛火噼啪声、轻柔山谷夜风、点燃升腾气流声与零点古刹禅钟（顶栏带一键静音开关）；通过紧凑 `#wish=` URL 哈希完整还原寄件人的发光天灯（含文字、灯纸材质、印章与简化手绘笔迹）并浮现暖纸题献飘带；支持本地离线导出 2x 高清美术馆装裱 PNG 纪念海报与 60fps `MediaRecorder` `.webm` 视频。

- 目标受众：新年祝福寄送者、诗意数字创作者、精品酒店与文化品牌、创意工作室以及希望分享温情互动祈愿的个人用户。
- 核心目标：提供一段沉静、充满仪式感的 3D 新年祈愿体验，让访客在发光桑皮纸上书写或手绘心愿、亲手点燃放飞至星灯河谷、通过 `#wish=` 链接赠予亲友，并离线珍藏高清纪念海报或 60fps 影片。
- 视觉语气：东方诗意暗夜静谧：手作桑皮纸的温润触感、微摇烛火的琥珀柔光、水墨远山的空灵留白与从容优雅的仪式工艺。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/caveat (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`build: { sourcemap: false, target: 'es2020' }`，并通过 `manualChunks` 将 `three` 拆分为独立 vendor chunk。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/caveat`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600），确保所有字体本地打包进 `dist/`，零外部字体请求。
  - 按清晰职责拆分源码模块：`src/content.ts`（全部可编辑文案、默认值、印章图腾、纸质主题、机位名称与示例祈愿）、`src/scene/`（`engine.ts`、`valleyTerrain.ts`、`riverWater.ts`、`moonSky.ts`、`pierPavilion.ts`、`heroLantern.ts`、`paperShader.ts`、`lanternCanvas.ts`、`lanternFlock.ts`、`breezePhysics.ts`、`cameraRig.ts`）、`src/audio/soundEngine.ts`、`src/utils/`（`countdown.ts`、`wishHash.ts`、`exporter.ts`）以及 `src/components/`（`TopBar.tsx`、`RitualDock.tsx`、`WishStudioDrawer.tsx`、`WishPaperPad.tsx`、`DedicationRibbon.tsx`、`ExportToast.tsx`）。
  - 初始化 `WebGLRenderer` 时采用 `{ antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }`，严禁设置 `failIfMajorPerformanceCaveat: true`；将 `pixelRatio` 上限钳制在 `Math.min(window.devicePixelRatio, 1.5)`。
  - 采用 `ACESFilmicToneMapping` 配合校准暖调曝光（约 `1.1`），以轻量自定义次表面透纸 GLSL 着色器与程序化 Canvas2D 径向光晕精灵替代沉重后期管线，确保桌面端与无头截图均稳帧 60fps。

## 变量
- [BRAND] — 顶栏与纪念海报展示的工坊或放灯雅集名称（默认：「星灯山谷工坊」）。简短诗意原创名称（2–6 字）。
- [VALLEY_NAME] — 月色山水河谷副标题（默认：「月雾清溪谷」）。原创诗意河谷地名，展示于页眉与海报元信息。
- [RECIPIENT_NAME] — 发光灯面上默认书写的收信人称呼（默认：「青岚」）。出现在天灯“致”字栏与题献飘带中的姓名或称谓。
- [SENDER_NAME] — 天灯落款与纪念海报寄件人署名（默认：「明轩与山谷工坊」）。显示于天灯印章旁、`#wish=` 飘带与 2x PNG 纪念海报。
- [WISH_TEXT] — 透映在桑皮纸灯面上的默认新年祈愿（默认：「愿每一份安静的心愿，都乘着暖光缓缓升入星河。」）。隽永手写体祝福，不含公历年份。
- [CREDIT] — 在页脚保留一枚低调的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-sky-lantern-new-year-wish-studio（默认：开启；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同的篇幅、语气与结构重写对应标题、文案与标签；布局、配色、字体与动效保持原规范不变。
请将全部文案、图片路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续直接替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-sky-lantern-new-year-wish-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
