---
name: "复古街机高分计分板计数器"
name_en: "Retro Arcade Scoreboard Counter"
rounded: "sm"
colors:
  twilight_arcade_void: "#110E1F"
  cabinet_bezel_plum: "#1B1633"
  crt_screen_deep: "#0C0918"
  pixel_steel_border: "#3A3166"
  arcade_amber_digit: "#FBBF24"
  electric_cyan_combo: "#22D3EE"
  neon_coral_bonus: "#F43F5E"
  phosphor_cream_ink: "#F8FAFC"
  muted_lavender_hud: "#9B92C4"
typography:
  arcade_bezel_heading_push_button_legends_initials_tiles_rank_tags: { family: "Silkscreen", weights: [400, 700] }
  leaderboard_scores_combo_telemetry_exported_tsx_code: { family: "JetBrains Mono", weights: [400, 600, 700] }
  controls_popover_descriptions_code_drawer_ui: { family: "Inter", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性画廊舞台，将一枚阶梯像素复古街机计分板正中置于充裕 #110E1F 暮光留白中。桌面端宽 clamp(500px, 46vw, 600px)，内边距 22px，含 6 位数字视窗、3 列触感街机按键排（高 >=48px）与底部代号/排行榜分栏；390x844 手机端宽 calc(100vw - 24px)、0px 水平溢出；右下角控制栏固定于 16px 边距（bottom-4 right-4）。"
radius: "利落阶梯像素 2px–4px 硬朗街机转角，涵盖机台外壳（4px）、凹嵌数字视窗（2px）、实体立体按键（4px 配 4px 实色底部挤出阴影）、代号块（2px）与角落控制栏（4px）。"
---

# 复古街机高分计分板计数器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暮光街机深空** `#110E1F` — 默认 100dvh 均匀纯色画廊舞台画布
- **机台外框暗梅** `#1B1633` — 阶梯像素计分板机台外壳与角落控制栏底面
- **CRT 深邃屏底** `#0C0918` — 凹嵌数字视窗与前三名排行榜内槽底色
- **像素钢蓝硬边** `#3A3166` — 2px 阶梯像素外框描边与内部分隔硬线
- **街机琥珀数字** `#FBBF24` — 主发光七段数字、榜首皇冠位与 SCORE +250 按键帽
- **电青连击高亮** `#22D3EE` — 连击倍率读数（x4）、当前玩家排行高亮与 COMBO x4 按键帽
- **霓虹珊瑚奖励** `#F43F5E` — BONUS 触感按键、像素迸射火花点缀与 NEW HI 警示徽章
- **荧光乳白主墨** `#F8FAFC` — 高对比像素标签、排行榜玩家代号与按键字样（对比度 >14:1）
- **柔薰衣草次墨** `#9B92C4` — 关卡次级标、名次序号与未激活代号切换箭头（对比度 >6:1）

## 字体排版
- **机台横幅标题、按键字样、代号字母块与名次标签** — Silkscreen（OFL），字重 400/700。请自托管字体文件。
- **排行榜分数、连击遥测读数与导出 TSX 代码** — JetBrains Mono（OFL），字重 400/600/700。请自托管字体文件。
- **Controls 弹层说明与代码抽屉界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，将一枚阶梯像素复古街机计分板正中置于充裕 #110E1F 暮光留白中。桌面端宽 clamp(500px, 46vw, 600px)，内边距 22px，含 6 位数字视窗、3 列触感街机按键排（高 >=48px）与底部代号/排行榜分栏；390x844 手机端宽 calc(100vw - 24px)、0px 水平溢出；右下角控制栏固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码自定义 7 段 SVG 数字、阶梯像素火花粒子、限定于视窗内的 CSS CRT 微扫描线与 Lucide 图标——零外部精灵图、音频文件或 CDN 字体。

## 形状与圆角
- 圆角规范：利落阶梯像素 2px–4px 硬朗街机转角，涵盖机台外壳（4px）、凹嵌数字视窗（2px）、实体立体按键（4px 配 4px 实色底部挤出阴影）、代号块（2px）与角落控制栏（4px）。（规范档位：`sm`）

## 动效语言
- 滚动七段数字：得分增长通过 requestAnimationFrame 在 340ms 内平滑向上滚动并逐段点亮 LED 发光段。
- 实体街机按键下压：按下 SCORE +250、COMBO ×4 或 BONUS 时，立体键帽在 70ms 内下沉 3px 并在松开时利落回弹。
- 阶梯像素火花迸射：每次加分在计分视窗内裁切释放 14–20 颗 4px 方形像素火花与上浮 +points 像素飘字。
- 榜单实时反超：分数突破对手阈值时立刻重排前三名榜单条并闪烁清脆电青色「NEW HI」高亮徽章。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，火花暂停、扫描线静止、分数直接刷新无滚动帧。

## 品牌语气
利落阶梯像素街机怀旧、电光琥珀与青色暮光对比、机械按键厚实回弹与灵动 8-bit 工艺。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/retro-arcade-scoreboard-counter · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
