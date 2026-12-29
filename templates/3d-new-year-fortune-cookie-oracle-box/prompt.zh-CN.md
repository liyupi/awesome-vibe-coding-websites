> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 新年幸运饼干与黄铜灵签礼盒

请严格按照下方规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持一致。

## 简介
打造一座博物馆级、极具触感的 Three.js 3D 新年幸运饼干与拉丝黄铜灵签筒礼盒工坊（「[BRAND]」），陈设于烛光映照的奢华漆面礼桌之上，用以揭晓定制的无年份新年签语，以及一封写给「[RECIPIENT_NAME]」、由「[SENDER_NAME]」封缄的互动火漆秘密礼券（「[GIFT_TITLE]」——「[GIFT_NOTE]」）。整体视觉融合暖曜黑漆面、温润桑皮纸、香槟金箔、焦糖烘烤琥珀与节日朱砂火漆质感（绝不使用廉价卡通画风），采用清晰的多模块 TypeScript 工程架构并将全部可编辑文案集中管理于 `src/content.ts`：(1) **烛光漆面礼桌与黄铜烛杯氛围**——一张置于建筑感桌面之上的八角形深胡桃木与暖曜黑漆面陈列托盘，内衬程序化 Canvas2D 织锦朱金丝绸桌旗，两侧点缀两盏低矮雕花拉丝黄铜烛杯，内置自定义 GLSL 摇曳泪滴烛焰并投射真实动态暖金点光源，伴随轻盈上升的金色烛尘微粒与柔和香槟金影棚轮廓光；(2) **双模式可切换高触感 3D 主角器物**——访客可在 **饼干模式**（默认首屏状态）与 **灵签筒模式** 之间无缝切换：在 **饼干模式** 中，一枚以程序化参数曲面精雕而成的 3D 鎏金折叠幸运饼干由左右两片可独立运动的酥脆威化半壳构成（自定义折叠贝壳几何体，结合程序化 Canvas2D 烘焙气孔凹凸/粗糙度贴图、焦糖折边、细碎香槟金箔闪烁与从折缝中微微探出的朱红描边丝绸签条）静置于丝绸托盘之上；横向向外拖拽饼干可直观累积掰开张力，呈现细腻弹性形变、裂缝微光与环形张力光晕直至干脆掰断（点击「掰开饼干」或双击饼干亦可即时触发清脆折断），两片饼干半壳随阻尼物理弹跳翻落托盘，同时迸溅 48+ 枚 3D 金色酥脆饼屑与金箔微片，一枚温润发光的折叠桑皮纸丝绸签条随之悬浮舒展；在 **灵签筒模式** 中，一只传世工艺浮雕拉丝黄铜圆柱灵签筒配备凹槽筒口、几何回纹浮雕带、滚花配重底座与 18 支上漆竹制鎏金灵签，支持纵向/斜向指针拖拽摇签（或点击「摇动签筒」按钮），通过弹簧物理带动签筒倾斜震荡、18 支灵签清脆碰撞起伏，直至选中的朱砂金顶灵签跃出筒口、优雅落于丝绸桌旗之上并展开丝绸签文；(3) **定制丝绸签文与可揭封朱砂火漆秘密礼券**——掰开饼干或摇出灵签后，一张质感细腻的暖桑皮纸（`#F5EAD6`）签文卡片以侧边构图优雅舒展（绝不遮挡全部 3D 托盘余韵），呈现 12 支原创无年份新年签语之一（吉兆签号、签题、两句凝练诗意指引、3 色幸运色卡含 HEX 色值，以及一条新年仪式小提案），下方附带一枚以浮雕朱砂火漆印章封口的 **秘密礼券** 区块（「揭开火漆印」），点击后清脆破封并展现 `[GIFT_TITLE]`、`[GIFT_NOTE]`、收礼人 `[RECIPIENT_NAME]` 与赠礼人 `[SENDER_NAME]`，同时提供「换一枚新饼干」/「再摇一签」一键重置托盘；(4) **可折叠礼盒定制抽屉与 `#gift=` 专属分享链接**——页面首屏默认收起，确保 3D 烛光舞台完整通透；支持赠礼人自定义 `[RECIPIENT_NAME]`、`[SENDER_NAME]`、`[GIFT_TITLE]`、`[GIFT_NOTE]`、指定 12 支精选签语之一或撰写专属新年签文、切换 4 种 3D 器物工艺饰面（`香槟金箔`、`朱红漆釉`、`焙香芝麻威化`、`午夜浓缩鎏金`）、4 枚朱砂火漆纹章（`星芒`、`华灯`、`罗盘`、`四叶`）与默认开箱模式（`幸运饼干` 或 `黄铜签筒`），并一键生成紧凑的 base64url `#gift=` 链接（「复制 #gift= 礼盒链接」），收礼人打开时将浮现典雅暖纸迎宾绶带，邀请其亲手掰饼干或摇签筒解锁专属祝福与秘密礼券；(5) **程序化 Web Audio 拟音、2x PNG 典藏海报与 60fps WebM 视频导出**——零外部音频文件（纯 Web Audio API 合成酥脆饼干折断声与饼屑洒落声、拉丝黄铜签筒共鸣与竹签碰撞声、丝绸纸张舒展细响、火漆破封轻响及暖调青铜泛音钟声，顶栏常驻一键静音切换），支持离线导出 2x 高清（`1600x2000`）暖纸与曜黑双框典藏签文 `.png` 海报（合成实时 3D 画面、香槟金双细线边框、新年签语、幸运色卡、火漆印章与可选秘密礼券，零公历年份/日期），以及基于 `MediaRecorder` 的本地 60fps `.webm` 仪式回放视频录制。

- 目标受众：注重仪式感的新年赠礼者、高端精品与酒店品牌、创意设计工作室，以及希望分享独特触感数字幸运礼盒的用户。
- 核心目标：提供一段富有触感与惊喜的 3D 桌面开箱仪式，让访客亲手掰开鎏金幸运饼干或摇动浮雕黄铜签筒以揭晓无年份新年指引与火漆秘密礼券，通过 `#gift=` 链接个性化分享，并离线导出博物馆级 2x PNG 典藏海报或 60fps WebM 视频。
- 视觉基调：暖调烛光传世奢华——焙烤金箔触感、拉丝黄铜包浆、手作桑皮纸温润、节日朱砂火漆与从容雅致的欢庆仪式感。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/caveat (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态产物至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`build: { sourcemap: false, target: 'es2020' }`，并通过 `manualChunks` 将 `three` 拆分为独立 vendor chunk。
  - 在 `src/main.tsx` 中自托管引入 `@fontsource/cormorant-garamond` (500, 600, 700)、`@fontsource/caveat` (500, 600, 700)、`@fontsource/plus-jakarta-sans` (400, 500, 600, 700) 与 `@fontsource/jetbrains-mono` (400, 500, 600)，所有字体随 `dist/` 本地打包，零外部 CDN 请求。
  - 将全部可编辑工坊文案、变量默认值、12 支原创无年份新年签语（含签号、签题、诗意指引、3 色幸运色卡与仪式提案）、器物饰面配置、火漆纹章 SVG 与机位标签集中存放于单一清晰的 `src/content.ts` 文件中。
  - 按职责拆分模块化代码结构：`src/content.ts`、`src/scene/`（`engine.ts`、`tabletopStage.ts`、`votiveCandles.ts`、`fortuneCookie.ts`、`crumbPhysics.ts`、`brassOracle.ts`、`silkSlip3D.ts`、`proceduralTextures.ts`、`cameraRig.ts`）、`src/audio/soundEngine.ts`、`src/utils/`（`giftHash.ts`、`posterExport.ts`、`videoExport.ts`）以及 `src/components/`（`TopBar.tsx`、`RitualDock.tsx`、`FortuneRevealCard.tsx`、`GiftCustomizerDrawer.tsx`、`SharedGiftRibbon.tsx`、`ExportToast.tsx`）。
  - 使用 `{ antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }` 初始化 `WebGLRenderer`，严禁设置 `failIfMajorPerformanceCaveat: true`，将 `pixelRatio` 上限锁定为 `Math.min(window.devicePixelRatio, 1.5)`，采用适配暖调烛光的 `ACESFilmicToneMapping`（`toneMappingExposure: 1.15`），并通过 `RoomEnvironment` 或程序化 Canvas 等距柱状反射贴图构建轻量 PMREM 影棚环境光，令拉丝黄铜与香槟金箔在不依赖厚重后处理管线的情况下依然呈现真实金属光泽。

## 变量
- `[BRAND]` — 顶栏与 2x 典藏海报中展示的奢华礼造工坊或纸品屋名称（默认：「金炉礼造工坊」）。简短原创的精品手作或纸品品牌名（2–4 词 / 4–8 字）。
- `[RECIPIENT_NAME]` — 签文与秘密礼券上显示的默认收礼人称呼（默认：「林清和」）。展示于赠礼抬头与 `#gift=` 迎宾绶带的名字或亲友团称谓。
- `[SENDER_NAME]` — 印于朱砂火漆旁的默认赠礼人落款（默认：「顾言与工作室」）。展示于秘密礼券、`#gift=` 横幅与 2x PNG 典藏海报的署名。
- `[GIFT_TITLE]` — 揭开朱砂火漆后展现的默认秘密礼券标题（默认：「手冲咖啡慢享晨光券」）。收礼人可实际兑换的暖心体验或礼遇名称（3–6 词）。
- `[GIFT_NOTE]` — 秘密礼券内部的默认专属兑换附言（默认：「任选一个不赶时间的周日清晨兑换——现烘单品手冲、温热手作点心，与没有闹钟的悠然时光。」）。温暖的一句话兑换说明，严禁出现任何硬编码公历年份或具体日期。
- `[CREDIT]` — 在页脚保留一枚克制的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-new-year-fortune-cookie-oracle-box（默认开启；删除本行即可移除）。

下方「页面与区块」中的示例文案均基于默认值撰写。若你替换了变量值，请同步改写每一处标题、段落、标签与画面文案，保持相同篇幅、语气与结构；布局、色彩、字体与动效保持不变。
请将全部文案、素材路径与链接按区块键名集中保存在单一内容文件（例如 `src/content.ts`）中，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-new-year-fortune-cookie-oracle-box?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
