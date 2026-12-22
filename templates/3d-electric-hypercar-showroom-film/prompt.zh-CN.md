> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 电动超跑展厅影片

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余设计、布局与交互规范保持不变。

## 简介
为「[MARQUE_NAME] [MODEL_CODE]」构建旗舰代理商水准的 **Three.js 3D 电动超跑发布展厅与广告影片工作室**，重点突出「[HERO_STAT]」与「[OWNER_PLAQUE]」。视觉风格致敬米兰/慕尼黑私密设计中心品鉴发布会（`#06070A` 展厅黑曜石底色、`#12151C` 碳纤维玻璃配置器 HUD、`#E8EDF5` 拉丝液态钛金属排版、`#E11D48` 脉动贯穿式绯红尾灯与卡钳、`#F59E0B` 暖钨丝柔光灯箱轮廓光、`#38BDF8` 冰白前日行灯光徽），规划 24+ 模块化 TypeScript 文件：（1）**雕塑感 3D 电动超跑，含动态蝴蝶剪刀门与主动空力系统**——低趴流线型程序化 3D 超跑车身（基于 `ExtrudeGeometry`/曲面放样翼子板、雕塑感泪滴玻璃座舱罩、内部可见发光极简异形方向盘与 HUD、多孔尾部扩散器、4 只精细深凹锻造合金轮毂配打孔刹车盘与彩色卡钳）、丝滑**电动启闭蝴蝶剪刀门**、**可升起主动式尾翼**，以及动态流水点亮的**前日行灯与贯穿式绯红尾灯带**；（2）**建筑级线性柔光灯箱转台展厅**——带水磨石板倒影的旋转圆形展台，顶部环绕极具戏剧张力的线性 LED 柔光灯条，搭配程序化影棚 PMREM 环境反射让清漆漆面呈现真实金属光泽，并支持 3 套布光方案（`暖钨戏剧光`、`冰白建筑光`、`赛博落日`）；（3）**实时高定配置器**——6 款金属清漆车色（`液态银`、`曜石碳`、`赛道绯红`、`冰川白`、`英伦祖母绿`、`熔日古铜`）、3 款锻造轮毂样式、4 种卡钳配色，以及 `剪刀门`、`主动尾翼`、`迎宾灯语` 与 `展台旋转` 开关；（4）**5 组商业广告机位与全自动 20 秒 6 镜头发布导演片**——`展台主视角`、`低伏前铲掠镜`、`座舱 HUD 视角`、`尾灯微距` 与 `顶视剪影`；以及（5）**程序化未来电驱扭矩扫频与影院级超低音合成音效 + 可分享 `#gift=` 定制配置链接、2x 藏家规格海报 PNG 与 20 秒 60fps 商业广告 `.webm` 视频导出**！

- 目标受众：汽车文化爱好者、3D 产品设计师、创意代理机构，以及展示旗舰级工业硬件的品牌团队。
- 核心目标：第一时间触发「等等，这竟然是实时可交互的 Three.js 展厅？！」的惊艳体验——展开剪刀门、流动清漆反光、贯穿迎宾灯语，并支持一键录制导出 20 秒商业广告片。
- 语调风格：凌厉锋锐的奢华超跑格调：黑曜石影棚雕塑光影、金属清漆精密质感、未来电驱声浪与克制笃定的气场。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在 24+ 模块化 TypeScript 文件中完成架构划分：src/showroom/（carBodyBuilder.ts 雕塑感气动超跑车身、曲面翼子板、玻璃座舱罩、可见发光座舱方向盘、动态蝴蝶剪刀门与可展开主动尾翼；wheelsAndLights.ts 3 款锻造轮毂、刹车盘/卡钳与动态流水日行灯/尾灯着色器；studioHall.ts 旋转拉丝石板转台、顶部线性影棚灯带、程序化 PMREM 清漆反射环境与 3 套布光方案；showroomEngine.ts Three.js 主控制器，限定 pixelRatio <= 1.5，集成 OrbitControls、5 组商业广告机位与 20 秒 6 镜头全自动导演系统）、src/audio/（evShowroomAudio.ts Web Audio 未来电驱扭矩扫频、剪刀门液压作动声、LED 迎宾和弦与深沉商业片超低音铺底 + MediaStreamDestination 音频录制轨）、src/store/（carStore.ts 含 #gift= 配置分享编解码）、src/exporters/（exportCommercial.ts 20 秒 60fps 发布广告 WebM 导出与 2x 规格海报 PNG 导出）及 src/components/（ShowroomHeader.tsx、CarViewport.tsx、SpecConfiguratorRail.tsx、FilmDirectorDock.tsx、ExportModal.tsx）。
  - 首帧直接以「暖钨戏剧光」下的「展台主视角」开场，呈现「液态银」超跑在转台上缓缓旋转、前后 LED 灯带熠熠生辉，并叠印清晰克制的 `[MARQUE_NAME] [MODEL_CODE]` 与 `[HERO_STAT]` 信息层。
  - 当 WebGL2 不可用时提供精绘 Canvas2D 超跑展厅降级画面；确保零控制台报错、零公历年份、零 <a href='./'> 链接。

## 变量
- [MARQUE_NAME] — 超跑品牌名称（默认：「星曜」）。原创虚构电动超跑品牌
- [MODEL_CODE] — 车型代号（默认：「GT-01」）。展示于顶栏与规格海报的车型铭牌
- [HERO_STAT] — 核心性能指标（默认：「1.9s · 0–100 KM/H」）。低调呈现在展厅 HUD 与规格海报中
- [OWNER_PLAQUE] — 车主铭牌铭文（默认：「高定工坊 · 01 号底盘」）。镌刻于导出规格表中的定制铭牌
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/3d-electric-hypercar-showroom-film（默认：保留；删除此行即可移除）

「页面与区块」中的文案均基于上述默认值撰写。如果你的变量值不同，请按同等字数、语调与结构改写所有标题、段落、标签与画面说明；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-electric-hypercar-showroom-film?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
