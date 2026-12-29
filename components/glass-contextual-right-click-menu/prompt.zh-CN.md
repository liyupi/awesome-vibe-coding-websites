> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 液态玻璃右键上下文菜单

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中悬浮于均匀纯色午夜黑曜石画布（#090B10）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央在首屏加载时即以展开态优雅居中呈现一枚锐利通透的折射玻璃上下文菜单，并支持在画布任意位置点击右键以弹簧物理动效即时重生定位（自动钳制在视口安全边界内）。菜单拥有极细 1px 菲涅耳镜面高光玻璃边、带等宽快捷键标识（`⌘C`、`⌘D`、`⇧⌘E`、`⌘L`、`⌫`）的分组操作项、支持悬停与点击展开的嵌套折射玻璃二级菜单（「[SUBMENU_LABEL] →」，含 PNG、SVG、JSON 导出选项）、6 枚宝石色调色彩标签圆点选择行、绯红高亮的危险操作行，以及清脆的手势解锁 Web Audio 悬停与点击音效。静音开关、Controls 参数弹层与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 打造精致暗黑折射玻璃右键菜单与多级浮层交互的设计工程师、创意工具开发者与前端团队。
- 核心目标：在午夜黑曜石舞台中央开箱即现一枚博物馆级半透明玻璃右键菜单，让菲涅耳镜面高光边、弹簧右键重生、快捷键、悬停嵌套导出子菜单、色彩标签圆点、危险操作高亮与清脆光学点击音自然顺手。
- 整体调性：极致锐利午夜玻璃、通透镜面极简主义、桌面仪表精密感与轻盈弹簧动能工艺。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/plus-jakarta-sans`（500, 600, 700）、`@fontsource/inter`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500, 600）；零外部 CDN 链接。
  - 采用清晰模块化目录：`src/content.ts`、`src/types/menu.ts`、`src/lib/glassAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/GlassSubmenu.tsx`、`src/components/GlassContextMenu.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台画布严格保持纯均匀实色 `#090B10`，严禁出现覆盖视口边缘的大面积径向渐变、漫反射光斑或暗角！所有折射玻璃高光、菲涅耳边光与色彩标签微晕均严格收敛在主菜单与子菜单外壳之内。
  - 首屏加载时即保持展开并优雅居中呈现（绝不隐藏等待首次右键！），桌面端宽 280px，390×844 手机端自适应零水平溢出。
  - 在全视口 `#090B10` 舞台上监听 `onContextMenu`：任意位置右键拦截系统原生菜单，并在指针坐标处以清脆弹簧弹出动效与递增重生 key 重新展开玻璃菜单（视口边缘严格保留 16px 安全钳制边距）。若用户左键点击空白舞台收起菜单，则居中浮现一枚静谧半透明提示胶囊（「画布任意处右键打开 · 点击居中重置」），确保舞台始终易于探索。
  - 用极细 `#273046` 分隔线组织精炼操作分组：顶部紧凑目标栏展示当前色彩标签圆点、「[TARGET_OBJECT]」与操作触发时的瞬时内联反馈徽章；第一组：「复制元素」（`⌘C`）、「复制图层」（`⌘D`）、「复制样式变量」（`⌥⌘C`）；第二组：支持悬停与点击的「[SUBMENU_LABEL]」行（`⇧⌘E` + `ChevronRight`）与「锁定位置」（`⌘L`，切换实时锁定勾选角标）；第三组：「[TAG_ROW_LABEL]」6 枚宝石色圆点交互选择行（天蓝 `#60A5FA`、紫罗兰 `#A78BFA`、翡翠 `#34D399`、琥珀 `#FBBF24`、玫瑰 `#FB7185`、珍珠白 `#E2E8F0`）配弹性选中光环；第四组：绯红高亮危险操作「[DESTRUCTIVE_LABEL]」（`⌫`），点击后在内联反馈中提供安全撤销按钮。
  - 在 `src/components/GlassSubmenu.tsx` 中构建同质感折射玻璃悬浮二级菜单：悬停、点击或在「[SUBMENU_LABEL]」行按 `ArrowRight` 即可丝滑展开，配宽容悬停桥接区防止指针移入时误关闭。内置 3 项精致导出操作：「PNG · 2x Retina」（Image 图标）、「SVG · 矢量原稿」（FileCode2 图标）与「JSON · 设计变量」（Braces 图标）。桌面端靠近右边缘重生时自动向左侧翻转展开，窄屏手机端（`<640px`）则在主菜单内部平滑展开子列表以确保 390px 零水平溢出。
  - 支持完整键盘导航（`ArrowUp`/`ArrowDown` 遍历菜单项、`ArrowRight`/`ArrowLeft` 开关子菜单、`Enter`/`Space` 执行，并实时响应 `⌘C`/`Ctrl+C`、`⌘D`/`Ctrl+D`、`⇧⌘E`/`Ctrl+Shift+E` 快捷键触发内联反馈徽章）。
  - 在 `src/lib/glassAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次交互解锁）：悬停或键盘切换菜单项时触发细腻清澈的玻璃微滴答（节流 ≥45ms），打开子菜单或触发导出时发出清脆高音玻璃轻鸣，右键弹簧重生时触发轻快双拍弹出音，点击危险操作时发出低沉克制的警示阻尼音。
  - 确保 `GlassContextMenu.tsx` 与 `GlassSubmenu.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉一键复制导出干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构创意设计工具名（默认：「暮光工坊」）。展示于页面标题与导出 TSX 文件头的虚构设计软件品牌名。
- [TARGET_OBJECT] — 选中图层上下文标识（默认：「首屏画框 · 玻璃卡片」）。显示在右键菜单顶栏中标识当前目标元素的紧凑标签。
- [SUBMENU_LABEL] — 嵌套二级菜单触发项文案（默认：「导出为」）。支持悬停展开 PNG/SVG/JSON 二级玻璃菜单的操作行文案。
- [TAG_ROW_LABEL] — 色彩标签选择行文案（默认：「色彩标签」）。位于 6 枚宝石色调圆点旁的紧凑分组标签。
- [DESTRUCTIVE_LABEL] — 危险操作项文案（默认：「删除图层」）。位于底部分组并带有绯红高亮反馈的危险操作按钮文案。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/glass-contextual-right-click-menu（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/glass-contextual-right-click-menu?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
