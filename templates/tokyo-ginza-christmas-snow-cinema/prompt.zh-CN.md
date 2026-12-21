> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Tokyo Ginza Christmas Snow Cinema

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
构建一个极致精致、如珠宝般的 **Three.js 3D 东京银座香槟金圣诞灯饰与雪景影院工作室**（'[AVENUE_NAME]'），展示来自 [SENDER_NAME] 的建筑节日广告牌 '[BILLBOARD_GREETING]'，并附纪念便签 '[POSTCARD_NOTE]'。调色板捕捉东京丸之内/银座冬夜标志性的极简优雅（`#060912` 清冽的东京冬夜、`#101726` 建筑黑曜石玻璃 HUD、`#F6D78B` 标志性香槟金树灯 LED、`#FFECC4` 温暖玻璃精品橱窗、`#F472B6` 樱花冬玫瑰备选灯饰、`#93C5FD` 蓝宝石水晶备选灯饰与清冽冰面倒影、`#F5F8FC` 细腻雪堆白），架构 24+ 个模块化 TypeScript 文件：(1) **对称香槟金灯饰树大道** —— 16 棵姿态优雅的程序化 3D 冬季榉树沿光洁石质大道两侧排列，每棵都披挂密集的实例化闪烁**香槟金灯饰 LED**（1,800+ 个实例，以柔和的有机波浪微光闪烁！），可在 `Champagne Gold`（默认！）、`Sakura Winter Rose` 和 `Sapphire Crystal` 之间实时切换；(2) **建筑级奢华玻璃旗舰店、人行横道与活力街道** —— 清冽的现代主义玻璃与石灰岩精品塔楼，配有程序化暖光展示橱窗；一块宏伟发光的建筑广告牌，动态贴图显示 `[BILLBOARD_GREETING]`；光洁的覆雪白条纹东京人行横道映出金色倒影；8 辆平稳滑行的深色豪华轿车/出租车，配有干净的车头灯与深红 LED 尾灯；撑半透明雨伞漫步的冬季行人；以及 900+ 个发光漂浮的散景雪花；(3) **5 个宁静电影机位与自动化 20 秒导演剪辑** —— `Boulevard Champagne Hero`（对称金色光之隧道！）、`Umbrella Stroll POV`、`Crosswalk Low Reflection`、`Flagship Glass Dolly` 和 `Ginza Aerial Crane`；(4) **极简建筑风控制与个性化（`#gift=`）** —— 切换 3 种灯饰调色板，调节 `Snowfall`、`Bokeh Glow`、`Street Tempo`，并通过 `#gift=` 分享链接实时自定义 `[BILLBOARD_GREETING]` / `[SENDER_NAME]` / `[POSTCARD_NOTE]`；以及 (5) **程序化日本冬季 City-Pop Rhodes 与风铃音频 + 20 秒 60fps `.webm` 影片与极简东京明信片 PNG 导出**！

- 受众：美学电影爱好者、设计师、亚洲及全球节日受众，以及追求极致时髦现代冬季优雅感的送礼者。
- 目标：带来即刻的“十二月雪中漫步东京丸之内”的魔力——对称的发光香槟金树隧道、光洁倒影，以及梦幻的冬季 Rhodes 和弦。
- 基调：极简日式冬季奢华：闪烁的香槟金、建筑玻璃的纯净、宁静的湿润倒影，以及温暖的夜间浪漫。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 在 vite.config.ts 中配置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/ginza/ 下架构 24+ 个模块化 TypeScript 文件（illuminationTrees.ts：16 棵分枝 3D 榉树，包裹 1,800+ 个 instanced 香槟金/玫瑰/蓝宝石 LED，带波浪微光；glassFlagships.ts：极简建筑玻璃精品店，带程序化奢华橱窗和实时发光的 `[BILLBOARD_GREETING]` 招牌；boulevardAndCrosswalk.ts：反光湿石大道、清晰白色行人全向十字路口、发光长椅和街道雕塑；streetLife.ts：流畅滑行的轿车/出租车，带发光尾灯条 + 撑伞漫步的行人 + 900+ 发光雪花和散景光球；ginzaEngine.ts：Three.js 控制器，pixelRatio <= 1.5、OrbitControls、5 个电影摄像机及 20s 自动导演剪辑），src/audio/（tokyoRhodesAudio.ts：程序化 Web Audio 华丽 Rhodes 大七和弦冬季进行、水晶铃音、轻柔雪寂和温和铃声反馈 + MediaStreamDestination），src/store/（ginzaStore.ts 带 #gift= 编码/解码），src/exporters/（exportGinzaFilm.ts：20s 60fps Cinema WebM + 2x Editorial Tokyo Postcard PNG），以及 src/components/（GinzaHeader.tsx、GinzaViewport.tsx、IlluminationDock.tsx、BillboardGiftDrawer.tsx、ExportModal.tsx）。
  - 立即以 'Boulevard Champagne Hero' 视角打开，直视对称发光的香槟金 LED 树隧道、光亮照明的十字路口、流畅的轿车和发光的 `[BILLBOARD_GREETING]`。
  - 当 WebGL2 不可用时，包含丰富的 Canvas2D 插画风格东京灯饰回退方案，零控制台错误、零日历年份、零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下，跨全部 5 个摄像机、全部 3 种灯饰配色、自定义广告牌文字、#gift= 分享链接和导出模态框进行全面验证。

## 变量
- [AVENUE_NAME] — 东京大道标题（默认："Hikari Dori Ginza"）。虚构的东京冬季灯光大道
- [BILLBOARD_GREETING] — 建筑广告牌（默认："MERRY CHRISTMAS · YUMI"）。沿 3D 大道渲染的发光奢华广告牌
- [SENDER_NAME] — 明信片签名（默认："Haruto"）。签在极简东京冬季明信片上
- [POSTCARD_NOTE] — 冬季问候语（默认："May champagne lights and quiet snowfall brighten your winter."）。印在导出的纪念明信片上
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/tokyo-ginza-christmas-snow-cinema（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/tokyo-ginza-christmas-snow-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
