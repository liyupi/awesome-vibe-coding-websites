> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 互动个人年度回顾故事工坊

严格按照以下规范构建本网站。将文中的 [VARIABLES] 替换为你的目标内容，其余结构、视觉与交互保持不变。

## 简介
构建 [BRAND]，一款黑金编辑感互动个人年度回顾 H5 影院级故事工坊，包含 7 章节全屏电影式故事引擎、支持 `localStorage` 自动持久化的实时侧滑自定义工坊抽屉、让好友一键重播完全一致定制故事的 `#wrapped=` URL Hash 分享链接、带一键静音开关的程序化 Web Audio 环境和弦配乐，以及纯离线 2x 竖版 PNG 典藏海报与 60fps WebM 精选短片导出功能。

- 目标受众：希望在零后端、无第三方平台依赖的前提下，自由定制、回放并向好友或读者分享高质感视觉年度回顾故事的创作者、设计师、创业者、写作者与独立开发者。
- 核心目标：交付一座展厅级互动 H5 故事工坊——首屏即直接进入极具视觉压迫力的第一章封面，在桌面端与移动端皆能流畅浏览章节与实时编辑，并能真正在本地离线导出高清 2x PNG 海报、60fps WebM 短片与可复现分享链接。
- 语气风格：温润、克制、富有文学质感与奢侈品编辑画册气韵——如纸质典藏专刊与私密放映室的结合，拒绝廉价街机霓虹或千篇一律的后台报表腔调。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态产物可在任意子路径独立运行且不生成 Source Map。
  - 在 `src/main.tsx` 中直接引入自托管字体包 `@fontsource/cormorant-garamond`（400、500、600、700、400-italic、600-italic）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）——严禁引用任何远程字体 CDN。
  - 将全部默认故事数据、品牌变量、章节元信息、世界城市坐标预设、项目作品、书单与 3 套一键人设预设集中存放在 `src/content.ts`，方便用户单文件快速替换品牌与内容。
  - 采用清晰模块化目录：`src/types.ts`、`src/content.ts`、`src/utils/shareHash.ts`、`src/utils/storage.ts`、`src/audio/soundscape.ts`、`src/export/posterPng.ts`、`src/export/reelWebm.ts`、`src/components/AmbientBackdrop.tsx`、`src/components/Odometer.tsx`、`src/components/RadarChart.tsx`、`src/components/WorldRouteMap.tsx`、`src/components/CadenceChart.tsx`、`src/components/CustomizeDrawer.tsx`、`src/components/ExportModal.tsx` 以及 `src/components/chapters/Chapter1Cover.tsx` 至 `Chapter7Finale.tsx`。
  - 确保 TypeScript 严格模式零报错（`npx tsc --noEmit && npm run build`），在 1440x900 桌面端与 390x844 移动端均零控制台错误。

## 变量
- [BRAND] — 工坊 / 专刊名称（默认：「纪年册·年度志」）。显示在顶部徽标、典藏海报与页面标题中的虚构编辑故事工坊名。
- [PERSONA_NAME] — 默认讲述者姓名（默认：「林砚舟」）。预填充示例故事中的虚构创作者姓名。
- [ANNUAL_KEYWORD] — 默认年度核心关键词（默认：「从容」）。作为第一章视觉主轴与导出典藏海报焦点的凝练年度关键词。
- [HOME_CITY] — 讲述者常驻城市（默认：「里斯本」）。第三章旅行航线图谱的起点城市。
- [EDITION_LABEL] — 专刊副标题（默认：「这一年的个人编辑专刊」）。不含固定公历年份的常青副标题。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/interactive-personal-year-wrapped-story（默认保留；删除本行即可移除）。

以下「页面与区块」中的示例文案均基于默认值撰写。若你的变量取值不同，请按同等篇幅、语气与结构重写全部标题、段落、标签与配图描述；版式、配色、字体与动效保持规范不变。
将全部文案、素材路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续无需修改组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/interactive-personal-year-wrapped-story?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
