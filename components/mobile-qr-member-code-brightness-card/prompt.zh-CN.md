> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端会员二维码与亮屏翻转卡

请严格按照下方规范构建本页面。将方括号中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、交互与动效全部保持一致。

## 简介
这是一个纯零干扰（zero-chrome）工作室展台页面，在深黑曜石画布（#0A0B0F）中央独立呈现一张移动端 VIP 会员二维码与一维条形码亮屏扫码卡组件。卡片具备真实物理质感的 3D Y 轴翻转交互，可在带 30 秒环形倒计时的动态确定性二维码矩阵面与高对比度一维条形码面之间切换；内置模拟扫码亮屏增亮模式（带动感光学光晕与舞台暗化）、可切换的编辑感金属会员等级、随指针微倾的镜面高光、可选的 Web Audio 触感音效，以及固定在右下角（fixed bottom-4 right-4）的可折叠紧凑控制面板与可复制 React/TSX 代码抽屉。

- 目标受众：需要在 Web 应用或移动端产品中集成高质感会员码、贵宾厅核销或扫码通行证界面的设计工程师、移动端产品设计师与前端开发者。
- 核心目标：交付一枚博物馆级工艺、开箱即用的独立移动端扫码通行卡组件，兼顾真实的重量触感、光学扫码可读性与便捷的源码查阅复制体验。
- 品牌语气：静谧克制的编辑感奢华、精密光学仪器般的准确性、细腻触感且零视觉杂音。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出纯静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 项目配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/` 可在任意子路径下直接作为静态资源运行。
  - 在 `src/main.tsx` 中直接导入 `@fontsource/instrument-serif/400.css`、`@fontsource/plus-jakarta-sans`（400/500/600/700）与 `@fontsource/jetbrains-mono`（400/500/600），杜绝任何远程字体请求。
  - 将所有可编辑默认文案、等级配色预设与可复制组件源码字符串集中存放在 `src/content.ts`；将可复用通行卡组件独立封装在 `src/components/MemberPassCard.tsx`，确定性二维码与 Code-128 条形码 SVG 生成器放在 `src/lib/codeGen.ts`，Web Audio 合成音效模块放在 `src/lib/sound.ts`。
  - 在 `src/index.css` 中定义 3D 透视辅助类（`.preserve-3d`、`.backface-hidden`、`.rotate-y-180`）与柔和的扫码光束/光学光晕关键帧，并完整包裹 `@media (prefers-reduced-motion: reduce)` 降级规则。

## 变量
- [BRAND] — 俱乐部或礼遇空间品牌名（默认：「朔光雅集」）。虚构的会员俱乐部、贵宾厅、影院或设计沙龙名称，以编辑感衬线体展示在卡片顶部。
- [MEMBER_NAME] — 持卡人姓名（默认：「林栖岚」）。展示在会员卡底部的虚构会员姓名。
- [TIER_LABEL] — 当前会员等级徽章（默认：「曜石密钥」）。展示在金属质感徽章中的简短等级名称。
- [MEMBER_CODE] — 固定会员序列号（默认：「SA-8490-2741」）。用于生成一维条形码，并与 30 秒动态盐值组合派生刷新二维码矩阵。
- [POINTS_BALANCE] — 积分或贵宾礼遇余额（默认：「4,820 积分」）。与权益标签并排显示的精简等宽数值。
- [CREDIT] — 在控制抽屉底部保留一行小号「Template by VibeFather」署名链接指向 https://vibefather.ai/t/mobile-qr-member-code-brightness-card（默认：保留；删除此行可移除）。

下方「页面与区块」中的示例文案均基于默认值撰写。若你的变量值不同，请按同等篇幅、语气与结构重写全部标题、标签与信息；布局、配色、字体与动效保持原规范不变。
请将所有文案、路径与链接集中维护在一个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续只改数据即可完成替换，无需改动组件结构。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-qr-member-code-brightness-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
