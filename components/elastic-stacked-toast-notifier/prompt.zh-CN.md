> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

## 纯净极简单品展示舞台（最高优先级视觉与架构规范）
- **全屏极简纯色画布**：首屏加载时（桌面端 1440×900 与移动端 390×844）铺满 100dvh 的纯粹极白摄影棚画布（#FFFFFF），正中央聚焦展示弹性堆叠消息通知卡组。
- **零干扰居中主角（杜绝工具台杂讯）**：画面正中央只放大陈列**这一个可交互原子组件本体**（占画面视觉重心 55%～68%，四周留足高级呼吸留白）。首屏**不要**放通栏顶部导航条，**不要**铺开多排预设与滑块控制面板，**不要**展开底部代码条，**绝对不要**出现任何页脚或 "Template by VibeFather" 字样。
- **角落极简折叠胶囊**：仅在右下角放置一枚克制轻盈的半透明悬浮胶囊（`Controls` 调参 + `Code` 源码按钮，高度 ≤ 40px，默认收起）。点击 `Controls` 弹出轻盈玻璃浮层（含唯一统一材质/主题切换、实时参数调节与点击触发式音效开关）；点击 `Code` 滑出极简源码抽屉，支持一键复制自包含的 React 19 + Tailwind CSS v4 TSX（零外部 CDN 链接）。

---

# 弹性 3D 堆叠吐司通知组件

请严格按照下方规范构建该网站。将 `[VARIABLES]` 替换为你自己的内容值，其余结构与交互细节保持不变。

## 简介
构建 `[BRAND]` —— 一座博物馆级水准的独立原子 UI 组件工作室，完整展示 `[COMPONENT_NAME]`：一款专为 `[APP_DOMAIN]` 场景打造、居中大比例呈现的可交互 3D 堆叠吐司通知控制器。页面在首屏即刻呈现可直接把玩的实时组件舞台，周围仅保留极简的背景切换、风格预设、事件触发器与可复制代码抽屉控制栏，杜绝任何冗长的多区块营销文案。

- 目标受众：希望检视、压测并一键复制生产级触感通知动效的前端工程师、设计工程师、产品设计师与独立开发者。
- 核心目标：让访问者首屏即可体验 3D 景深堆叠吐司动效（悬停扇形展开、弹簧物理拖拽关闭、异步 Promise 状态形变、带倒计时的撤销操作与克制的 Web Audio 触感音效），实时切换深色/浅色/毛玻璃三大画布背景与四套卡片质感主题，并一键复制干净的 TSX、Tailwind CSS v4 与 shadcn 兼容源码。
- 视觉与文案气质：建筑感、触感细腻、锋利克制——犹如一座只为打磨单个交互式 UI 原语而生的瑞士精密仪器工作台。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT), react-dom (MIT), motion (MIT), lucide-react (ISC), @tailwindcss/vite (MIT), tailwindcss (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无任何外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, minify: 'esbuild' }`，确保静态资源在任意子路径下正确解析且不输出 source map。
  - 在 `src/main.tsx` 中引入自托管字体包 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/dm-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600），并在 `src/index.css` 中通过 Tailwind CSS v4 `@theme` 定义 `--font-display`、`--font-sans` 与 `--font-mono`。
  - 将工程拆分为至少 16 个职责清晰的 TypeScript/TSX 模块：`src/types/toast.ts`、`src/content/studioContent.ts`、`src/lib/springPhysics.ts`、`src/lib/soundEngine.ts`、`src/lib/codeGenerator.ts`、`src/hooks/useToastStore.ts`、`src/hooks/useReducedMotion.ts`、`src/hooks/useKeyboardShortcuts.ts`、`src/components/icons/StudioIcons.tsx`、`src/components/studio/TopBar.tsx`、`src/components/studio/StageBackdrop.tsx`、`src/components/studio/TriggerDock.tsx`、`src/components/studio/PresetControls.tsx`、`src/components/studio/CodeDrawer.tsx`、`src/components/toast/ElasticToastStack.tsx`、`src/components/toast/ElasticToastItem.tsx` 与 `src/components/toast/ToastStatusVisual.tsx`。
  - 将全部默认文案、面向 `[APP_DOMAIN]` 的示例通知场景、预设标签与品牌元数据集中维护在 `src/content/studioContent.ts` 中，替换变量即可联动更新整座工作室。
  - 实现真实阻尼弹簧物理参数（刚度/阻尼预设：干脆 Snappy 420/32、Q 弹 Bouncy 310/18、顺滑 Silky 210/26），以及基于 Pointer Events 的水平与垂直方向拖拽关闭物理机制，具备速度阈值判定、橡皮筋阻尼阻力与弹性回弹复位。
  - 在 `src/lib/soundEngine.ts` 中纯代码通过浏览器 Web Audio API 合成所有界面微音效（悬停轻嗒、吐司弹出、拖拽关闭轻拂、Promise 完成和弦、错误低频脉冲、撤销点击音），仅在用户首次手势后激活音频上下文，并在顶栏提供醒目的静音/开启切换。
  - 所有交互导航控件均使用语义化 `<button>` 或带 `event.preventDefault()` 的 `href='#'`；严禁使用 `href='./'` 或裸目录链接，严禁在 HTML、CSS、TypeScript 或代码抽屉生成的可复制代码字符串中出现任何外部 CDN 链接。
  - 确保在 390x844 移动端与 1440x900 桌面端零横向溢出、触控手感利落、控制台零报错，并完整支持 `prefers-reduced-motion` 降级。

## 变量
- `[BRAND]` — 工作室品牌名（默认：「动序工坊」）。显示于极简顶栏与页面标题的虚构设计工程工作室名称。
- `[COMPONENT_NAME]` — 导出组件名（默认：`ElasticStackToast`）。显示于顶栏徽章与可复制 TSX / shadcn 代码片段中的 PascalCase React 组件标识符。
- `[APP_DOMAIN]` — 通知业务场景域（默认：「构建流水线与资产同步」）。用于生成真实示例吐司标题、性能指标与撤销操作文案的产品工作流领域。
- `[PRIMARY_ACCENT]` — 主强调色 HEX 色值（默认：`#5B5BFF`）。用于焦点外环、激活态胶囊按钮、异步 Promise 加载环与舞台聚光的标志性高饱和强调色。
- `[CREDIT]` — 在页脚保留指向 https://vibefather.ai/t/elastic-stacked-toast-notifier 的精简 "Template by VibeFather" 链接（默认：保留；删除此行即可移除）

下方「页面与区块」中的示例文案按默认值编写。如果你替换了变量值，请保持相同的字数体量、语气与信息结构重写每一处标题、说明、标签与文案，同时保持布局、配色、字体与动效规范不变。
请将所有文案、资源路径与链接统一存放在单个内容文件（如 `src/content/studioContent.ts`）中并按区块索引，方便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/elastic-stacked-toast-notifier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
