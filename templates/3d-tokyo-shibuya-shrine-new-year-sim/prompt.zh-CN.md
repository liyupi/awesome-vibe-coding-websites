> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 东京涩谷神社跨年沉浸模拟

严格按照下方规范构建本网站。将所有 [VARIABLES] 替换为你自己的内容，其余设计、交互与技术细节保持不变。

## 简介
打造一款电影级、全视口 Three.js 3D 双世界东京跨年沉浸式体验，将两座无缝衔接的夜间世界融为一体：（1）琥珀灯笼映照的朱红鸟居山丘神社庭院，内置一座由物理摆锤木杵撞击的古铜寺庙大钟（敲响计数直达 108 声除夕钟声）与可摇动抽签的木质御神签筒（抽取手绘感日式和纸祝福签）；（2）一键穿越鸟居光影传送门，直达雨后反光的东京涩谷霓虹跨年十字路口广场，环绕着曲面摩天大楼 LED 巨幕（实时展示可自定义的个人或企业新年祝福）、穿梭的行人光轨与午夜高空烟花。内置 4 种导演镜头模式、基于本地时钟动态计算的跨年倒计时（附一键「排练午夜」10 秒终场演练）、纯代码程序化 Web Audio 音效合成、可分享的 `#wish=` 哈希祝福链接、离线 60fps WebM 视频录制、高清 2x PNG 纪念海报导出，以及 390px 移动端底部抽屉控制台。

- 目标受众：创意设计工作室、酒店文旅品牌、活动导演，以及希望发送个性化 3D 东京跨年互动祝福链接或展示实时跨年倒计时大屏的个人与团队。
- 核心目标：首帧零遮罩直接点亮飘雪的朱红鸟居与琥珀灯笼神社庭院，古铜大钟悬于亭中随时可敲；访客可敲击木杵推进 108 声钟声仪式、摇动木签筒抽取插画和纸签文、一键穿越传送门进入霓虹十字路口广场自定义摩天大楼 LED 祝福巨幕、复制 `#wish=` 分享链接、开关程序化 Web Audio 音效，并在完全离线的浏览器中导出 60fps WebM 视频或 2x PNG 纪念海报。
- 氛围基调：电影感东京夜景，温润琥珀灯火的静谧神圣感与璀璨跨年十字路口的都市张力交织——克制、富有触感与仪式感，拒绝廉价卡通或杂乱堆砌。

## 技术栈
- 框架：React 18 + Vite 5 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无任何外部 API 请求。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`build.sourcemap: false`，并通过 `manualChunks` 将 `three` 拆分为独立 vendor chunk，确保静态生产产物精简且稳定。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体字重：`Cormorant Garamond`（500、600、700）、`Plus Jakarta Sans`（400、500、600、700）与 `JetBrains Mono`（400、500、600）；严禁引用任何外部字体 CDN。
  - 将 Three.js 双世界模拟按清晰模块化结构拆分在 `src/scene/` 下（`TokyoEngine.ts`、`ShrineWorld.ts`、`TempleBellPhysics.ts`、`ShibuyaCrossingWorld.ts`、`PortalTransition.ts`、`FireworksAndSnow.ts`、`CameraDirector.ts`），程序化音效引擎放在 `src/audio/TokyoAudio.ts`，御神签摇签筒与和纸签文弹窗放在 `src/components/OmikujiModal.tsx`，URL 哈希状态编解码放在 `src/utils/wishUrl.ts`，离线 WebM 与 2x PNG 海报导出放在 `src/utils/exporter.ts`，全部可编辑文案、虚构霓虹招牌、8 套签文、镜头配置与祝福预设集中维护于单一文件 `src/content.ts`。
  - 初始化 `WebGLRenderer` 时开启 `antialias: true`、`powerPreference: 'high-performance'`、`preserveDrawingBuffer: true`（保证 2x PNG 海报截帧与 60fps `MediaRecorder` WebM 录屏不黑屏），使用 `ACESFilmicToneMapping`（`toneMappingExposure: 1.18`），像素比上限设为 `Math.min(window.devicePixelRatio, 2)`。
  - 使用 Three.js `EffectComposer` 串联 `RenderPass` 与精细调校的 `UnrealBloomPass`（`strength ~0.78`、`radius ~0.58`、`threshold ~0.36`），让摇曳的琥珀纸灯笼、古铜钟声波纹光环、曲面摩天大楼 LED 巨幕与香槟金垂柳烟花呈现胶片级辉光，同时保证界面与巨幕文字清晰锐利不过曝。
  - 实时跨年午夜倒计时必须严格通过 JavaScript `new Date()` 动态计算，目标时间固定指向 `new Date(now.getFullYear() + 1, 0, 1, 0, 0, 0)`；严禁在代码、LED 巨幕、签文、界面文案或导出海报中硬编码任何公历四位年份或具体月日日期。

## 变量
- [BRAND] — 神社雅号或主办工作室名称（默认值：「明灯夜筑」）。展示于顶部 HUD 徽标、摩天大楼底栏角标及导出 2x PNG 纪念海报落款。
- [EDITION_LABEL] — 不含年份的常青节庆版本标签（默认值：「新年典藏版」）。不含任何公历年份的常青节庆标识。
- [WISH_HEADLINE] — 摩天大楼巨幕与神社祈愿木牌的默认祝福主标题（默认值：「新年安康 · 万象更新」）。醒目呈现于涩谷曲面摩天大楼 LED 巨幕、神社暖光祈愿绘马牌与导出 2x PNG 海报上。
- [WISH_MESSAGE] — 默认个人或企业新年祝福语（默认值：「愿温润灯火与璀璨新程，照亮前行的每一步。」）。可在祝福工坊中实时编辑，并编码进可分享的 `#wish=` 链接。
- [WISH_SENDER] — 默认落款或献礼署名人（默认值：「东京明灯雅舍敬贺」）。展示于摩天大楼 LED 底部滚动条、神社祈愿木牌与 2x PNG 海报落款处。
- [CREDIT] — 在页脚保留一枚低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/3d-tokyo-shibuya-shrine-new-year-sim（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值撰写。若替换了变量值，请同步改写每一处标题、段落、标签与视觉文案，保持相近篇幅、克制语气与信息结构；版式、配色、字体与动效规范保持不变。
请将全部文案、素材路径与链接集中在单一内容文件（如 `src/content.ts`）中并按区块分键管理，方便日后无需触碰组件代码即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-tokyo-shibuya-shrine-new-year-sim?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
