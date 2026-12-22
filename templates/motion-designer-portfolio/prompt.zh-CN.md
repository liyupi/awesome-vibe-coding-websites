> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 动态设计师作品集

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为一位虚构动态设计师构建真正「动起来」的作品集网站。核心包含：由代码实时绘制的首屏动态作品集锦（20 秒动态图形与字体秀，支持播放/暂停与声音开关）、悬停即循环播放缩略图的作品网格、支持逐帧拆解的案例详情页（含时间轴拖拽条、缓动曲线测试卡与分镜帧）、服务与报价区块、工具栏以及联系表单。每一处动画在减少动态效果模式下均优雅回退为静态封面帧。配色采用炭黑、酸性黄与电光紫，搭配极具力量感的无衬线标题字体。

- 目标受众：需要招募动态设计师的创意总监、产品团队与设计节策展人，以及希望用作品集本身展现节奏掌控力的设计师。
- 核心目标：在头二十秒内让访客确信这位设计师深谙动态语言，随后顺理成章地引导至案例拆解页与联系表单。
- 语调风格：笃定、干脆、精准。用短句、时间码与帧数说话，而非堆砌形容词。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/archivo (OFL-1.1)、@fontsource-variable/space-grotesk (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - `vite.config.ts`：`base: './'`，`build.sourcemap: false`，不将 `src/` 中任何文件复制到 `dist/`。
  - `tailwind.config.js`：扩展色彩 `black: '#111111'`、`acid: '#E8FF3A'`、`violet: '#6A4CFF'`、`violetLight: '#A394FF'`、`white: '#F4F4F0'`、`grey: '#8A8A94'`、`line: '#2A2A30'`；配置 `fontFamily`：`display: 'Archivo Variable'`、`sans: 'Space Grotesk Variable'`、`mono: 'JetBrains Mono Variable'`。
  - `src/reel/draw.ts` 存放纯绘制函数：`drawReel(ctx, t, w, h)` 用于 20 秒首屏循环，`drawThumbnail(kind, ctx, t, w, h)` 用于六项作品的缩略图循环，`drawCase(ctx, t, w, h)` 用于案例页动画；`t` 以秒为单位，因此可随时按需渲染任意时间帧以支持拖拽与分镜。
  - 缓动函数集中在 `src/reel/easing.ts` 中作为纯函数实现（贝塞尔求解器 `cubic-bezier`、`ease-out-back`、`spring`），供播放器、曲线测试卡与画布场景共同复用。
  - 实现轻量级 hash 路由监听 `location.hash`：`#/`（首页）、`#/work`、`#/work/<slug>`；路由切换时自动滚回顶部。不引入第三方路由库。
  - 所有文案、项目、服务、报价与工具均以带类型对象存放于 `src/content.ts`；组件内严禁硬编码文案。

## 变量
- [BRAND] — 动态设计师姓名（默认：「马塔·艾夫斯」）
- [CITY] — 工作室所在城市（默认：「鹿特丹」）
- [HERO_PROJECT] — 代表作品标题（默认：「霓虹轨交」）
- [DAY_RATE] — 产品与界面动效日薪（默认：「$650」）
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/motion-designer-portfolio（默认：yes；删除此行可移除）

下方「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请相应重写每一个标题、段落、标签与配图描述——保持相同的篇幅、语调与结构。布局、色彩、排版与动效保持原样不变。
将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/motion-designer-portfolio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
