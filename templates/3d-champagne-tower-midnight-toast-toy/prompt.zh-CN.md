> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 香槟塔午夜举杯交互工坊

请严格按照下方规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持一致。

## 简介
打造一座令人惊艳、极具触感的 Three.js 3D 折射水晶碟形香槟塔午夜举杯欢庆工坊（「[BRAND]」），陈设于深邃镜面黑曜石宴会底座之上，为「[RECIPIENT_NAME]」献上一场由「[SENDER_NAME]」发起的鎏金举杯祝酒（「[TOAST_HEADLINE]」——「[TOAST_MESSAGE]」）。整体视觉融合深邃午夜黑曜、烟熏水晶玻璃、璀璨香槟金、微泡琥珀金、折射冰晶高光与节日丝绒深红金箔点缀（绝不使用廉价卡通画风），采用清晰的多模块 TypeScript 工程架构并将全部可编辑文案集中管理于 `src/content.ts`：(1) **四层折射水晶碟形香槟塔与烛光宴会厅舞台**——精准堆叠的 4 层 30 只精雕高脚水晶碟形香槟杯金字塔（`1 + 4 + 9 + 16 = 30`，通过高分段程序化 `LatheGeometry` 车削而成，呈现弧面浅碟杯身、纤细高脚与斜切圆座），结合晶莹物理水晶高光、菲涅尔杯口折光与明亮影棚 PMREM 反射贴图，令每层水晶杯在黑曜石夜幕下通透闪耀而不发黑发闷；香槟塔坐落于八角形黑曜石与拉丝香槟金分层宴会底座之上，台面流转动态金色液体焦散光纹，周围悬浮暖调柔焦吊灯光斑与轻盈香槟金尘；(2) **高触感香槟开塞物理、增压泡沫喷涌与金箔彩纸云**——一支深祖母绿黑曜石香槟瓶身披香槟金瓶颈箔、程序化 Canvas2D 浮雕羊皮纸徽标酒标（展示 `[BRAND]`，零公历年份）、编织黄铜铁丝笼与锥形软木塞，悬停待命于顶层香槟杯旁；访客可 **按住瓶塞向上拖拽**（可见软木塞在铁丝张力下微微抬起、喷出细密气压白雾并充能金色压力环）或直接点击 **`开启香槟塞`**，将软木塞伴随真实旋转初速度冲天弹出，同时迸发增压香槟泡沫雾团与 **160+ 片轻盈翻飞的 3D 金箔与丝绒深红彩纸丝带** 在宴会聚光灯下优雅飘落；(3) **四层鎏金香槟平滑倾泻与升腾微气泡**——开塞之后（或点击 **`倾倒香槟塔`**），香槟瓶优雅划弧倾斜至顶层杯口，倾注一道流畅发光的弧形金色酒液流（自定义 Shader 液体丝带附流动高光）；当第 1 层满溢杯沿时，**4 道优雅金流** 同步漫溢注入第 2 层，继而 **9 道金流** 涌入第 3 层、**16 道金流** 汇入第 4 层，逐层抬升全部 30 只水晶杯内的动态金色液面，同时 **600+ 颗实例化升腾金色微气泡** 从杯底持续上涌并在杯口轻盈起泡；支持实时切换 4 种年份特酿风味（`帝王干型香槟金`、`丝绒玫瑰粉金`、`白中白冰晶白`、`午夜琥珀典藏`），即时变换酒液色泽、气泡微光、灯光暖度与酒标镶边；(4) **互动 `举杯碰杯` 高潮、无年份动态午夜倒计时与 `午夜齐敬` 仪式编排**——点击 **`举杯碰杯`** 时，两只满盈气泡的前景主角水晶杯轻盈靠拢碰撞，绽放折射星芒、杯内酒液晃动涟漪、金色火花与清越双杯水晶碰击声，同时优雅展开精致的 **午夜祝酒贺卡**；顶栏内置实时等宽倒计时（`DD : HH : MM : SS`），通过 `new Date()` 动态计算距离下一次本地午夜跨年的剩余时长，绝不硬编码任何公历年份或具体日期；按下 **`午夜齐敬`** 将启动激动人心的 5 秒报时钟声倒数，随后自动完成开塞、四层满斟瀑布、金箔彩纸雨与举杯碰杯完整欢庆盛典；(5) **可折叠祝酒工坊抽屉、`#wish=` 分享链接、程序化 Web Audio 拟音与 60fps WebM + 2x PNG 典藏导出**——右侧可折叠磨砂水晶抽屉（首屏默认严格收起）允许编辑 `[RECIPIENT_NAME]`、`[SENDER_NAME]`、`[TOAST_HEADLINE]`、`[TOAST_MESSAGE]`、切换特酿风味、调节气泡/彩纸浓淡并生成紧凑的 base64url `#wish=` 分享链接（「复制 `#wish=` 祝酒链接」），好友打开即呈磨砂水晶午夜祝酒迎宾绶带；纯 Web Audio API 合成极具冲击力的增压开塞声、层叠倾倒酒液与细腻气泡嘶响、双泛音切面水晶清脆碰杯声与欢庆竖琴星铃（零外部音频文件，顶栏常驻静音开关）；离线导出支持 2x 高清（`1600x2000`）黑曜烫金典藏祝酒 `.png` 海报（零公历年份）与基于 `MediaRecorder` 的本地 60fps `.webm` 欢庆盛典短片录制。

- 目标受众：跨年派对主办方、奢华酒店与活动策划者、创意节日赠礼者，以及希望与亲友线上举杯共庆午夜时刻的用户。
- 核心目标：打造一座令人屏息、充满触感乐趣的 3D 水晶香槟塔欢庆玩具，让访客亲手开启香槟塞、见证四层鎏金香槟层叠倾泻、清脆碰杯、定制并通过 `#wish=` 链接分享午夜祝酒，同时离线导出 60fps WebM 视频或 2x PNG 典藏海报。
- 视觉基调：华丽午夜黑领结盛宴——璀璨切面水晶折射、温润香槟金起泡光泽、烛光黑曜石纵深、清脆声学愉悦与从容欢愉的盛典格调。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/caveat (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态产物至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`build: { sourcemap: false, target: 'es2020' }`，并通过 `manualChunks` 将 `three` 独立拆分为 vendor chunk。
  - 在 `src/main.tsx` 中自托管引入 `@fontsource/cormorant-garamond` (500, 600, 700)、`@fontsource/caveat` (500, 600, 700)、`@fontsource/plus-jakarta-sans` (400, 500, 600, 700) 与 `@fontsource/jetbrains-mono` (400, 500, 600)，所有字体随 `dist/` 本地打包，零外部 CDN 请求。
  - 将全部可编辑工坊文案、变量默认值、4 套特酿风味色盘、精选无年份祝酒辞预设、机位标签与拟音标签集中保存在单一清晰的 `src/content.ts` 文件中。
  - 按职责清晰拆分代码模块：`src/content.ts`、`src/scene/`（`engine.ts`、`ballroomStage.ts`、`champagneTower.ts`、`liquidCascade.ts`、`champagneBottle.ts`、`confettiFoam.ts`、`clinkCoupes.ts`、`proceduralTextures.ts`、`cameraRig.ts`）、`src/audio/soundEngine.ts`、`src/utils/`（`countdown.ts`、`wishHash.ts`、`posterExport.ts`、`videoExport.ts`）以及 `src/components/`（`TopBar.tsx`、`ToastDock.tsx`、`DedicationCard.tsx`、`ToastAtelierDrawer.tsx`、`SharedToastRibbon.tsx`、`ExportToast.tsx`）。
  - 使用 `{ antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }` 初始化 `WebGLRenderer`，严禁设置 `failIfMajorPerformanceCaveat: true`，将 `pixelRatio` 上限控制在 `Math.min(window.devicePixelRatio, 1.5)`，采用 `ACESFilmicToneMapping`（`toneMappingExposure: 1.18`），并通过程序化 Canvas / `RoomEnvironment` 生成明亮温暖的吊灯影棚 PMREM 环境反射贴图，确保水晶杯、黄铜铁丝笼与金色香槟即便在软件 WebGL 截图下也能通透明亮，不依赖厚重后处理管线。

## 变量
- `[BRAND]` — 顶栏、香槟瓶徽标与 2x 典藏海报中显示的奢华香槟酒庄或沙龙名称（默认：「曦曜金酿沙龙」）。简短原创的精品酒庄或晚宴沙龙名（2–4 词 / 4–8 字；零真实品牌）。
- `[RECIPIENT_NAME]` — 午夜祝酒贺卡上显示的默认受邀贵宾或亲友团称谓（默认：「清宁与挚友们」）。展示于「致午夜举杯」抬头与 `#wish=` 迎宾绶带的名称。
- `[SENDER_NAME]` — 印于祝酒贺卡与典藏海报上的默认东道主或赠礼人落款（默认：「顾言与工坊」）。展示于祝酒辞下方、`#wish=` 分享横幅与 2x PNG 典藏海报。
- `[TOAST_HEADLINE]` — 午夜祝酒贺卡与导出海报上的默认醒目衬线祝酒主标（默认：「敬即将启幕的鎏金时刻」）。无年份跨年欢庆祝酒主标（4–7 词 / 8–14 字）。
- `[TOAST_MESSAGE]` — 印于祝酒贺卡与 `#wish=` 分享页的默认真挚祝酒祝福语（默认：「举杯致敬闪耀同行的人、勇敢崭新的开篇，以及午夜之后仍久久回荡的欢笑。」）。温暖的一句话无年份祝酒辞，严禁硬编码任何公历年份或具体日期。
- `[CREDIT]` — 在页脚保留一枚克制的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-champagne-tower-midnight-toast-toy（默认开启；删除本行即可移除）。

下方「页面与区块」中的示例文案均基于默认值撰写。若你替换了变量值，请同步改写每一处标题、段落、标签与画面文案，保持相同篇幅、语气与结构；布局、色彩、字体与动效保持不变。
请将全部文案、素材路径与链接按区块键名集中保存在单一内容文件（例如 `src/content.ts`）中，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-champagne-tower-midnight-toast-toy?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
