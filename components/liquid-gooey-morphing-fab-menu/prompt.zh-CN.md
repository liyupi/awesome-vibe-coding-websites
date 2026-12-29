> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 液态粘连变形悬浮按钮菜单

严格按照以下规范构建此页面。将 [VARIABLES] 替换为你的自有值，其余所有设计、布局、动效与工程约束保持原样。

## 简介
为 [BRAND] 构建一个独立、零多余外框（zero-chrome）的液态粘连变形悬浮按钮（FAB）菜单 UI 组件，居中呈现在纯浅色工作室画布（#F7F8FA）之上。通过精细校准的内联 SVG `feGaussianBlur` + `feColorMatrix` 液态融合滤镜物理，并搭配像素级同步的无滤镜高清图标层，点击高对比墨黑中心主球（#0F172A）即可带着弹簧过冲将黏稠的电光钴蓝液滴（#2563EB）丝滑分裂为 4 个情境快捷操作（[ACTION_ONE]、[ACTION_TWO]、[ACTION_THREE]、[ACTION_FOUR]），呈现极具张力的液态弯月桥接、悬停提示气泡、实时径向/弧形/线性形态切换器，以及右下角紧凑悬浮「控制」与「代码」胶囊。

- 目标受众：寻求开箱即用、图标锐利且弹簧物理顺滑的 SVG 液态粘连悬浮菜单的设计工程师、创意前端开发者、交互设计师及应用构建者。
- 核心目标：在纯净零外框工作室舞台上以标志性液态绽放展开态呈现展馆级 SVG 融球悬浮操作菜单，支持实时阵型变形、触觉化操作反馈、物理参数微调与一键复制 TSX 源码。
- 视觉气质：触觉工作室雕塑——锋锐清澈的光学图标覆于黏稠流体物理之上，在纯白浅灰底面上形成墨黑与电光钴蓝的高反差张力。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保 `dist/` 可从任意子路径作为静态文件正常运行。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/plus-jakarta-sans`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 将全部 4 个快捷操作定义（标签、键盘快捷键、反馈文案与提示元数据）及阵型几何预设集中存放在 `src/content.ts` 中，替换 [BRAND] 与 [ACTION_ONE]–[ACTION_FOUR] 时可同步更新所有界面文案。
  - 在 `src/components/LiquidGooeyMenu.tsx` 中采用双层架构实现可复用独立组件：底层为 SVG 滤镜液态主体层（`feGaussianBlur` + `feColorMatrix` Alpha 阈值对比度 + `feComposite`），由 60fps `requestAnimationFrame` 弹簧物理循环驱动；上层为像素级精准对齐的无滤镜交互按钮与高清 Lucide 图标层。
  - 在 `src/audio.ts` 中纯用 Web Audio API 合成温润的水滴气泡声与轻柔弹簧触发音（仅在首次用户交互后启动，可在控制面板开关）。
  - 在 `src/codeSnippet.ts` 中提供干净可复制的独立 `LiquidGooeyMenu.tsx` 源码字符串，供右下角代码抽屉展示与复制。

## 变量
- [BRAND] — 虚构组件工坊名称（默认值：「素笺流体」）。显示在 HTML `<title>` 与代码弹窗头部注释中。
- [ACTION_ONE] — 第一项快捷操作标签（默认值：「新建笔记」）。第一枚卫星液滴的提示气泡与状态胶囊文案。
- [ACTION_TWO] — 第二项快捷操作标签（默认值：「语音片段」）。第二枚卫星液滴的提示气泡与录音状态文案。
- [ACTION_THREE] — 第三项快捷操作标签（默认值：「分享链接」）。第三枚卫星液滴的提示气泡与复制确认文案。
- [ACTION_FOUR] — 第四项快捷操作标签（默认值：「主题模式」）。用于切换纯浅色与暗夜工作室舞台的第四枚液滴标签。
- [CREDIT] — 在页脚/角标保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/liquid-gooey-morphing-fab-menu（默认：保留；删除本行即可移除）

以下「页面与区块」中的文案按默认值撰写。若你的变量值不同，请按相同长度、语气与结构重写每一条标签、提示语与状态反馈；布局、配色、字体与动效保持与规范一致。
请将全部文案、路径与链接集中保存在单一内容文件（如 `src/content.ts`）中并按区块分键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/liquid-gooey-morphing-fab-menu?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
