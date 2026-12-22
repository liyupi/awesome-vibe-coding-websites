> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 极光冰屋圣诞庇护所

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
打造一座极度静谧、令人屏息赞叹的 **Three.js 3D 北极玻璃穹顶圣诞冰屋庇护所与 GLSL 极光许愿工坊**（「[SANCTUARY_NAME]」），由 [SENDER_NAME] 专属献给 [RECIPIENT_NAME]，承载星夜祈愿「[WISH_TEXT]」。整体色彩将流光溢彩的极地极光光幕与温暖琥珀炉火交融（`#030812` 深邃北极夜空、`#0D1928` 霜雾玻璃 HUD 面板、`#2CEAA3` 流光极光翡翠绿、`#8B5CF6` 极冠紫罗兰、`#FFAE52` 温暖铸铁壁炉余烬与冰屋室内琥珀灯火、`#E11D48` 温暖羊毛盖毯与圣诞饰物绯红、`#EAF6FF` 月映拉普兰白雪），采用 22 个以上模块化 TypeScript 文件精心架构：(1) **自定义 GLSL 体积多层光幕北极光与流星夜空** — 3 层凌空起伏的自定义 GLSL ShaderMaterial 极光丝带，以动态噪声驱动垂直光柱流泄，呈现翡翠绿—青碧—紫罗兰的丝滑纵向渐变，伴随 1,200 颗以上闪烁繁星、周期性划过天际的流星、3 种极光光谱预设（`拉普兰翡翠`、`冬至极光紫`、`玫瑰鎏金极光`）以及实时 `太阳风活跃度` 滑块；(2) **内外双尺度无缝 Three.js 测地线玻璃冰屋（室内外皆可畅游！）** — 细节精致的多面体测地线原木与玻璃穹顶，顶缘覆以微霜积雪，坐落于圆形白桦木平台之上：室内铺陈温暖原木地板，内置噼啪作响、余烬跃动的铸铁柴火炉、铺有北欧羊毛毯的观星卧榻、点亮暖光仙女灯泡的迷你圣诞云杉与精美礼盒；室外则以 2 座相邻发光冰屋、披雪拉普兰云杉林、暖光小径矮灯、静谧驯鹿剪影与飘落晶雪环绕主冰屋；(3) **4 个丝滑运镜视角含「穹顶内观星第一视角」** — 在 `庇护所全景环绕`（漫天舞动极光下的暖光玻璃冰屋）、`玻璃穹顶内观星视角`（真正置身温暖木屋内，透过测地线玻璃穹顶仰望漫天极光！）、`壁炉暖火特写` 与 `极光天顶仰望` 之间柔滑切换；(4) **互动式「放飞许愿天灯」与命名星座仪式（`#gift=`）** — 输入专属圣诞心愿与收礼人姓名，点击 `放飞许愿天灯`，一盏温暖摇曳的发光纸灯便穿过雪幕缓缓升入极光夜空，最终化作一颗可点击查看心愿的闪烁命名星辰！所有放飞的心愿与专属题献均保存在 `#gift=` 分享链接中；(5) **程序化冰川玻璃竖琴与壁炉音效 + 2x 北极明信片 PNG 与 20 秒极光电影 `.webm` 导出** — 空灵的 Web Audio 玻璃竖琴琶音、轻柔亚北极微风、柴火炉噼啪微响与清越许愿升空铃音，并无缝接入真实 20 秒 60fps 极光节日电影导出器！

- 目标受众：梦想家、旅行者、冬日疗愈爱好者，以及寻找触动人心、静谧唯美北极光圣诞体验的送礼人。
- 核心目标：第一眼即刻带来令人屏息的宁静与惊叹——拉普兰雪野间暖光盈盈的玻璃冰屋、头顶实时舞动的 GLSL 极光，以及难以忘怀的穹顶内仰望星空与放飞许愿天灯体验。
- 品牌基调：超然澄澈的北欧静谧美学——翡翠与紫罗兰流光极光、柴火炉琥珀暖意、凛冽冰晶雪花与空灵玻璃竖琴和声。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字集 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将 22 个以上模块化 TypeScript 文件清晰划分至以下目录：src/arctic/（auroraShader.ts 带 3 套光谱、动态噪声光束与流星划痕的自定义多层光幕 GLSL ShaderMaterial、glassIglooBuilder.ts 精致测地线木构玻璃穹顶含半透明微霜玻璃、原木平台、噼啪铸铁壁炉、毛毯卧榻及室内外均清晰可见的发光迷你圣诞树与礼盒、laplandTerrain.ts 起伏雪原地形、挂霜北极松林、2 座暖光邻屋、木质提灯小径与驯鹿剪影、wishLanternSystem.ts 冉冉升空并化作可点击命名星座的发光许愿天灯 + 700 片轻盈雪花、sanctuaryEngine.ts pixelRatio <= 1.5 的 Three.js 主控引擎含 OrbitControls、丝滑室内外镜头过渡与 20 秒极光电影自动运镜）、src/audio/（glacialAudio.ts 程序化 Web Audio 玻璃竖琴泛音铺底、轻柔木炉噼啪声、北极微风与清澈许愿铃音 + MediaStreamDestination）、src/store/（sanctuaryStore.ts 支持 #gift= 编解码）、src/exporters/（exportAurora.ts 20 秒 60fps 极光电影 WebM + 2x 北极典藏明信片 PNG），以及 src/components/（SanctuaryHeader.tsx、ArcticViewport.tsx、AuroraControlDock.tsx、WishLanternDrawer.tsx、ExportModal.tsx）。
  - 首屏直接以「拉普兰翡翠」极光下的「庇护所全景环绕」视角展开，清晰框入暖光玻璃穹顶冰屋、挂霜云杉与头顶舞动的北极光幕，并配备醒目的一键「步入玻璃穹顶」与「放飞许愿天灯」操作栏。
  - 当 WebGL2 不可用时提供精美的 Canvas2D 插画版极光与玻璃冰屋降级画面，确保零控制台报错、零公历年份、零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 环境下全面验证：在穹顶内观星视角与室外环绕视角间切换、切换全部 3 种极光光谱、放飞一盏自定义许愿天灯、测试 #gift= 分享状态，并验证 PNG/WebM 导出弹窗。

## 变量
- [SANCTUARY_NAME] — 北极庇护所名称（默认值：「极光穹境冰屋」）。原创拉普兰玻璃冰屋度假庇护所名
- [RECIPIENT_NAME] — 许愿星辰收礼人（默认值：「云舒」）。铭刻于主极光许愿星座的收礼人姓名
- [SENDER_NAME] — 许愿人署名（默认值：「陆屿」）。落款于北极典藏明信片的寄件人
- [WISH_TEXT] — 主题节日祈愿（默认值：「愿漫天北极光指引你的冬日，满载安宁与奇遇。」）。主发光许愿天灯所承载的祝福寄语
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/3d-aurora-igloo-christmas-sanctuary（默认：保留；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。若你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签和图像文案。布局、色彩、字体排版与动效保持原样不变。
将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块分键管理，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-aurora-igloo-christmas-sanctuary?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
