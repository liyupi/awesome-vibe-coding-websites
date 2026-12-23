> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 广电级字幕条动效套件

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余规范保持不变。

## 简介
为「[STUDIO_NAME]」构建一个交互式 **14 风格广电与创作者字幕条动效工作台**，默认实时展示可定制人名条「[SPEAKER_NAME]」/「[SPEAKER_ROLE]」。采用三栏式演播室布局：左侧目录提供 **14 款确定性字幕条模板**（`编辑强调色条 / Editorial Accent Bar`、`磨砂悬浮胶囊 / Glass Floating Pill`、`纪录片衬线场记板 / Documentary Serif Slate`、`科技遥测 HUD / Tech Telemetry HUD`、`双色分割丝带 / Split Two-Tone Ribbon`、`极简瑞士网格细线 / Minimalist Swiss Rule`、`社媒账号呼出条 / Social Handle Callout`、`直播章节索引卡 / Live Chapter Index Card`、`播客金句叠层 / Podcast Quote Overlay`、`突发快讯滚条 / Breaking Ticker Strip`、`动态方括号画框 / Kinetic Bracket Frame`、`暖调胶片副底板 / Warm Film Sub-Plate`、`竖屏创作者标签 / Vertical Creator Tag`、`双人访谈分屏人名条 / Dual-Speaker Interview Split`）；居中配备 **60fps 确定性 Canvas 监视器**，支持背景场景切换（`演播室渐变 / 深色发布会 / 暖调桌面 / 透明 Alpha 网格`）、安全区参考线开关（`动作安全区 / 标题安全区`）、`16:9 / 9:16` 画幅切换，以及可拖拽的 4 秒「入场 → 停留 → 退场」时间轴；右侧属性检查器提供姓名/头衔/徽标输入框、角落位置选择器（`左下 / 底部居中 / 右下`）、配色色板条、**导出 60fps WebM**、**导出透明 2x PNG**，以及 **HTML+GSAP / Remotion TSX / AI 提示词** 复制标签页。

- 受众：视频创作者、纪录片剪辑师、直播主播与 AI 视频流水线搭建者。
- 目标：支持 14 款广电字幕条的即时文案定制、透明通道 PNG/WebM 导出以及确定性 GSAP/Remotion 代码复用。
- 语气：广播级字幕图形控台——精准的标题安全区对齐、顺滑的入场/停留/退场缓动曲线、零视觉杂讯。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入并自托管全部 `@fontsource` 字体包；零外部字体或 CDN 请求。
  - 架构拆分为 16 个以上模块化文件，覆盖 `src/motion/`（`lowerThirdRenderers.ts` 14 个纯确定性 `renderAt(ctx, w, h, t, params)` 渲染函数，具备利落的入场 `0–0.22`、停留 `0.22–0.78`、退场 `0.78–1.0` 编排；`codeSnippets.ts` GSAP/Remotion 代码生成器）、`src/export/`（`exportMedia.ts` 透明 PNG 与 WebM 导出）以及 `src/components/`（`PresetGrid.tsx`、`MonitorStage.tsx`、`Inspector.tsx`）。
  - 默认播放头定位在停留阶段（`t = 0.45`）且标题安全区参考线可自由开关，确保首次渲染即刻呈现锐利清晰的人名条。
  - 在任何可复制代码片段（HTML+GSAP / Remotion TSX / CSS）中，始终使用干净的 ESM 包导入语句（例如 `import gsap from 'gsap'` 或 `import { useCurrentFrame, interpolate } from 'remotion'`），绝不在源码任何位置写入外部 CDN URL（禁止出现 jsdelivr、unpkg、cdnjs 或 fonts.googleapis 字符串）。
  - 零控制台报错、零公历年份、零受保护商标品牌名、零 `<a href='./'>` 链接。确保在 1440x900 桌面端与 390x844 移动端视口下均具备利落的响应式布局。

## 变量
- [STUDIO_NAME] — 工具品牌名称（默认：「色度字幕台」）。顶栏工作室名称
- [SPEAKER_NAME] — 演示发言人姓名（默认：「林舒瑶」）。字幕条主行文字
- [SPEAKER_ROLE] — 演示发言人头衔（默认：「资深设计工程师」）。字幕条副行头衔
- [CREDIT] — 在页脚保留一个轻量的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/broadcast-lower-thirds-motion-kit（默认：是；删除此行即可移除）

「页面与区块」中的示例文案均基于默认值编写。如你替换了变量值，请按同等篇幅、语气与结构重写所有标题、段落、标签与画面内容；布局、配色、字体与动效保持原规范不变。
请将全部文案、素材路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名索引，便于后续无需修改组件即可替换内容。

## 设计规范
### 色彩
- 导播深黑 `#0A0E15` — 监视器外框与控制面板
- 面板岩灰 `#131A26` — 属性检查器卡片与预设磁贴
- 清脆纯白 `#F8FAFC` — 字幕条主文案
- 广电翠绿 `#10B981` — 默认强调色带与直播徽标
- 钴蓝键色 `#3B82F6` — 次级强调色预设

### 字体排版
- 展示标题：Plus Jakarta Sans (OFL)，字重 600/700
- 正文内容：Inter (OFL)，字重 400/500/600
- 等宽数据：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：清爽的三栏式广电工作站布局，配以充裕的监视器视口与利落的 12px 控件间距。
- 圆角：监视器边框圆角 12px，控件与人名条底板圆角 8px。
- 动效：完全由归一化时间 `t` 驱动的非对称入场（指数级 ease-out）、平稳停留与利落退场动效编排
- 视觉与图像：程序化演播室背景场景 + 真实透明 Alpha 棋盘格 + 锐利矢量字幕条底板。

## 页面与区块
### 广电级字幕条动效套件（`index.html`）
1. **14 款字幕条模板预设栏** — 支持搜索与筛选的全部 14 款广电人名条与章节叠层列表。
   布局：左侧 260px 预设栏
2. **广电监视器与安全区时间轴** — 居中的 16:9/9:16 画布监视器，配备透明 Alpha 模式、标题安全区参考线开关以及入场/停留/退场播放头。
   布局：居中自适应舞台
3. **实时文案、导出与代码面板** — 发言人文案输入框、位置选择器、透明 2x PNG 与 WebM 导出按钮，以及确定性代码复制面板。
   布局：右侧 300px 属性检查器

## 素材
- 字体：通过 Vite 本地打包自托管的 `@fontsource` OFL 开源字体。
- 图标：锐利的 `lucide-react` ISC 矢量图标，搭配纯程序化 Canvas/WebGL/SVG 动效渲染。

## 禁忌事项
- 严禁包含任何外部 CDN URL（jsdelivr、unpkg、cdnjs、fonts.googleapis），即使在可复制的代码字符串内亦不可出现。
- 严禁使用真实注册商标公司/产品名称或公历年份。
- 严禁在帧渲染逻辑中使用无种子的 `Math.random()`；所有动效模块必须是关于时间 `t` 的纯确定性函数。
- 严禁在导出的代码片段中泄露外部 CDN 链接。

---
— 提示词由 VibeFather 原创 · https://vibefather.ai/t/broadcast-lower-thirds-motion-kit · CC BY-NC 4.0（非商业免费使用；商业用途需 VibeFather Pro 授权）· 版权移除申请：https://vibefather.ai/takedown
