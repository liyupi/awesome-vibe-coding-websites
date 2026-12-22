> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 瓷器茶道茶亭

请严格按照以下说明构建此网站。请将所有 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互请完整保留。

## 简介
构建一座宁静深邃、博物馆级质感的 **Three.js 3D 日式侘寂瓷器茶道茶亭**（「[PAVILION_NAME]」），由主人 [HOST_NAME] 在悬挂着茶禅卷轴铭文「[SCROLL_MOTTO]」的茶室中款待贵宾 [GUEST_NAME]。整体以淡雅桧木雪松、天然和纸羊皮纸、青瓷翠绿与粗陶炭墨为视觉基调（`#F3EEE4` 和纸 UI 界面、`#E7DFD0` 榻榻米亚麻控件、`#25221E` 墨炭深灰、`#2E6F4E` 仪式级翡翠抹茶与青瓷釉色、`#B88B44` 金缮金漆修补纹脉、`#A83232` 冬梅绯红与朱砂印章），并规划 24+ 个模块化 TypeScript 文件：（1）**直面雪景禅庭的桧木障子茶亭** — 编织榻榻米地板、透出暖光的推拉*障子*木格移门框住覆雪禅意庭院池塘与轻柔水波、精雕花岗岩*石灯笼*、青苔庭石、探入窗景且花瓣飘落的绯红冬梅枝干，以及动态绘制 `[SCROLL_MOTTO]` 的竖幅*挂轴*书法卷轴；（2）**触感十足的四步 3D 茶道茶席与瓷釉切换器** — 低矮雪松茶盘上摆放着置于微红炭炉上方、热气袅袅的铸铁*铁瓶*茶壶、竹制*茶杓*、雕刻细齿的竹制*茶筅*，以及拉坯车削成型的 3D 粗陶*茶碗*，支持 4 种地道釉面切换（`京都青瓷`、`黑乐烧`、`金缮金脉`、`志野雪釉`）；支持分步互动（`1. 舀取抹茶`、`2. 冲注热水` — 铁壶倾倒动画 + 莹润水流弧线 + 袅袅升腾的蒸汽！、`3. 点茶击拂` — 移动或点击竹制茶筅搅动茶汤，在碗面逐渐打起绵密莹亮的翡翠微沫！、`4. 奉茶予 [GUEST_NAME]`）；（3）**4 组冥想机位与 3 种季节光影** — `茶席榻榻米主视角`、`茶碗击拂微距`、`雪景禅庭水苑` 与 `障子暮色远眺`；可切换 `冬雪晨光`（默认日光静谧氛围！）、`金秋红枫` 与 `月夜烛茶`；（4）**程序化竹制*鹿威*、注水声、茶筅轻刷与五声音阶古筝 Web Audio 音效**；以及（5）**可分享的书法茶帖 `#gift=` 链接、2 倍高清杂志茶笺 PNG 与 20 秒茶道仪式 `.webm` 视频导出**！

- 目标受众：设计鉴赏家、正念冥想爱好者、日本工艺迷，以及希望赠予一份静谧难忘的交互艺术作品的送礼者。
- 目标：第一时间带来扑面而来的宁静之美——阳光穿过障子木格洒在袅袅升腾的铁壶蒸汽、金缮粗陶与旋转的翡翠抹茶微沫之上。
- 语调：博物馆级日式侘寂静气：温润淡雅的桧木气息、青瓷翠意、轻柔注水声、疏朗古筝拨弦与从容不迫的当下临在感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在以下目录中构建 24+ 个模块化 TypeScript 文件：src/pavilion/（teaHouseArch.ts 桧木立柱、编织榻榻米地板、推拉障子移门与动态 `[SCROLL_MOTTO]` 挂轴；zenCourtyard.ts 涟漪庭院池塘、覆雪庭石、花岗岩石灯笼、绯红冬梅枝、飘雪/花瓣粒子与 3 套季节色盘；teaUtensils.ts 车削成型的茶碗与 4 种程序化瓷釉/金缮材质、带倾倒水流与袅袅蒸汽动画的铸铁铁瓶茶壶、竹制茶杓与茶筅以及旋转翡翠抹茶微沫着色器；teaEngine.ts 负责 Three.js 渲染控制，pixelRatio <= 1.5、OrbitControls、四步交互茶道编排与 4 组冥想机位）、src/audio/（chadoAudio.ts Web Audio 空心竹鹿威敲击声、热水冲注声、轻快茶筅击拂声、疏朗五声音阶古筝拨弦及 MediaStreamDestination）、src/store/（teaStore.ts 含 #gift= 编解码）、src/exporters/（exportTea.ts 20 秒茶道仪式 WebM 与 2x 杂志茶帖 PNG 导出），以及 src/components/（PavilionHeader.tsx、TeaViewport.tsx、RitualStepsDock.tsx、ScrollInvitationDrawer.tsx、ExportModal.tsx）。
  - 页面开启即进入静谧晴朗的「冬雪晨光」场景，构图涵盖温润桧木茶盘、冒着蒸汽的铸铁茶壶、温润光泽的「京都青瓷」茶碗、敞开障子门外的雪池与梅枝，以及清爽的四步点茶仪式栏。
  - 当 WebGL2 不可用时提供精美的 Canvas2D 插画风茶亭降级渲染，保持零控制台报错、零公历年份与零 <a href='./'> 链接。

## 变量
- [PAVILION_NAME] — 茶亭名称（默认：「清岚茶亭」）。虚构的京都风格茶室
- [GUEST_NAME] — 受邀茶客（默认：「花音」）。题写于茶道邀请卷轴之上
- [HOST_NAME] — 茶主落款（默认：「空澄」）。在茶帖上搭配朱砂印章落款
- [SCROLL_MOTTO] — 挂轴禅语（默认：「一碗静心，万物皆安。」）。渲染于茶室挂轴与茶帖卡片
- [CREDIT] — 在页脚保留一个小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-porcelain-tea-ceremony-pavilion（默认：是；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的篇幅、语调与结构重写所有标题、段落、标签与配图描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-porcelain-tea-ceremony-pavilion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
