> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端实时心率心电图卡片

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为 [BRAND] 构建一款纯净零多余外壳的独立「移动端实时可穿戴 ECG 与心率监测卡片」UI 组件（标题「[WIDGET_TITLE]」，静息基线 [DEFAULT_BPM] BPM，心率变异性 HRV [DEFAULT_HRV]，恢复度 [RECOVERY_SCORE]），居中呈现于黑曜石展台画布（#090B10）之上。配备 60fps 实时 HTML5 Canvas 荧光余辉 P-QRS-T 心电图扫描波与发光扫描光标、与心脏收缩脉动图标同频的滚动等宽 BPM 数字里程表、交互式静息 / 快走 / 峰值心率区间模拟胶囊，以及紧凑可滑动查看的 6 小时恢复趋势迷你曲线；右下角 fixed bottom-4 right-4 仅保留单一紧凑的暗色玻璃 Controls 与 Code 浮动胶囊，并挂载 data-vf-stage-chrome。

- 目标受众：设计工程师、生物遥测 UI 专家以及在 React 与 TypeScript 中构建实时 Canvas 示波器可视化与暗色高能伏特移动端微件的前端开发者。
- 核心目标：以真实移动端比例交付一款博物馆级暗色高能伏特实时 ECG 与心率监测微件，零外围杂项，具备真实数学 P-QRS-T Canvas 荧光余辉扫描、丝滑心率区间切换、可滑动查值的 6 小时恢复曲线以及可一键复制的自包含 TSX/CSS 代码片段。
- 语气与风格：精密暗色 SaaS 仪器美学融合高能伏特遥测语言、利落医疗级示波器严谨度、高对比黑曜石景深与富有生命力的心跳脉动工艺。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 和 build: { sourcemap: false, target: 'es2020' }，确保静态资源在任意子路径下干净解析且零 source map。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600, 700)，并在 tailwind.config.ts 中映射 sans/display 与 mono。
  - 将所有默认变量（[BRAND]、[WIDGET_TITLE]、[DEFAULT_BPM]、[DEFAULT_HRV]、[RECOVERY_SCORE]）、3 档心率区间模拟预设（静息：[DEFAULT_BPM] BPM / 电光伏特绿 #C8FF2E / Zone 1；快走：118 BPM / 仪器冰青 #38BDF8 / Zone 3；峰值：166 BPM / 信号珊瑚红 #FB7185 / Zone 5）、25 点 6 小时相对恢复序列（'-6h' 至 'Now'）以及整洁可复制的 TSX 与 CSS 代码片段集中在 src/content.ts 中管理。
  - 在 src/components/EcgCanvas.tsx 中实现真实高斯叠加 P-QRS-T 心电波形生成器与 60fps 高清 DPI HTML5 Canvas 荧光扫描渲染器：组件挂载时即预填充完整环形缓冲区，确保首帧即可呈现清晰饱满的心电波形；发光扫描头自左向右平滑推进，光束前方带窄幅暗色擦除间隙、后方带指数亮度余辉衰减，并在每次心搏 R 波峰触发回调以同步心形图标搏动与可选柔和 Web Audio 心跳轻鸣。
  - 在 src/lib/ecgAudio.ts 中实现零外部依赖的 Web Audio API 心电监护脉动合成器（默认严格静音，仅在用户手势显式开启声音后启用），在 R 波峰越过时合成柔和滤波医疗正弦轻鸣，并为区间切换提供细腻点按声。
  - 在 src/components/BpmOdometer.tsx 中构建纵向滚轮式等宽数字里程表，在 src/components/RecoverySparkline.tsx 中构建支持指针滑动检视的 SVG 6 小时恢复曲线，并在 `@media (prefers-reduced-motion: reduce)` 下提供清晰的静态校准波形与即时数值切换。

## 变量
- [BRAND] — 虚构生物遥测穿戴品牌名（默认：「脉动律测」）。低调呈现在微件顶栏的虚构生物传感器品牌。
- [WIDGET_TITLE] — 心电图微件顶栏标题（默认：「实时心电监护」）。展示在 Lead I 遥测标签旁的精炼仪器标题。
- [DEFAULT_BPM] — 默认静息心率（BPM）（默认：「64」）。首次加载时在脉动 BPM 里程表上显示的初始静息心率整数。
- [DEFAULT_HRV] — 默认静息心率变异性读数（默认：「74 ms」）。展示在恢复度旁的基线 HRV 数值。
- [RECOVERY_SCORE] — 默认恢复就绪度百分比（默认：「92%」）。上部遥测组合中以电光伏特绿高亮的恢复评分。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-live-heart-rate-ecg-card（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与文案；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-live-heart-rate-ecg-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
