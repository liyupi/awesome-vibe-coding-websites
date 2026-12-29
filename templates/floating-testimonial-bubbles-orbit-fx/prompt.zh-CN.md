> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 悬浮好评气泡环绕动效

请严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的内容值，其余部分保持不变。

## 简介
一款纯工作室舞台呈现的 60fps 磨砂日光 3D 悬浮用户口碑气泡环绕动效工作台：四张半透明磨砂玻璃好评对话卡片沿柔和的轨道景深弧线汇聚在中央发光品牌徽章周围，伴随轻盈的视差上下漂浮与依次轮转的高亮光环，触发纯 Web Audio 合成的清透玻璃风铃音效，支持透明/纯色背景切换、本地无水印 60fps WebM 与 2x PNG 导出，以及 Web / HyperFrames / Remotion 代码片段导出。

- 目标受众：SaaS 创始人、App 增长营销人员、产品设计师与动效创作者，用于为产品发布预告片与宣传短片打造高质感用户口碑展示段落。
- 目标：在占据 85%+ 视口面积的舞台上呈现轻盈通透、高 DPI 确定性的 60fps 悬浮好评气泡环绕画布，支持 4 条评价与品牌徽章实时编辑、逐帧拖拽预览、原生透明通道 WebM/PNG 导出、390px 移动端零裁切且零外部请求。
- 视觉调性：磨砂日光光学玻璃叠加柔和色调表现力——清透半透明气泡表面、淡雅柔光氛围晕染、精致景深轨道弧线以及轻盈失重般的浮动节奏。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中配置 base: './' 与 build.sourcemap: false，确保静态相对路径正常解析且不输出任何 source map。
  - 在 src/main.tsx 本地引入 @fontsource/plus-jakarta-sans（字重 500、600、700）、@fontsource/inter（字重 400、500、600）与 @fontsource/jetbrains-mono（字重 500、600），并等待 document.fonts.ready 就绪后再绘制首帧画布。
  - 将默认品牌名、评分徽章文案、全部 4 条可编辑好评语录 + 评价人姓名 + 职位标签 + 色调圆点色块、精选主色预设、背景预设及画幅比例统一集中在 src/content.ts 中。
  - 在 src/engine/renderReviewOrbitFx.ts 中构建带由远及近深度排序的确定性 HTML5 Canvas 2D 2.5D/3D 景深渲染引擎，暴露 renderAt(ctx, width, height, tSeconds, config)，保证 60fps 实时播放、时间轴拖拽、2x PNG 快照与 60fps WebM MediaRecorder 导出逐帧像素完全一致。
  - 在 src/engine/sound.ts 中通过 Web Audio API 合成轻盈清脆的玻璃马林巴风铃与柔和气泡弹出谐音，严格在用户首次交互后解锁音频。
  - 在 src/engine/codeExport.ts 中构建与当前参数实时同步的 Web (Canvas/JS)、HyperFrames 与 Remotion (TSX) 代码片段生成器。

## 变量
- [BRAND] — 中央品牌徽章名称（默认：「汐语纪要」）。展示于中央磨砂玻璃品牌徽章内的虚构产品名。
- [RATING_BADGE] — 中央口碑评分芯片（默认：「4.9 ★ · 2,400+ 团队」）。显示在中央徽章内的简洁评分与团队数胶囊（严禁含日期或年份）。
- [QUOTE_1] — 好评气泡 1 语录（默认：「每周例会纪要从一小时缩短到两分钟。」）。展示在悬浮对话气泡 1 中的精炼用户称赞文案。
- [QUOTE_2] — 好评气泡 2 语录（默认：「每条待办都清晰归类、自动标注，拿来即用。」）。展示在悬浮对话气泡 2 中的精炼用户称赞文案。
- [QUOTE_3] — 好评气泡 3 语录（默认：「设计团队每天早晨打开最舒心的一款工具。」）。展示在悬浮对话气泡 3 中的精炼用户称赞文案。
- [ACCENT_COLOR] — 主色调强调色 HEX（默认：「#3B82F6」）。用于中央品牌徽章光环、当前高亮对话气泡描边光晕与轨道脉冲流光的主色调。
- [CREDIT] — 在抽屉页脚保留小字号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/floating-testimonial-bubbles-orbit-fx（默认：yes；删除此行即可移除）

以下「页面与区块」中的示例文案按默认值撰写。若你的变量值不同，请按同等长度、语气与结构重写所有标题、段落、标签与画面文字；布局、配色、字体与动效规范保持不变。
将全部文案、素材路径与链接按区块键名集中保存在单一内容文件中（例如 `src/content.ts`），便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/floating-testimonial-bubbles-orbit-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
