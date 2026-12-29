> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 精品手冲咖啡粉水比与计时应用

请严格按照下方规范从零构建这个网站。将文中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、交互与技术细节保持不变。

## 简介
一款富有触感的无手机边框移动优先精品手冲咖啡 PWA 应用（[BRAND]，默认粉量 [DEFAULT_DOSE] g，默认粉水比 1:[DEFAULT_RATIO]，精选单品豆「[FEATURED_ORIGIN]」，来自 [ROAST_STUDIO]）。将温润窑釉陶瓷与烤胡桃木质感融入交互式粉水比旋钮盘、内置 Web Audio 陶瓷提示音的多段闷蒸注水计时器、通用滤杯几何方案库、二维萃取风味罗盘，以及基于 `localStorage` 的品鉴手账。

- 目标受众：家庭精品手冲咖啡爱好者、咖啡馆品质培训师、独立烘焙工作室客户，以及偏爱精致触感移动端实用工具的用户。
- 核心目标：无论是在手冲壶旁的手机屏幕，还是在桌面吧台大屏上，都能以清爽无干扰、无虚假手机外框的原生级体验，稳定复现咖啡馆水准的均衡手冲风味。
- 视觉与文案语气：北欧暖调窑陶与烤胡桃木工艺美学——原色陶釉底面、沉稳烤胡桃深棕主调、窑火陶土红闷蒸进度弧、植物鼠尾草绿黄金萃取甜区指引，配以清晰严谨的等宽冲煮遥测数字。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端服务、无服务端代码、无外部 API 调用。
- 项目配置：
  - 在 `vite.config.ts` 中显式设置 `base: './'` 与 `build: { sourcemap: false }`，确保 `dist/index.html` 通过相对路径 `./assets/...` 加载资源且不生成 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（500, 600, 700）、`@fontsource/plus-jakarta-sans`（400, 500, 600, 700）与 `@fontsource/jetbrains-mono`（400, 500, 600），并在 `tailwind.config.ts` 中配置 `font-display`、`font-sans` 与 `font-mono`。
  - 为所有倒计时读数、目标克重、粉水比、水温与研磨刻度指标启用 `font-variant-numeric: tabular-nums`。
  - 实现真正的三断点无边框响应式 PWA 架构（严禁绘制假手机边框、刘海屏或模拟系统状态栏）：768px 以下呈现吸顶瓷白顶栏 + 固定 4 标签底部导航栏（触控热区 >=44px）与上拉抽屉面板；768px 及以上切换为烤胡桃深棕（#3B2316）自适应左侧导航栏搭配宽敞多栏分屏工作台。
  - 新建纯 Web Audio API 合成模块 `src/lib/audioChime.ts`，合成温润柔和的陶瓷钟鸣（用于注水阶段切换）、细腻木质旋钮阻尼轻响（用于调节粉水比）及柔和和弦尾音（用于冲煮完成）——严格在首次用户点击手势后初始化 AudioContext，零外部音频文件，并在顶栏与桌面侧栏常驻清晰可见的静音/开启切换开关。
  - 将全部变量驱动文案、4 套通用滤杯几何原型方案、初始注水时间轴、萃取风味罗盘调参处方与 5 条预置虚构单品品鉴记录集中保存在 `src/content.ts`，并将自定义配方、当前旋钮参数与品鉴日志持久化存储到 `localStorage`。
  - 所有标签切换、抽屉弹窗与快捷操作均使用语义化 `<button>` 元素或带 `preventDefault` 的 `href="#"`；严禁输出裸 `href="./"` 目录链接。

## 变量
- [BRAND] — 手冲伴侣应用名称（默认：「窑冲」）。显示在桌面左侧导航栏、移动端顶栏与页面标题中
- [DEFAULT_DOSE] — 默认咖啡粉量克数（默认：「16」）。介于 10 与 40 之间的干粉克重数值
- [DEFAULT_RATIO] — 默认粉水比分母（默认：「16」）。介于 14 与 18 之间的数值，界面渲染为 1:16
- [FEATURED_ORIGIN] — 精选虚构单品批次名称（默认：「基里尼亚加水洗圆豆 · 第 12 批」）。显示在当前冲煮卡片与首条置顶品鉴日志中
- [ROAST_STUDIO] — 虚构微型烘焙工作室名称（默认：「赤杨窑火微烘焙」）。作为默认品鉴日志中的烘焙商署名
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」链接指向 https://vibefather.ai/t/specialty-pour-over-coffee-ratio-app（默认：yes；删除此行即可移除）

下方「页面与区块」中的文案均按默认值编写。如果你替换了变量值，请按同等篇幅、语气与信息结构重写全部标题、说明、标签与示例数据；布局、色彩、字体与动效规范保持不变。
请将全部页面文案、数据配置与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块组织键值，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/specialty-pour-over-coffee-ratio-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
