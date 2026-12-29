> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 弹簧径向快捷操作轮盘

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色深黑曜石画布（#070910）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚发光圆形「+」悬浮快捷操作轮盘，并在首次加载时即优雅盛放展开（同时支持以真实弹簧回弹物理动效随时收合与再绽放）：沿一道利落的同心轨道环径向排布 6 枚半透明磨砂玻璃工具按钮（「Frame」「Vector」「Type」「Shader」「Audio」「Export」），具备指针悬停弹性聚焦放大效果、上方悬浮玻璃动作标签胶囊与快捷键提示，并伴随轻柔手势解锁的泛音绽放 Web Audio 音效。音频静音开关、Controls 参数弹层（弹簧弹性预设、轨道微标签开关、切换绽放/收合）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 打造富有表现力的空间菜单与悬浮快捷操作轮盘的设计工程师、创意工具构建者与产品团队。
- 核心目标：在纯粹的 `#070910` 深黑曜石舞台中央呈现一枚通透发光玻璃径向快捷轮盘，开屏即展现标志性的六瓣盛放星环，对指针悬停与点击作出弹簧弹性放大与泛音回响反馈，并可通过中心发光圆钮顺滑收合与绽放。
- 整体调性：灵动发光玻璃质感、弹性物理回弹、利落空间极简与细腻音频工艺。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/space-grotesk`（500, 600, 700）、`@fontsource/inter`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500, 600）；零外部 CDN 链接。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/dial.ts`、`src/lib/harmonicAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/RadialSpeedDial.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台画布严格保持纯均匀实色 `#070910`，严禁出现覆盖视口边缘的大面积径向渐变、触边背景网格或暗角边界！所有发光微晕严格约束在居中径向组件内部（直径 ≤440px）。
  - 关键默认状态：首次加载时径向快捷轮盘必须默认处于盛放展开态（`isOpen = true`），让访客一眼即见同心环上完整的六瓣发光玻璃工具阵列；点击中心圆形触发钮时 6 枚工具瓣以弹簧吸附物理动效顺滑收回中心（中心图标在收合 `+` 与展开 `×` 之间丝滑旋转），再次点击则弹性绽放。
  - 在 `src/content.ts` 中自正上方（-90°）起每隔 60° 顺时针精确定义 6 枚径向工具按钮：(1)「Frame」（快捷键 `F`，天青光晕 `#38BDF8`，提示「响应式画板布局」）、(2)「Vector」（快捷键 `V`，柔紫光晕 `#A78BFA`，提示「精密贝塞尔路径」）、(3)「Type」（快捷键 `T`，暖琥珀 `#FBBF24`，提示「光学展示排版」）、(4)「Shader」（快捷键 `S`，珊瑚玫 `#FB7185`，提示「程序化 GLSL 表面」）、(5)「Audio」（快捷键 `A`，薄荷翡翠 `#34D399`，提示「合成触感音效」）、(6)「Export」（快捷键 `E`，电钴蓝 `#60A5FA`，提示「纯净生产构建导出」）。默认激活工具为「[DEFAULT_TOOL]」（「Frame」）。
  - 在 6 枚工具瓣后方居中绘制精密内联 SVG 同心引导环（与按钮轨道同半径的主虚线/极细轨道圆、12 道精致刻度线、柔和内晕环，以及随当前悬停或选中工具平滑旋转并染上对应强调色的定向扇形高光弧）。
  - 为 6 枚半透明磨砂玻璃圆形按钮（直径 56px–60px，`bg-[#121827]/85 backdrop-blur-xl border border-white/15` 搭配内边缘高光）实现指针悬停弹性聚焦放大：悬停或聚焦时以弹簧缓动放大至 `scale(1.18)` 并沿自身径向矢量外移 `+8px` 点亮彩色边框微光，同时相邻未悬停按钮轻柔退让至 `scale(0.95)` 形成真实物理层次。
  - 在径向轮盘正上方（位于紧凑居中组件轮廓内，高约 36px–40px）悬浮一枚半透明磨砂玻璃动作标签胶囊，实时展示当前悬停或选中工具的色点、清晰工具名（如「Frame」）、简短动作说明（「响应式画板布局」）与等宽快捷键徽章（`F`），切换悬停或点击时平滑交叉淡入淡出，收合态则显示「点击 + 展开径向工具」。
  - 完整支持键盘无障碍操作：点击或在中心 `+` 钮上按 Space/Enter 切换绽放/收合；按 Escape 收合；按 F/V/T/S/A/E 或方向键直接聚焦/切换对应工具。
  - 在 `src/lib/harmonicAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次交互手势解锁）：绽放时播放清澈上行五声音阶玻璃琶音（C5-E5-G5-B5），收合时播放柔和下行滤波正弦回落音，悬停 6 枚工具瓣按五声音阶触发对应音高的清脆玻璃轻响，点击选中播放温润晶莹的确认泛音。
  - 确保 `RadialSpeedDial.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉一键复制导出干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构创意工具品牌（默认：「流光画布」）。用于页面标题与导出 TSX 文件头的虚构创意软件名称。
- [STUDIO_MODE] — 紧凑径向中枢眉标（默认：「STUDIO DIAL」）。静息时展示在悬浮标签内的简洁大写微标。
- [DEFAULT_TOOL] — 默认激活径向工具（默认：「Frame」）。6 枚径向工具中的初始高亮项（Frame、Vector、Type、Shader、Audio、Export）。
- [PRIMARY_ACCENT] — 中心触发圆钮光晕名称（默认：「天青极光」）。用于描述中心圆形「+」触发按钮发光环的视觉名称。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/spring-radial-action-speed-dial（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/spring-radial-action-speed-dial?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
