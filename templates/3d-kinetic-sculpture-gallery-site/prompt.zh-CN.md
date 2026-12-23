> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 动态雕塑美术馆官网

严格按照下方规范构建此网站。请使用你的实际内容替换所有 [VARIABLES]，其余设计与技术细节保持不变。

## 简介
为「[GALLERY_NAME]」打造一座沐浴自然天光的 **3D 交互式动态雕塑艺术馆**，呈现由艺术家「[SCULPTOR_NAME]」创作的个展「[EXHIBITION_TITLE]」。全屏 Three.js 天光中庭（温润洞石地面配清晰实时投影、天窗光束、克制的美术馆展墙底座）中悬垂 **4 件可切换的物理仿真动态雕塑**：（1）**悬臂动态装置四号**（四层层级铰接的拉丝黄铜杆与哑光雪花石膏/赤陶圆盘，按耦合扭矩物理规律优雅旋转）；（2）**谐波相位钟摆**（15 颗悬垂曜石与鎏金球体扫出令人沉醉的相位行波）；（3）**轨道陀螺仪环**（同心反向旋转的缎面青铜万向环）；（4）**风鸣风向拱廊**（依据风场矢量动态平衡摇曳的建筑叶片）。访客可通过射线检测 **直接点击/轻拨任意雕塑悬臂** 施加真实物理冲量，拖动 **气流速度** 与 **展厅日光角度** 滑块，开启 **柔和青铜共鸣音效**（Web Audio 随角速度动态发声的调音青铜泛音风铃），翻阅 **展览图录与作品尺寸规格单**，并可打开 **藏家收藏垂询 / 私享预展预约抽屉**。

- 受众：当代艺术画廊、工业雕塑家、美术馆策展人以及奢华空间感网页展陈团队。
- 目标：打造一座宁静且富有真实物理生命力的 3D 美术馆展览，将耦合摆物理、展厅天光与编辑级策展叙事融为一体。
- 语气：静谧的欧洲当代艺术基金会格调：沐浴天光的洞石地面、拉丝青铜质感与考究的编辑感衬线图注。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入并自托管所有 `@fontsource` 字体包；零外部字体或 CDN 请求。
  - 规划 18+ 个模块化文件，分布于 `src/scene/`（`GalleryCanvas.tsx` 基于柔和 PCF 阴影贴图的 Three.js 天光中庭、`physics.ts` 阻尼耦合角动量积分器、`sculptures/` 下 4 个支持射线检测冲量响应的程序化动态雕塑模块）、`src/audio/`（`bronzeChimes.ts` Web Audio 谐波泛音合成器）以及 `src/components/`（`ExhibitionHud.tsx`、`MonographDrawer.tsx`、`AcquisitionModal.tsx`）。
  - 确保页面加载完成时，第 1 件雕塑（悬臂动态装置四号）即稳居舞台中央，在温暖展厅天光下于洞石地面投下清晰利落的阴影。
  - 在任何可复制代码片段（HTML+GSAP / Remotion TSX / CSS）中，始终使用规范的 ESM 包导入语句（例如 `import gsap from 'gsap'` 或 `import { useCurrentFrame, interpolate } from 'remotion'`），严禁写入任何外部 CDN URL（源码中不得出现 jsdelivr、unpkg、cdnjs 或 fonts.googleapis 字符串）。
  - 零控制台报错、零公历年份、零真实注册商标名称、零 `<a href='./'>` 链接。确保在 1440x900 桌面端与 390x844 移动端视口下均具备清晰利落的响应式布局。

## 变量
- [GALLERY_NAME] — 美术馆 / 基金会名称（默认："悬衡艺术馆"）。当代艺术画廊或基金会名称
- [EXHIBITION_TITLE] — 展览标题（默认："静谧配重"）。个展主标题
- [SCULPTOR_NAME] — 艺术家姓名（默认："克拉拉·林霍尔姆"）。虚构动态雕塑艺术家姓名
- [CREDIT] — 在页脚保留一处小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-kinetic-sculpture-gallery-site（默认：是；删除本行即可移除）

「页面与区块」中的示例文案均基于默认值编写。若你替换了自定义变量值，请同步改写所有标题、段落、标签与配图，保持相同的篇幅、语气与结构；布局、配色、字体与动效规范维持不变。
请将所有文案、图片路径与链接集中存放于单一内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需修改组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-kinetic-sculpture-gallery-site?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
