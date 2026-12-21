> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D Nutcracker Ballet Theater Box

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一座精致的、博物馆级的 **Three.js 3D 胡桃夹子芭蕾歌剧剧院包厢**（'[THEATER_NAME]'），由 [SENDER_NAME] 为致敬 [GUEST_NAME] 而呈现，并附剧目说明 '[PLAYBILL_NOTE]'。设计风格仿照 19 世纪镀金欧洲微型剧院（`#120508` 剧院熄灯勃艮第黑、`#260A11` 天鹅绒包厢板、`#8E1325` 皇家绯红天鹅绒幕布、`#E5BA5C` 古董金箔台口、`#FFF5E0` 暖钨丝脚灯、`#9FD8FF` 雪花聚光霜蓝、`#F4B8D4` 糖梅粉彩），工程化为 22+ 个模块化 TypeScript 文件：(1) **镀金台口拱门、乐池与飘逸天鹅绒幕布** —— 华丽 3D 拱形剧院包厢，配凹槽镀金壁柱、金色皇冠徽章、沿舞台前缘点亮的脚灯泡、隐约的楼座包厢剪影，以及**平滑动画的褶皱绯红天鹅绒幕布**，带金色流苏系带，在幕次切换或用户切换时优雅地开合；(2) **3 幕编排 3D 旋转舞台芭蕾** —— `Act I · Toy Soldiers March`（高大的彩绘胡桃夹子王子，带可动手臂与羽饰军帽，6 名同步行进的木制玩具士兵围绕发光的微型圣诞树与礼物堆）、`Act II · Snowflake Waltz`（优雅的可动 3D 首席芭蕾舞者执行旋转与阿拉贝斯克弧线，周围环绕磨砂银桦侧幕、漂浮水晶雪花棱镜与飘落的舞台雪）、`Act III · Sugar Plum Palace`（巴洛克粉彩与金色拱门、旋转水晶烛台、旋转双人舞与虹彩仙子星尘）；(3) **4 台戏剧摄像机与现场灯光控制台** —— 在 `Royal Box Hero`、`Front Row Stalls`、`Stage Wings Side` 和 `Balcony Overhead` 之间无缝切换；操作 `Curtains Open/Close`、`Follow-Spot Gel`（`Warm Limelight`、`Moonlit Frost`、`Rose Fairy`）、`Stage Tempo`（`0.5x–1.6x`）、`Snow FX` 和 `Trigger Curtain Call Bow`；(4) **程序化 Web Audio 歌剧乐池** —— 丰富的多声部 Web Audio 合成器，带闪烁的 FM 钢片琴、拨奏弦乐、温暖圆号铺底、钟琴和清脆的玩具小军鼓，演奏与当前幕次同步的独特原创节日华尔兹/进行曲/仙子组曲！；以及 (5) **镀金收藏剧目说明献词（`#gift=`）、2x 剧目说明 PNG 与 20 秒舞台演出 `.webm` 影片导出** —— 查看并自定义浮雕镀金歌剧剧目说明（`[THEATER_NAME]`、`Dedicated to [GUEST_NAME]`、`[PLAYBILL_NOTE]`、`[SENDER_NAME]`），复制 `#gift=` URL（收礼者抵达时幕布闭合，准备点击 `Raise Curtain`！），并录制 20 秒多幕舞台 `.webm` 视频！

- 受众：家庭、芭蕾与古典音乐爱好者、送礼者，以及触感节日剧院艺术的鉴赏家。
- 目标：唤起绯红歌剧幕布徐徐拉开时那令人难忘的静默——温暖的脚灯、旋转的舞者、闪烁的钢片琴音符，以及一份前排纪念礼物。
- 基调：华丽的戏剧怀旧：深绯红天鹅绒、磨光金箔、发光的舞台尘埃，以及精致的水晶钢片琴旋律。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/playfair-display（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/playfair-display（600、700、700-italic）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/stage/ 下架构 22+ 个模块化 TypeScript 文件（prosceniumBuilder.ts 镀金拱门、凹槽立柱、皇冠徽章、脚灯与乐池栏杆，velvetCurtains.ts 带平滑开合波浪物理与金色流苏的褶皱幕布几何体，actToySoldiers.ts 彩绘胡桃夹子王子 + 6 个关节可动行进士兵 + 点亮的舞台树，actSnowflakeWaltz.ts 关节可动旋转芭蕾舞者 + 磨砂白桦侧幕 + 旋转水晶雪花星，actSugarPlum.ts 水晶烛台 + 柔和镀金宫殿拱门 + 仙子双人舞，stageParticles.ts 飘落的剧院雪花与金色星尘，theaterEngine.ts Three.js 控制器，pixelRatio <= 1.5、OrbitControls、体积跟随聚光锥、4 个摄像机与谢幕编排），src/audio/（balletOrchestraAudio.ts 程序化 Web Audio 钢片琴、拨弦弦乐、钟琴、玩具小鼓与幕布嗖声拟音 + MediaStreamDestination），src/store/（theaterStore.ts 带 #gift= 编码/解码），src/exporters/（exportBallet.ts 20s 舞台演出 WebM + 2x 镀金海报 PNG），以及 src/components/（OperaHeader.tsx、TheaterCanvas.tsx、LightingBoardDock.tsx、PlaybillModal.tsx、ExportModal.tsx）。
  - 立即以 'Royal Box Hero' 打开，幕布优雅分开于 'Act II · Waltz of the Snowflakes'（旋转的芭蕾舞者、闪烁的雪花水晶、镀金拱门与发光的脚灯），让第一印象的视觉辉煌令人叹为观止。
  - 当 WebGL2 不可用时，包含一个丰富的 Canvas2D 插画歌剧舞台回退方案，零控制台错误、零日历年份、零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下彻底验证全部 3 幕、幕布开合过渡、灯光色片、4 个摄像机、海报献词与 #gift= 分享状态，以及导出模态框。

## 变量
- [THEATER_NAME] — 歌剧院标题（默认：“Royal Winter Opera”）。虚构的历史假日剧院
- [GUEST_NAME] — 尊贵的包厢贵宾（默认：“Clara”）。印在镀金节目单上的收件人
- [SENDER_NAME] — 主办人签名（默认：“Uncle Arthur”）。赠送演出的发送者
- [PLAYBILL_NOTE] — 节目单献词（默认：“May every winter evening sparkle with music and wonder.”）。显示在 Collector Playbill 内的献词
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-nutcracker-ballet-theater-box（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-nutcracker-ballet-theater-box?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
