> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端磁吸无线充电光环状态胶囊

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的独立无装饰（zero-chrome）移动端磁吸无线充电状态胶囊与发光能量光环 HUD 组件，居中陈列于深邃玄曜黑（#08090C）陈列舞台。集成 60fps 流体粒子轨道充电光环（支持 15W / 45W / 100W 三档功率能量流）、弹簧驱动滚动百分比里程表数字、实时功率/电压/温控遥测、带扩散冲击波光晕的点击磁吸落座动画与可选手势解锁 Web Audio 谐波嗡鸣，以及右下角紧凑悬浮 Controls & Code 工具胶囊。

- 目标受众：打造深色模式遥测状态胶囊与物理驱动充电交互浮层的移动端交互设计师、硬件伴侣工程师与设计系统团队。
- 核心目标：以舒展陈列比例呈现单一可复用、博物馆级精度的深邃玄曜黑无线充电状态胶囊与光环 HUD 组件，加载即呈现 45W 疾充磁吸落座高亮态，兼具丝滑 60fps 流体能量流与一键代码导出。
- 语气风格：精密暗黑 SaaS、电光金融级遥测、机加工硬件质感、流光通透且凌厉精准。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/space-grotesk (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 以及 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/space-grotesk` 与 `@fontsource-variable/jetbrains-mono`。
  - 将全部可配置默认值（[BRAND]、[DOCK_MODEL]、[INITIAL_PERCENT]、[DEFAULT_MODE]、[THERMAL_UNIT]）、3 套功率曲线配置（15W Eco、45W Rapid、100W Turbo 及其电压/电流/温控曲线）、光环色盘预设以及可直接复制的 TSX/CSS 代码片段集中维护在 `src/content.ts`。
  - 将程序化 Web Audio API 磁吸卡扣轻响、充电提示音及可开关轻柔谐波感应嗡鸣独立封装在 `src/lib/sound.ts`，仅在用户首次手势后初始化并在静音或脱离底座时平滑淡出。
  - 在 `src/components/ChargingAuraCanvas.tsx` 中构建 60fps Canvas 2D 流体粒子充电光环（确定性种子轨道粒子、磁吸落座冲击波脉冲、进度能量弧与高分屏 DPR 缩放），在 `src/components/RollingOdometer.tsx` 中构建滚动数字里程表，在 `src/components/ChargingStatusHud.tsx` 中构建一体化状态胶囊与光环 HUD，在 `src/components/StageControls.tsx` 中构建右下角悬浮 Controls/Code 胶囊。

## 变量
- [BRAND] — 虚构无线充电硬件品牌（默认：「磁流底座」）。精炼展示于顶部充电状态胶囊内的虚构电源硬件品牌名。
- [DOCK_MODEL] — 线圈架构型号代号（默认：「光环线圈 S2」）。与实时功率状态配对显示的简洁虚构充电垫/线圈标识。
- [INITIAL_PERCENT] — 初始电量百分比（默认：「78」）。页面加载时滚动百分比里程表显示的初始整数电量（5–99）。
- [DEFAULT_MODE] — 初始充电功率档位（默认：「45W」）。页面加载时激活的无线充电模式：15W、45W 或 100W。
- [THERMAL_UNIT] — 温控读数单位（默认：「C」）。线圈温度传感器芯片的显示单位（摄氏度 `C` 或华氏度 `F`）。
- [CREDIT] — 在页脚（Controls 抽屉底部）保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-battery-charging-status-pill（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-battery-charging-status-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
