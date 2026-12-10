> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 触感桌面时钟氛围仪表盘

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款德瑞工业设计风格的触感桌面时钟与环境专注仪表盘，可在机械分瓣翻页钟（Mechanical Split-Flap Flip Clock）与扫秒模拟计时码表（Sweep-Second Analog Chronograph）两种表盘之间干净切换，配备 3 种阳极氧化机身（anodized chassis）主题、禅意全屏（Zen Fullscreen）模式、带纯 Web Audio 滴答声与黄铜铃音的番茄钟专注倒计时、世界城市条（World City strip），以及持久化于 localStorage 的 3 项专注队列（Focus Queue）。

- 受众：热爱精密桌面物件与安静副屏专注计时器的设计师、创意编程者、写作者和远程工作者。
- 目标：呈现毋庸置疑的实体硬件工艺、流畅的动效翻页/扫秒计时，以及零视觉杂乱的安静日常专注实用功能。
- 基调：克制的工业仪器感——清晰的丝网印刷标签、精确的表格数字排版，以及宁静的触感 calm。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist` 中的静态文件。无后端、无服务器代码、无外部 API。
- 安装：
  - npm install

## 变量
- [BRAND] — 仪器品牌名称（默认：“Chrono 04”）。虚构的极简桌面时钟物件名称
- [MODEL_MARK] — 机壳丝印标记（默认：“CH-04 AMBIENT TIMEPIECE”）。冲压在时钟表圈上的短工业徽标
- [DEFAULT_FACE] — 启动时钟表盘（默认：“Mechanical Split-Flap”）。初始激活的时计模式
- [DEFAULT_CITY_GROUP] — 世界时钟城市（默认：“San Francisco · London · Zurich · Tokyo”）。下方遥测栏中显示的 4 个世界时区
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/tactile-desk-clock-ambient-dashboard（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色
- ivory-chassis `#ECEAE4` — 默认暖色哑光阳极氧化工作室外壳
- flap-charcoal `#1B1D20` — 翻页数字卡片与高对比度字体
- flap-numeral `#F6F5F0` — 清晰高对比度的翻页数字墨色
- signal-vermilion `#E54D2E` — 模拟扫秒指针、活动中的番茄钟与指示圆点
- obsidian-theme `#111316` — 可选哑光黑曜石深色桌面外壳
- studio-yellow `#E9B949` — 可选信号黄工业外壳点缀色

### 字体排印
- 翻页数字、模拟时标与品牌字标：Space Grotesk（OFL），字重 500/600/700
- 世界时钟、番茄钟秒数与丝印徽章：JetBrains Mono（OFL），字重 400/500/600

### 布局与动效
- 间距：居中的建筑感桌面仪器，在 1440x900 桌面端完整填充并留有充裕的安静留白，在 390x844 移动端呈现清晰的响应式堆叠。
- 圆角：18px 铣削外钟壳，10px 翻页数字卡片，带中央水平铰链缝。
- 动效：每当秒或分钟推进时，呈现逼真的 3D 透视自上而下翻页卡片翻转过渡
- 动效：在 SVG 瑞士模拟计时码表表盘上，以 requestAnimationFrame 实现持续流畅的 60fps 扫秒指针
- 动效：简洁的 Zen Fullscreen 切换，淡出外围控件，呈现纯粹的氛围时钟显示
- 图像：纯工业硬件质感，以 CSS 机加工倒角、内凹翻页铰链、带 60 个分钟刻度与红色桨形秒针的精密 SVG 模拟计时码表表盘渲染。零外部图片或音频文件。

## 页面与区块
### Chrono 04 — 触感桌面时钟与环境专注仪表盘（`index.html`）
1. **顶部仪表控制栏** — [BRAND] 与 [MODEL_MARK] 丝印页眉、表盘切换器（`Flip Clock` / `Analog Dial`）、12h/24h 切换、3 个触感机壳饰面圆点（Warm Ivory / Matte Obsidian / Signal Yellow）、滴答/报时静音切换，以及 Zen Focus 全屏按钮。
   布局：极简 56px 顶部控件栏，在 Zen 模式下悄然淡出（悬停或按 Esc 恢复控件）。
2. **主机械时计舞台（翻页 + 模拟计时码表）** — 纪念碑式中心时钟，可在以下两者间平滑切换：(1) 机械翻页表盘，显示大型铰链式小时、分钟及可选秒数翻片，带有微妙的金属铰链线、星期/月份铭牌（例如 `MON · DEC 07`，不硬编码过时年份），以及实时 3D 翻页动画；(2) 精密瑞士模拟计时码表 SVG 表盘，配有清晰的棒状刻度、扫掠式朱红色桨形秒针和微妙的子表盘。
   布局：居中的主导桌面物件外壳，在桌面端和移动端均将主要视口焦点干净地集中于时钟。
3. **触感番茄专注模块与 Web Audio 擒纵机构** — 集成紧凑的硬件计时器舱，直接位于时钟下方或旁边，提供 3 个即时预设（`25m Focus`、`50m Deep Work`、`15m Rest`）、开始/暂停/重置机械按钮、圆形进度弧，以及可选的纯 Web Audio API 合成机械滴答声（微妙的 2ms 滤波噪声咔嗒声）和计时完成时的温暖谐波黄铜钟声（音频严格在用户点击时初始化，并始终显示静音切换）。
   布局：凹陷的阳极氧化仪表托盘，带有触感按压按钮状态。
4. **世界城市时间条与 3 项今日专注队列** — 下方 2 列条带：左侧显示 4 个实时世界城市时区（[DEFAULT_CITY_GROUP] 通过 `Intl.DateTimeFormat` 动态计算，带昼夜太阳-月亮指示器和城市切换器）；右侧容纳克制的 3 项今日专注队列（添加、勾选完成并带微妙删除线、清除已完成项，持久化在 localStorage 中），让桌面保持平静与专注。
   布局：主时钟机壳下方平衡的 2 列细线分隔条带。

## 资源
- 字体：通过 `src/main.tsx` 中的 npm 导入自托管 @fontsource/space-grotesk 和 @fontsource/jetbrains-mono
- 图标：使用 lucide-react 图标，包括 Play、Pause、RotateCcw、Volume2、VolumeX、Maximize2、Minimize2、Globe、Sun、Moon、Plus 和 Check

## 不要做
- 不要提及任何有商标的时钟或设计品牌（不要用 Braun、Dieter Rams、Vitra、Mondaine、Rolex、Apple）。
- 不要在钟面、铭牌或页脚的任何位置硬编码具体日历年（使用实时的 `Intl.DateTimeFormat` 星期/月/日，或完全省略年份）。
- 不要在页面加载时加载外部 .mp3/.wav 音频文件或自动播放音频——严格在用户点击处理程序内部通过 Web Audio API 本地合成滴答声和钟声。
- 不要加载外部字体或 CDN 依赖。
- 不要让翻页数字在 390x844 移动端上被裁剪或溢出——使用 clamp() / 响应式尺寸让时钟图块优雅缩放。

---
— Prompt by VibeFather · https://vibefather.ai/t/tactile-desk-clock-ambient-dashboard · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
