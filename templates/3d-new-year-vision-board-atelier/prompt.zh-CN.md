> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 新年愿景板工坊

严格按照以下规范构建本网站。将文中的 [VARIABLES] 替换为你的目标内容，其余结构、视觉与交互保持不变。

## 简介
构建 [BRAND]，一座温暖日光感的 Three.js 3D 软木与亚麻桌面新年愿景板与年度目标工坊。访客可平滑旋转与缩放视角，直接在实木亚麻画板上自由钉贴、拖拽、倾斜并定制压纹目标卡、程序化手绘拍立得愿景画、黄铜图钉、深红/鎏金火漆优先级印章以及实时「事业/健康/财务/创作」进度环，同时支持完整的 `localStorage` 本地持久化、JSON 备份还原、`#wish=` URL Hash 链接分享、程序化 Web Audio 触感拟音，以及一键导出超清 4K 桌面（16:9）与手机锁屏（9:19.5）PNG 壁纸。

- 目标受众：希望在富有仪式感的温暖 3D 空间中编排新年愿景、追踪年度支柱进度、向好友分享愿景板并导出印刷级桌面与手机壁纸的设计师、创作者、创业者、学生与认真规划者。
- 核心目标：打造一座令人过目难忘的日光手作画室——打开即呈现构图丰富、光影真实、阴影柔和的 3D 愿景板，在桌面端与移动端皆具备直观顺手的拖拽钉贴交互，并能稳定离线导出高分辨率 4K PNG 壁纸。
- 语气风格：温暖、沐浴日光、沉静克制的手作编辑美学——天然白橡木、织纹亚麻、棉纸凸版卡纸、旋压黄铜与细腻工艺感，杜绝臃肿后台仪表盘与暗黑霓虹套路。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态产物可在任意子路径下无错运行且不生成 Source Map。
  - 在 `src/main.tsx` 中引入自托管字体包 `@fontsource/fraunces`（400、500、600、700、400-italic）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/ibm-plex-mono`（400、500、600），确保界面与高 DPI Canvas 卡片/拍立得/壁纸纹理均离线渲染完全一致的打包字体。
  - 将全部默认品牌变量、预填充愿景板钉贴项、目标子清单、拍立得艺术场景预设、支柱元信息、日光预设与工坊预设集中管理于 `src/content.ts`，方便单文件快速定制。
  - 采用清晰模块化文件组织：`src/types.ts`、`src/content.ts`、`src/utils/storage.ts`、`src/utils/shareHash.ts`、`src/audio/foley.ts`、`src/scene/proceduralTextures.ts`、`src/scene/polaroidArt.ts`、`src/scene/cardTexture.ts`、`src/scene/VisionBoardScene.ts`、`src/export/wallpaperExporter.ts`、`src/components/TopAtelierBar.tsx`、`src/components/PillarRingsHud.tsx`、`src/components/PinInspectorDrawer.tsx`、`src/components/AddPinModal.tsx`、`src/components/WallpaperModal.tsx` 以及 `src/components/BottomCameraBar.tsx`。
  - 在 `VisionBoardScene.ts` 中内置优雅的 WebGL 降级检测：若 WebGL 初始化失败，则自动无缝切换至可交互 2D 日光画板 Canvas 渲染全部可拖拽钉贴项，不抛出控制台报错；在 1440x900 桌面端与 390x844 移动端均通过 `npx tsc --noEmit && npm run build` 严格校验。

## 变量
- [BRAND] — 手作工坊品牌名（默认：「冬至书案」）。显示在画框黄铜铭牌、顶部浮栏与页面标题中的虚构暖纸 3D 愿景板工坊名。
- [OWNER_NAME] — 默认画板主人姓名（默认：「林舒然」）。题写在默认愿景板上的虚构创作者姓名。
- [BOARD_MOTTO] — 画板中央主旨格言（默认：「澄明笃行」）。钉贴于亚麻画板中上方的常青大字愿景宣言（不含具体公历年份）。
- [ATELIER_SUBTITLE] — 画板专刊副标题（默认：「新年愿景 · 日光书案画板」）。不含任何硬编码公历年份与日期的常青副标题。
- [LIGHTING_MOOD] — 默认日光氛围预设（默认：「晨光斜照」）。加载时的初始日光照明预设（晨光斜照、鎏金日落或暖烛夜灯）。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-new-year-vision-board-atelier（默认保留；删除本行即可移除）。

以下「页面与区块」中的示例文案均基于默认值撰写。若你的变量取值不同，请按同等篇幅、语气与结构重写全部标题、段落、标签与配图描述；版式、配色、字体与动效保持规范不变。
将全部文案、素材路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续无需修改组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-new-year-vision-board-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
