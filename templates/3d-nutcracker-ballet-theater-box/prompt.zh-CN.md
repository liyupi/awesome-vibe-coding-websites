> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 胡桃夹子芭蕾剧院包厢

请严格按照以下说明构建本网站。请将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
构建一座精致的博物馆级 **Three.js 3D 胡桃夹子芭蕾歌剧院包厢**（「[THEATER_NAME]」），由 [SENDER_NAME] 专程献映予 [GUEST_NAME]，节目单题词为「[PLAYBILL_NOTE]」。整体致敬 19 世纪欧洲鎏金微缩剧院美学（`#120508` 剧院暗场勃艮第黑、`#260A11` 天鹅绒包厢护墙板、`#8E1325` 皇家绯红丝绒大幕、`#E5BA5C` 复古金箔镜框舞台拱门、`#FFF5E0` 暖钨丝脚灯、`#9FD8FF` 雪花追光冰蓝、`#F4B8D4` 糖梅仙子粉彩），由 22 个以上模块化 TypeScript 文件工程化构建：（1）**鎏金镜框拱门、乐池与开合丝绒大幕**——华丽的 3D 拱形剧院包厢，配凹槽鎏金壁柱、金色皇冠纹章、沿台唇排列的点亮脚灯泡、隐约可见的楼座包厢剪影，以及带金色流苏束带的**流畅动态褶皱绯红天鹅绒大幕**，在切换幕次或点击开关时优雅开合；（2）**三幕编舞 3D 旋转舞台芭蕾剧目**——`第一幕 · 玩具士兵进行曲`（彩绘高大胡桃夹子王子配可动双臂与羽饰军帽、6 名步调一致行进的木质玩具士兵，环绕发光微缩圣诞树与礼盒堆）、`第二幕 · 雪花圆舞曲`（优雅的可动 3D 首席芭蕾舞者表演旋转与阿拉贝斯克舞姿，四周环绕霜雪银桦侧幕、悬浮水晶雪花棱镜与飘落舞台雪花）、`第三幕 · 糖梅仙子殿堂`（巴洛克粉金拱廊、旋转水晶烛台、双人旋转舞姿与虹彩仙子星尘）；（3）**4 组剧场机位与实时灯光控制台**——在 `皇家包厢主视角`、`前排池座`、`舞台侧翼` 与 `楼座俯瞰` 之间无缝切换；支持操控 `幕布开/合`、`追光色片`（`暖色舞台光`、`月光冰霜`、`玫瑰仙境`）、`舞台节拍`（`0.5x–1.6x`）、`飘雪特效` 与 `触发谢幕致敬`；（4）**程序化 Web Audio 歌剧乐池管弦乐**——层次丰满的多声部 Web Audio 合成器，集清脆闪烁的 FM 钢片琴、拨奏弦乐、温暖圆号铺底、钟琴与利落玩具小军鼓于一身，随当前幕次同步奏响原创节日圆舞曲/进行曲/仙境组曲！以及（5）**鎏金典藏节目单献辞（`#gift=`）、2 倍高清节目单 PNG 与 20 秒舞台演出 `.webm` 影片导出**——查看并定制浮雕烫金歌剧节目单（`[THEATER_NAME]`、`谨献予 [GUEST_NAME]`、`[PLAYBILL_NOTE]`、`[SENDER_NAME]`），复制 `#gift=` 链接（收礼人打开时幕布合拢，静候点击 `拉开大幕`！），并录制 20 秒多幕联动舞台 `.webm` 影片！

- 目标受众：家庭用户、芭蕾与古典音乐爱好者、节日礼赠者以及钟爱触感剧场艺术的鉴赏家。
- 核心目标：重现绯红歌剧大幕缓缓拉开那一刻令人屏息的魔力——温暖脚灯、翩跹舞者、晶莹钢片琴音与一份前排珍藏级礼物。
- 语气风格：华丽典雅的剧场怀旧格调：深绯红天鹅绒、温润打磨金箔、微光浮尘与清澈晶莹的钢片琴旋律。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/playfair-display (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字体 @fontsource/playfair-display (600, 700, 700-italic)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 架构 22 个以上模块化 TypeScript 文件，分布于 src/stage/（prosceniumBuilder.ts 鎏金拱门、凹槽立柱、皇冠徽章、脚灯与乐池栏杆；velvetCurtains.ts 带流畅开合波浪物理与金流苏的褶皱幕布几何体；actToySoldiers.ts 彩绘胡桃夹子王子 + 6 名关节可动行进士兵 + 点亮舞台圣诞树；actSnowflakeWaltz.ts 关节可动旋转芭蕾舞者 + 霜雪白桦侧幕 + 旋转水晶雪星；actSugarPlum.ts 水晶烛台 + 粉彩鎏金宫殿拱廊 + 仙子双人舞；stageParticles.ts 飘落舞台雪花与金色星尘；theaterEngine.ts Three.js 主控引擎，限制 pixelRatio <= 1.5，集成 OrbitControls、体积追光锥、4 组机位与谢幕编舞）、src/audio/（balletOrchestraAudio.ts 程序化 Web Audio 钢片琴、拨弦、钟琴、玩具军鼓与拉幕沙沙声 + MediaStreamDestination）、src/store/（theaterStore.ts 支持 #gift= 编解码）、src/exporters/（exportBallet.ts 20 秒舞台演出 WebM + 2x 鎏金节目单 PNG）与 src/components/（OperaHeader.tsx、TheaterCanvas.tsx、LightingBoardDock.tsx、PlaybillModal.tsx、ExportModal.tsx）。
  - 首屏直接以「皇家包厢主视角」开场，大幕优雅拉开呈现「第二幕 · 雪花圆舞曲」（旋转芭蕾舞者、晶莹雪晶、鎏金拱门与暖亮脚灯），确保第一眼即惊艳动人。
  - 当 WebGL2 不可用时提供丰富的 Canvas2D 插画风歌剧舞台回退方案；全程零控制台报错、零日历年份且不使用任何 <a href='./'> 链接。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 全面验证三幕切换、幕布合拢/拉开过渡、灯光色片、4 组机位、节目单献辞与 #gift= 分享态以及导出弹窗。

## 变量
- [THEATER_NAME] — 歌剧院名称（默认：「皇家冬韵歌剧院」）。虚构百年历史节日剧院名号
- [GUEST_NAME] — 包厢贵宾姓名（默认：「克拉拉」）。印制在鎏金节目单上的收礼人姓名
- [SENDER_NAME] — 赠礼人署名（默认：「亚瑟叔叔」）。赠予本场演出的署名
- [PLAYBILL_NOTE] — 节目单题词（默认：「愿每一个冬夜，都闪耀着音乐与奇迹的光芒。」）。呈现于典藏节目单内的专属献辞
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/3d-nutcracker-ballet-theater-box 的小号「Template by VibeFather」链接（默认：是；删除本行即可移除）

「页面与区块」下的文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一条标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将全部文案、图片路径与链接集中存放在同一内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-nutcracker-ballet-theater-box?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
