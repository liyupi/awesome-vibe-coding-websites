> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 动态五星评分与评价滚屏动效工作室

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、交互与技术细节保持不变。

## 简介
为 [BRAND] 打造的纯全视口 60fps 社会认同五星评分弹落与磨砂玻璃评价滚屏动效工作室。支持五颗多切面金属质感金星依次弹跳入场并伴随五声音阶 Web Audio 叮咚清音、精密滚筒计分器平滑锁定 [RATING_SCORE] / 5.0 与 [REVIEW_COUNT]、磨砂玻璃精选引语卡优雅浮现、底部无缝横向评价滚屏带持续流动、纯色/透明背景一键切换、本地无水印 60fps WebM 与 2x PNG 导出，以及实时参数化的 Web / HyperFrames / Remotion 代码导出。

- 受众：制作高转化率 60fps 社会认同短片、广告贴片与应用发布片头的增长营销师、SaaS 创始人、视频剪辑师与创意开发者。
- 目标：首屏即呈现占据 85%+ 视口、温暖通透、具备高转化质感的 60fps 五星评分爆发与磨砂玻璃评价滚屏舞台，支持实时编辑文案与分值，并一键导出透明通道 WebM、PNG 与生产级代码。
- 语气：温暖人文 SaaS、触感磨砂玻璃、温润金属光泽、从容克制且具信赖感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 Vite 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态资源相对路径可靠打包且不暴露 sourcemap。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500），并在绘制 Canvas 2D 字体前等待 `document.fonts.ready` 就绪。
  - 将所有默认文案、变量绑定（[BRAND]、[RATING_SCORE]、[REVIEW_COUNT]、[FEATURED_QUOTE]、[REVIEW_AUTHOR]、[AUTHOR_ROLE]）、滚动评价池、主题预设与代码导出模板统一集中在 `src/content.ts` 中。
  - 在 `src/engine/ratingRenderer.ts` 中实现确定性 60fps Canvas 2D 渲染器，导出 `renderAt(ctx, width, height, elapsedSec, state)`，采用带种子的 Mulberry32 伪随机数生成器驱动金色星芒（渲染循环内严禁调用 `Math.random()`）。
  - 在 `src/engine/exporter.ts` 中实现浏览器端导出能力：支持确定性 60fps WebM 录制（离屏画布 + `captureStream(60)` + `MediaRecorder`，优先 vp9 并回退 vp8）与 2x 高清 PNG 下载（开启透明背景模式时忠实保留 Alpha 透明通道）。
  - 在 `src/engine/chimeAudio.ts` 中实现上行五声音阶 Web Audio 钟琴泛音合成器：每颗金星落位瞬间奏响温润清脆的泛音叮咚，计分器锁定时奏响柔和和弦——严格在用户点击开关后初始化。
  - 在全局暴露 `window.__MOTION_STUDIO__`，提供 `renderAt(tNorm)`、`setPlaying(bool)` 与 `getState()` 方法，便于确定性拖拽预览与逐帧校验。

## 变量
- [BRAND] — 虚构产品或工作台名称（默认：「织叶协作」）。显示在磨砂认证徽标与代码导出头部的原创虚构产品名称
- [RATING_SCORE] — 5.0 满分制目标星级评分（默认：「4.9」）。范围 3.5 至 5.0 的小数评分，由滚筒计分器与第五颗星的精确比例填充同步呈现
- [REVIEW_COUNT] — 认证评价数量标注（默认：「2,840 条认证评价」）。紧邻总分显示的精炼数量标签（不含第三方平台名与公历日期）
- [FEATURED_QUOTE] — 磨砂玻璃主卡内的精选客户引语（默认：「上线第一周就把客户交付周期缩短了一半，每一步协作都从容有序。」）。显示在悬浮磨砂玻璃主卡中的 1–2 句有力评价
- [REVIEW_AUTHOR] — 虚构客户姓名（默认：「林舒瑶」）。搭配程序化单色字母头像勋章的虚构评价者姓名
- [AUTHOR_ROLE] — 评价者职位与虚构工作室（默认：「运营负责人 · 灰烬织物工作室」）。显示在客户姓名下方的简短职位与虚构机构名
- [CREDIT] — 在抽屉底栏保留精巧的 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/animated-star-rating-review-ticker-fx（默认：保留；删除本行即可移除）

以下「页面与区块」中的文案按默认值撰写。若你修改了变量值，请按相同字数、语气和结构重写所有标题、标签与画布文字；布局、配色、字体与动效保持不变。
所有文案、资源路径与链接统一存放在单个内容文件（如 `src/content.ts`）中并按区块索引，方便后续只改数据不碰组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/animated-star-rating-review-ticker-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
