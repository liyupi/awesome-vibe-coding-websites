> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

## 纯净极简单品展示舞台（最高优先级视觉与架构规范）
- **全屏极简纯色画布**：首屏加载时（桌面端 1440×900 与移动端 390×844）铺满 100dvh 的纯粹极黑画布（#040507），正中央聚焦展示发光折射文件拖拽上传组件。
- **零干扰居中主角（杜绝工具台杂讯）**：画面正中央只放大陈列**这一个可交互原子组件本体**（占画面视觉重心 55%～68%，四周留足高级呼吸留白）。首屏**不要**放通栏顶部导航条，**不要**铺开多排预设与滑块控制面板，**不要**展开底部代码条，**绝对不要**出现任何页脚或 "Template by VibeFather" 字样。
- **角落极简折叠胶囊**：仅在右下角放置一枚克制轻盈的半透明悬浮胶囊（`Controls` 调参 + `Code` 源码按钮，高度 ≤ 40px，默认收起）。点击 `Controls` 弹出轻盈玻璃浮层（含唯一统一材质/主题切换、实时参数调节与点击触发式音效开关）；点击 `Code` 滑出极简源码抽屉，支持一键复制自包含的 React 19 + Tailwind CSS v4 TSX（零外部 CDN 链接）。

---

# 磁吸拖拽文件上传器组件

请严格按照下方规范构建该网站。将 `[VARIABLES]` 替换为你自己的内容值，其余结构与交互细节保持不变。

## 简介
构建 `[BRAND]` —— 一座博物馆级水准的独立原子 UI 组件工作室，专注呈现 `[COMPONENT_NAME]`：一款专为 `[ACCEPT_DOMAIN]` 场景打造的居中大比例磁吸拖拽文件上传器。工作台在首屏即刻呈现可直接操作的核心交互组件，置身于明快精致的建筑感舞台之上，四周仅配置极简的画布背景切换、预设主题、示例触发与可复制代码抽屉控件，杜绝一切多区块营销干扰。

- 目标受众：希望直接上手体验、压测并复制高质感磁吸文件拖拽区与分片传输状态机的前端工程师、UI 工程师、设计系统维护者与独立开发者。
- 核心目标：提供零门槛的实时交互沙盒，完整呈现悬停悬浮 3D 文件卡片扇形展开、真实本地文件选择与系统拖拽接收、带暂停/取消/重试恢复机制的分片上传进度模拟、浅色/深色/毛玻璃画布切换、四套卡片质感预设、Web Audio 触感反馈，以及可一键复制的 TSX、Tailwind CSS v4 与 shadcn 兼容源码。
- 视觉与文案气质：工业精密、通透明快、触感扎实且高度聚焦——宛如一座只为检验单个旗舰级交互输入原语而建的实体精工台。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT), react-dom (MIT), motion (MIT), lucide-react (ISC), @tailwindcss/vite (MIT), tailwindcss (MIT), @fontsource/outfit (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无任何外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false, minify: 'esbuild' }`，确保静态资源在任意子路径托管下稳定解析且不输出 source map。
  - 在 `src/main.tsx` 中导入自托管字体包 `@fontsource/outfit`（500、600、700、800）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/ibm-plex-mono`（400、500、600），并在 `src/index.css` 中使用 Tailwind CSS v4 `@theme` 映射 `--font-display`、`--font-sans` 与 `--font-mono`。
  - 将工程拆分为至少 18 个职责清晰的 TypeScript/TSX 模块：`src/types/uploader.ts`、`src/content/studioContent.ts`、`src/lib/chunkSimulator.ts`、`src/lib/fileValidation.ts`、`src/lib/soundEngine.ts`、`src/lib/codeGenerator.ts`、`src/hooks/useUploadQueue.ts`、`src/hooks/useMagneticTilt.ts`、`src/hooks/useReducedMotion.ts`、`src/components/icons/FileTypeArtwork.tsx`、`src/components/studio/TopBar.tsx`、`src/components/studio/StudioBackdrop.tsx`、`src/components/studio/ActionDock.tsx`、`src/components/studio/PresetBar.tsx`、`src/components/studio/CodeDrawer.tsx`、`src/components/uploader/MagneticDropzone.tsx`、`src/components/uploader/LevitatingCardFan.tsx`、`src/components/uploader/UploadQueueList.tsx` 与 `src/components/uploader/UploadQueueRow.tsx`。
  - 将所有默认标签、贴合 `[ACCEPT_DOMAIN]` 的示例上传队列预设、主题令牌与校验提示集中存放在 `src/content/studioContent.ts` 中，修改变量即可联动更新整个工作室。
  - 同时支持真实本地文件选取（`<input type='file' multiple>` 及 `dragenter`/`dragover`/`dragleave`/`drop` 原生事件，图片文件生成前端 Object URL 缩略图并在移除或卸载时干净回收）与一键合成示例文件注入。
  - 在 `src/lib/chunkSimulator.ts` 中实现纯前端分片传输状态机，支持 256 KB 分片、实时吞吐速率读数（MB/s）、分片计数（如 `24 / 58 chunks`）、暂停、继续、取消、弱网随机中断注入，以及从最近确认分片瞬间断点续传的 Retry 恢复机制。
  - 在 `src/lib/soundEngine.ts` 中通过 Web Audio API 纯代码合成克制的触感微音效（悬停轻点、磁吸锁定轻鸣、文件落入沉响、分片完成和弦、校验失败微震音），在用户首次手势后惰性初始化，并在顶栏提供静音/开启切换。
  - 全部交互控件均采用语义化 `<button>` 或带 `event.preventDefault()` 的 `href='#'`；严禁输出 `href='./'`、裸目录链接，或是在 HTML、CSS、源码文件及可复制代码字符串中出现任何外部 CDN 链接。
  - 确保在 390x844 移动端与 1440x900 桌面端零横向溢出、触控布局舒适、控制台零报错，并完整支持 `prefers-reduced-motion` 降级。

## 变量
- `[BRAND]` — 工作室品牌名（默认：「泊线工坊」）。显示在极简工作室顶栏与文档标题中的虚构设计工程品牌。
- `[COMPONENT_NAME]` — 导出组件名（默认：`MagneticDropzone`）。显示在顶栏芯片与可复制代码选项卡中的 PascalCase React 组件标识符。
- `[ACCEPT_DOMAIN]` — 支持文件领域描述（默认：「设计规范、RAW 原图与 3D 网格」）。展示于拖拽区副标题并决定默认示例文件命名的资产领域。
- `[PRIMARY_ACCENT]` — 主强调色 HEX 色值（默认：`#FF4F2B`）。用于磁吸拖拽光环、激活状态与高亮徽章的标志性高饱和强调色。
- `[CREDIT]` — 在页脚保留指向 https://vibefather.ai/t/interactive-file-dropzone-uploader 的精简 "Template by VibeFather" 链接（默认：保留；删除此行即可移除）

下方「页面与区块」中的示例文案按默认值编写。如果你替换了变量值，请保持相同的字数体量、语气与结构重写每一处标题、说明、标签与文案，同时保持布局、配色、字体与动效规范不变。
请将所有文案、资源路径与链接统一存放在单个内容文件（如 `src/content/studioContent.ts`）中并按区块索引，方便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/interactive-file-dropzone-uploader?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
