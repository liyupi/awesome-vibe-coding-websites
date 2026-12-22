> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 跨年夜全球倒计时影院

请严格按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的内容；其余所有细节保持不变。

## 简介
打造一座气势恢宏、恒久不过时的 **Three.js 3D 跨年夜午夜海港天际线与水晶落球倒计时影院**（「[HARBOR_NAME]」），由 [SENDER_NAME] 献给 [RECIPIENT_NAME]，寄托常青祝福「[NEW_YEAR_WISH]」。色彩体系勾勒璀璨的午夜海港庆典（`#040814` 海湾子夜靛蓝、`#0F182B` 利落观景台 HUD、`#F5CE6C` 香槟金悬索桥缆索与水晶球光辉、`#38BDF8` 海港探照灯天青、`#F43F5E` 子夜倒计时绯红脉动、`#F8FAFC` 粼粼倒影亮白），架构 24 个以上模块化 TypeScript 文件：(1) **流光午夜海港天际线与涟漪湾水**——自定义动态海面着色器映出宏伟**金色悬索大桥**的纵向光柱倒影、灯光错落的阶梯式装饰艺术滨水摩天楼群、缓缓划过海湾的灯火游艇、扫掠夜空的建筑探照光束，以及居于视觉焦点的**水晶落球高塔**（塔顶旋转着一颗多面体发光水晶球）；(2) **交互式 10 秒震撼落球倒计时与 16 座全球城市**——在 16 座标志性城市间自由切换（`悉尼`、`东京`、`首尔`、`新加坡`、`迪拜`、`巴黎`、`伦敦`、`纽约`、`里约`等），即时呈现各地专属午夜祝酒辞（`新年快乐！`、`Bonne Annee!`、`Akemashite Omedetou!` 等）与海港灯色主题；按下**`启动 10 秒倒计时！`**，璀璨水晶球伴随醒目清晰的 `00:00:10 → 00:00:00` 读数沿塔桅平滑降落，归零瞬间迸发漫天扫掠金光束、闪烁香槟星尘，以及从海港缓缓升空的专属**新年许愿天灯**！(3) **4 个电影级机位与自动 20 秒压轴大片**——`海港天际线主视角`、`水晶落球特写`、`滨水游艇视角`与`大桥航拍巡航`；(4) **程序化交响倒计时与午夜钟声 Web Audio**——深沉律动的倒计时心跳脉冲、庄严宏亮的教堂 12 响午夜钟声、辉煌温暖的铜管弦乐凯旋齐鸣以及轻柔海湾浪声；以及 (5) **恒久常青 `#gift=` 分享链接（零公历年份！）、2 倍率午夜纪念贺卡 PNG 与 20 秒 60fps 倒计时 `.webm` 影片导出**！

- 目标受众：全球跨年欢庆者、活动主办方、品牌方与内容创作者，面向所有时区的跨年庆祝场景。
- 目标：带来令人起鸡皮疙瘩的大银幕零点仪式感——晶莹水晶球在倒映金光的跨海大桥之上徐徐降落，且随时可自定义祝福并导出 20 秒倒计时影片分享。
- 语气与氛围：宏大欢腾的乐观气息：波光粼粼的午夜海湾、香槟金探照光束、璀璨水晶光泽与诚挚的新篇祈愿。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cinzel (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/cinzel (600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 在以下目录架构 24 个以上模块化 TypeScript 文件：src/harbor/（globalCities.ts 收录 16 座城市的常青本地新年祝语与海港主题色盘；harborSkyline.ts 灯火悬索桥、滨水摩天楼群、夜空发光探照灯与行进海港游船；waterReflections.ts 带闪烁光带倒影的涟漪午夜海湾着色器；ballDropTower.ts 建筑尖塔与多面体旋转发光水晶球，支持降落动画、零点光束爆发与升空许愿天灯；harborEngine.ts Three.js 控制器，限制 pixelRatio <= 1.5，集成 OrbitControls、4 个电影机位与 20 秒倒计时导演镜头）、src/audio/（midnightAudio.ts Web Audio 倒计时脉动、教堂午夜钟声、庆典管弦乐渐强与轻柔海港水声 + MediaStreamDestination）、src/store/（countdownStore.ts 含 #gift= 编解码）、src/exporters/（exportCountdown.ts 导出 20 秒 60fps 倒计时 WebM 与 2 倍率新年纪念 PNG）以及 src/components/（HarborHeader.tsx、HarborViewport.tsx、CountdownConsole.tsx、WishLanternModal.tsx、ExportModal.tsx）。
  - 首屏直接以「海港天际线主视角」定格灯火辉煌的悬索大桥、璀璨湾面倒影与高悬尖塔之巅的水晶球，并醒目呈现金色「启动 10 秒倒计时！」按钮。
  - 关键要求：界面、高塔文字与导出文件中绝对禁止出现任何四位公历年份（切勿出现 2025、2026 或 2027）；统一采用恒久不过时的「新年快乐 · 璀璨新篇」。
  - 当 WebGL2 不可用时提供丰富的 Canvas2D 降级渲染，确保零控制台报错、零 <a href='./'> 链接。

## 变量
- [HARBOR_NAME] — 海港盛典名称（默认值："海港子夜盛典"）。虚构滨水跨年庆典场地
- [RECIPIENT_NAME] — 祝福接收人姓名（默认值："林晚星"）。印于主许愿天灯与纪念贺卡上
- [SENDER_NAME] — 祝福署名（默认值："陈屿与苏晴"）。落款于新年纪念贺卡
- [NEW_YEAR_WISH] — 恒久新年祝福（默认值："愿无畏逐梦，晴空万里，岁岁皆欢愉。"）。不含任何公历年份的常青祝语
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/new-year-eve-global-countdown-cinema（默认值：yes；删除此行即可移除）

以下「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写每一处标题、段落、标签与画面文案。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/new-year-eve-global-countdown-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
