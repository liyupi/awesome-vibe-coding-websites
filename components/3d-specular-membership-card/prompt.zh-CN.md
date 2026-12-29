> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

## 纯净极简单品展示舞台（最高优先级视觉与架构规范）
- **全屏极简纯色画布**：首屏加载时（桌面端 1440×900 与移动端 390×844）铺满 100dvh 的纯粹极黑画布（#040507），让 3D 光学折射金属会员卡成为整个画面的唯一视觉主角。
- **零干扰居中主角（杜绝工具台杂讯）**：画面正中央只放大陈列**这一个可交互原子组件本体**（占画面视觉重心 55%～68%，四周留足高级呼吸留白）。首屏**不要**放通栏顶部导航条，**不要**铺开多排预设与滑块控制面板，**不要**展开底部代码条，**绝对不要**出现任何页脚或 "Template by VibeFather" 字样。
- **角落极简折叠胶囊**：仅在右下角放置一枚克制轻盈的半透明悬浮胶囊（`Controls` 调参 + `Code` 源码按钮，高度 ≤ 40px，默认收起）。点击 `Controls` 弹出轻盈玻璃浮层（含唯一统一材质/主题切换、实时参数调节与点击触发式音效开关）；点击 `Code` 滑出极简源码抽屉，支持一键复制自包含的 React 19 + Tailwind CSS v4 TSX（零外部 CDN 链接）。

---

# 3D 镜面折射会员卡

严格按照以下规范构建本网站。将文中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局与交互规范保持不变。

## 简介
这是一个面向 [BRAND] 的博物馆级独立原子 UI 组件工作台，核心聚焦于一张大尺寸、首屏即可直接把玩的 3D 光学玻璃与拉丝金属会员卡，具备弹簧阻尼光标倾斜、棱镜全息镭射光泽、180 度翻转至背面动画、实时背景与材质定制面板、Web Audio 合成机械触感音效，以及可一键复制 React TSX、Tailwind v4 与 shadcn 代码的上滑代码抽屉。

- 目标受众：需要开箱即用的触感 3D 会员卡或数字凭证组件的前端工程师、设计工程师与产品设计师。
- 核心目标：让访客在首屏第一时间把玩 3D 卡片物理动效，在浅色、深色与渐变三种工作室背景下对比四种光学与金属材质预设，实时调节组件 Props，并一键复制可直接投入生产的 TSX 与 Tailwind 代码。
- 整体气质：精密光学硬件工作室质感——利落、有触感、克制纯粹、画廊级呈现。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、motion (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)、tailwindcss (MIT)、@tailwindcss/vite (MIT)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'`、`@vitejs/plugin-react`、`@tailwindcss/vite`，以及 `build: { sourcemap: false, minify: 'esbuild' }`。
  - 直接在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（字重 500、600、700）、`@fontsource/dm-sans`（字重 400、500、600）和 `@fontsource/jetbrains-mono`（字重 400、500、600），确保全部字体本地打包自托管。
  - 在 `src/index.css` 中声明 Tailwind CSS v4 的 `@import 'tailwindcss';` 与 `@theme` 字体家族、镜面镭射关键帧、3D `preserve-3d` / `backface-hidden` 工具类以及 `prefers-reduced-motion` 降级规则。
  - 将工程清晰拆分为至少 16 个模块化 TypeScript 文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/card.ts`、`src/data/presets.ts`、`src/lib/audio.ts`、`src/lib/springPhysics.ts`、`src/lib/codeGenerator.ts`、`src/lib/syntaxHighlight.ts`、`src/hooks/useCardPhysics.ts`、`src/hooks/useReducedMotion.ts`、`src/components/StudioHeader.tsx`、`src/components/StudioBackdrop.tsx`、`src/components/SpecularCard.tsx`、`src/components/CardFrontFace.tsx`、`src/components/CardBackFace.tsx`、`src/components/CardEmblemSvg.tsx`、`src/components/CardControlDock.tsx`、`src/components/CustomSlider.tsx` 与 `src/components/CodeExportDrawer.tsx`。
  - 将全部可替换的品牌文案、卡片默认信息、预设标签与无日期凭证元数据集中存放在 `src/content.ts`，修改变量即可无损更新整个工作台。

## 变量
- [BRAND] — 工作室或俱乐部品牌名（默认：「子午光学社」）。蚀刻在卡片上的简洁虚构机构或社群名称。
- [STUDIO_TITLE] — 组件工作台顶栏标题（默认：「镜面卡片工作台」）。显示在极简顶部工作台栏的简短标题。
- [MEMBER_NAME] — 默认持卡人姓名（默认：「林知微」）。压印在卡片正面的虚构会员姓名。
- [TIER_LABEL] — 会员等级徽章（默认：「创始密钥」）。印制在镭射胶囊内的 2–4 字权限等级。
- [PASS_CODE] — 凭证序列编号（默认：`MRD-8420-K9X`）。字母数字组合的非支付通行标识（绝不使用 16 位银行卡号或日期）。
- [CREDIT] — 在页脚保留一个低调的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-specular-membership-card（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你替换了变量值，请同步按同等篇幅、语气和结构改写所有标题、文案、标签与视觉内容；布局、色彩、排版与动效规范保持不变。
请将所有文案、素材路径与链接集中在单一内容文件（如 `src/content.ts`）中并按区块索引，方便日后无需改动组件代码即可直接换皮。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/3d-specular-membership-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
