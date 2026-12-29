> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 金属荣誉徽章揭晓动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血深邃黑曜丝绒画布（`#080706`）60fps 确定性殿堂级荣誉与里程碑片头动效，居中呈现一枚雕塑感拉丝香槟金 3D 金属徽章（[AWARD_TITLE] · [AWARD_SUBTITLE]）在丝滑 3D 透视下庄严旋转。在 `t = 0.00s` 首帧，金属徽章即已宏伟居中（约占舞台高度 68%）、光彩熠熠且极具奢华质感——呈现典雅的 -14° 3D 偏航英雄角，一道斜向炽白各向异性焦散反光正优雅扫过其精雕倒角齿纹边沿、对称精刻双月桂花环、浮雕八芒星徽以及锋利压印的经典 `Cinzel` 铭文（`CRAFT AWARD` / `SITE OF THE SEASON` / [BRAND]），周身萦绕飘浮的金色微尘与柔和发布会地面聚光。在 `window.__vfSeek(t)` 驱动的 8.0 秒确定性无缝循环中，徽章完成一次沉稳庄重的 3D 立体回旋（真实呈现 28 层挤压精铣齿纹币边厚度、背面雕花单字印章以及掠过拉丝金属表面的各向异性焦散高光与菱形边角星芒），并无缝回归 `t = 0.00s`。首屏加载时仅展示居中占据 >= 82% 视觉焦点的实时 60fps 3D 金属徽章舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：设计工作室、高端数字创意机构、SaaS 发布营销团队、峰会制片人与独立创作者，用于打造殿堂级荣誉徽章、里程碑发布会片头与庆贺短片。
- 目标：在第 0 帧即刻交付极具金工触感与博物馆级质感的 60fps 3D 拉丝香槟金荣誉徽章动效，支持 `window.__vfSeek(t)` 确定性寻帧、28 层精铣齿纹边 3D 旋转、掠扫各向异性焦散高光、精密雕刻月桂几何、视差金色浮尘、带静音开关的手势触发铜管谐波微光声效、自定义奖项铭文输入、3 套金属表面工艺预设（Champagne Gold、Brushed Platinum、Rose Bronze）、时间轴拖轨、真实浏览器离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：殿堂级发布会奢华感、雕塑感精密制表与高级金工——深邃黑曜丝绒与拉丝香槟金、古铜暗谷、炽白菱形焦散星芒形成强烈质感对比。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/cinzel (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/cinzel/600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`），并在 `src/index.css` 中通过 `@theme` 定义展示体、无衬线体与等宽字体令牌。绘制 Canvas 2D 雕刻 `Cinzel` 铭文前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧压印铭文字形锋利清晰。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/awardBadge.ts`、`src/engine/metalTextures.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/velvetStageLayer.ts`、`src/engine/layers/medallion3DLayer.ts`、`src/engine/layers/laurelEngravingLayer.ts`、`src/engine/layers/causticDustLayer.ts`、`src/audio/brassShimmerSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/AwardBadgeStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderAwardBadgeFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 8.0)` 驱动（480 帧 = 8.0s 60fps 无缝循环，支持 0.5x–2.0x 变速），在高 DPI HTML5 Canvas 2D 上采用数学 3D 偏航/俯仰透视投影（28 层挤压精铣齿纹柱边 + 预渲染径向拉丝金属正面缓冲 + 动态光照角各向异性焦散叠加 + 雕刻纹饰背面印章），确保在无头 Metal/CPU、2x PNG 与 60fps WebM 导出中 100% 确定性且零 WebGL 上下文丢失，并在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 8.0` 与 `window.__vfPlay = () => void`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[AWARD_TITLE]、[AWARD_SUBTITLE]、[EDITION_MARK]）、3 套精选殿堂荣誉预设（Site of the Season、Design Craft Winner、Launch of the Quarter）、3 套金属工艺涂装（默认 Champagne Gold、Brushed Platinum、Rose Bronze）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 镌刻于徽章下方丝绒舞台的虚构获奖工作室或项目名称（默认：「索琳艺室」）。显示于徽章印记之下并用作导出 WebM/PNG 文件名前缀的简短虚构工作室名。
- [AWARD_TITLE] — 压印于徽章正中央的经典大写荣誉主铭文（默认：「CRAFT AWARD」）。以拉丝香槟金浮雕 `Cinzel 700` 镌刻的 2–3 词醒目主标题。
- [AWARD_SUBTITLE] — 镌刻于主标题下方的荣誉奖项称号（默认：「SITE OF THE SEASON」）。简短殿堂级奖项副题（严禁出现公历日期或年份）。
- [EDITION_MARK] — 印制于黑曜丝绒舞台徽章下方的紧凑发布会典藏编号（默认：「PRESTIGE EDITION · NO. 01」）。简短大写序号或典藏铭文（零公历年份）。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-metallic-award-badge-reveal（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有徽章铭文、典藏编号与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-metallic-award-badge-reveal?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
