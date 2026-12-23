> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 日式苔庭木构茶亭

严格按照下方规范构建此网站。请使用你的实际内容替换所有 [VARIABLES]，其余设计与技术细节保持不变。

## 简介
打造一座美术馆级的 **3D 交互式京都桧木茶亭与青苔庭园建筑体验站**，呈现由「[ARCHITECT_STUDIO]」在「[DISTRICT]」构筑的「[PAVILION_NAME]」。全视口 Three.js 建筑场景以细腻丰富的程序化几何构建：采用榫卯立柱的桧木缘侧廊道（Engawa）、透出暖光的障子格栅拉门（Shoji）、曲线舒展的陶土瓦屋檐（Kawara）、起伏柔和的翠绿苔丘、玄武岩汀步飞石、精耙白砂枯山水庭院（在白砂上点击或拖拽即可漾起柔缓的同心砂纹波动画！）、姿态清瘦的造型鸡爪槭红枫（伴随应季落叶或雪花飘落），以及一座可周期性蓄水倾倒的动态竹制惊鹿水钵（Shishi-odoshi），每次回落都会触发清脆的 Web Audio 程序合成空竹敲击声与涓涓流水声。极简悬浮美术馆 HUD 支持访客自由切换 **4 组四季氛围**（`春岚薄雾` / `夏木斑驳` / `秋枫朱染` / `冬雪寂境`）、调节 **太阳方位角**、在 **5 个精选建筑机位**间平滑切换（`缘侧回廊`、`庭园俯瞰`、`檐口榫卯特写`、`锦鲤石水钵`、`鸟瞰平面`）、展开 **2D 建筑平面图与木作榫卯蓝图抽屉**、打开静谧的 **私享茶席预约抽屉**，并支持录制 **15 秒电影级环绕 WebM 短片或导出 2x PNG 明信片**。

- 受众：建筑师、高端旅宿与酒店品牌、文化美术馆以及钟爱静谧交互式 3D 工艺的体验者。
- 目标：以实时 3D 技术展现美术馆级的木构温润质感、自然光影、四季流转氛围与 Web Audio 声景禅意。
- 语气：侘寂建筑诗意：温润桧木肌理、静谧翠绿苔丘与从容克制的编辑感衬线排版。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入并自托管所有 `@fontsource` 字体包；零外部字体或 CDN 请求。
  - 规划 20+ 个模块化文件，分布于 `src/scene/`（`GardenCanvas.tsx` 基于 ACESFilmicToneMapping 与柔和阴影贴图的 Three.js 渲染器、`pavilionModel.ts` 桧木缘侧/障子格栅/陶瓦屋檐榫卯建模、`mossAndGravel.ts` 起伏苔丘 + 射线检测白砂交互波纹 + 玄武岩汀步、`mapleAndWeather.ts` 四季枫叶与雨/叶/雪粒子系统、`bambooFountain.ts` 动态竹制惊鹿摆动机构）、`src/audio/`（`gardenAudio.ts` 程序化竹击声与潺潺溪流声景）以及 `src/components/`（`MuseumHud.tsx`、`FloorplanModal.tsx`、`VisitReservationDrawer.tsx`、`FilmExporter.tsx`）。
  - 页面初始状态即呈现温润的黄金时刻秋日/春日斑驳日照，柔和洒落在桧木缘侧与苔庭之上，且无任何遮挡画面的模态弹窗。
  - 在任何可复制代码片段（HTML+GSAP / Remotion TSX / CSS）中，始终使用规范的 ESM 包导入语句（例如 `import gsap from 'gsap'` 或 `import { useCurrentFrame, interpolate } from 'remotion'`），严禁写入任何外部 CDN URL（源码中不得出现 jsdelivr、unpkg、cdnjs 或 fonts.googleapis 字符串）。
  - 零控制台报错、零公历年份、零真实注册商标名称、零 `<a href='./'>` 链接。确保在 1440x900 桌面端与 390x844 移动端视口下均具备清晰利落的响应式布局。

## 变量
- [PAVILION_NAME] — 茶亭名称（默认："苔庵茶亭"）。建筑静修空间的名称
- [ARCHITECT_STUDIO] — 建筑事务所（默认："青木构筑事务所"）。虚构建筑设计事务所名称
- [DISTRICT] — 所在地域（默认："京都·东山"）。建筑所处的地理风貌与街区
- [CREDIT] — 在页脚保留一处小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-japanese-moss-garden-pavilion（默认：是；删除本行即可移除）

「页面与区块」中的示例文案均基于默认值编写。若你替换了自定义变量值，请同步改写所有标题、段落、标签与配图，保持相同的篇幅、语气与结构；布局、配色、字体与动效规范维持不变。
请将所有文案、图片路径与链接集中存放于单一内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需修改组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-japanese-moss-garden-pavilion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
